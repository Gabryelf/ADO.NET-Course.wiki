# Переход с Dapper на EF Core: пошаговая инструкция

Сначала главное, что нужно понять: **вы не переписываете проект с нуля**. Вы заменяете один слой доступа к данным на другой. Ваши модели (`Student`, `Group`), HTML и JavaScript остаются почти без изменений. Меняется только то, как C# разговаривает с базой данных.

Ниже — последовательность, в которой каждый шаг можно сделать, собрать и проверить, не сломав работающее приложение.

---

## Шаг 0. Что вы имеете сейчас (и что останется)

| Слой | Сейчас (Dapper) | После (EF Core) |
|---|---|---|
| Модели | `Student`, `Group` | Те же классы + навигационные свойства |
| Доступ к данным | `StudentRepository`, `GroupRepository` с SQL-строками | `CollegeDbContext` с `DbSet<>` |
| Регистрация в DI | `AddSingleton(stud_repo)` | `AddDbContext<CollegeDbContext>(...)` |
| Роуты | `app.MapGet/Post/Put/Delete` с вызовом репозитория | Те же роуты, но с `CollegeDbContext` |
| Фронтенд | HTML + fetch | **Без изменений** |

Фронтенд трогать не нужно вообще: URL-ы (`/students/all`, `/students/add`, `/students/{id}`) и JSON-формат останутся прежними, если вы сохраните те же роуты.

---

## Шаг 1. Установить пакеты

В папке проекта выполните:

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef

```

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
```

`SqlServer` — провайдер для вашей БД (`COMP11A1\SQLEXPRESS`). `Design` нужен для миграций. `dotnet-ef` — инструмент командной строки.

Проверьте, что `dotnet ef` работает: `dotnet ef --version`. Если команда не найдена — перезапустите терминал после установки.

---

## Шаг 2. Добавить навигационные свойства в модели

Сейчас у вас `Student` и `Group` — просто «плоские» классы. EF Core использует **навигационные свойства**, чтобы понимать связи между таблицами.

**`Models/Student.cs`** — добавьте одну строку:

```csharp
public class Student
{
    public int StudentId { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName  { get; set; } = "";
    public int Age { get; set; }

    public int GroupId { get; set; }
    public Group? Group { get; set; }   // ← навигация к группе

    public override string ToString()
        => $" |{StudentId}| студент {FirstName} {LastName}. {Age} лет";
}
```

**`Models/Group.cs`** — добавьте коллекцию:

```csharp
public class Group
{
    public int GroupId { get; set; }
    public string GroupName { get; set; } = "";

    public List<Student> Students { get; set; } = new();  // ← навигация к студентам

    public override string ToString()
        => $" |{GroupId}| группа {GroupName} ";
}
```

**Зачем это нужно:** без `Group?` EF не поймёт, что `Student.GroupId` — это внешний ключ на `Groups.GroupId`. С навигацией вы сможете писать `db.Students.Include(s => s.Group)` и получать группу вместе со студентом, а при удалении группы EF сам разберётся с зависимыми студентами (если настроить каскад).

---

## Шаг 3. Создать `CollegeDbContext` — замену обоим репозиториям

Создайте файл `Data/CollegeDbContext.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using College_DB.Models;

namespace College_DB.Data
{
    public class CollegeDbContext : DbContext
    {
        public CollegeDbContext(DbContextOptions<CollegeDbContext> options)
            : base(options) { }

        public DbSet<Student> Students => Set<Student>();
        public DbSet<Group>   Groups   => Set<Group>();

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Student>(e =>
            {
                e.ToTable("Students");                    // имя таблицы в БД
                e.HasKey(s => s.StudentId);               // первичный ключ
                e.Property(s => s.FirstName).HasMaxLength(100).IsRequired();
                e.Property(s => s.LastName).HasMaxLength(100).IsRequired();

                e.HasOne(s => s.Group)                    // у студента одна группа
                 .WithMany(g => g.Students)               // у группы много студентов
                 .HasForeignKey(s => s.GroupId)           // внешний ключ
                 .OnDelete(DeleteBehavior.Cascade);       // при удалении группы — удалить студентов
            });

            modelBuilder.Entity<Group>(e =>
            {
                e.ToTable("Groups");
                e.HasKey(g => g.GroupId);
                e.Property(g => g.GroupName).HasMaxLength(50).IsRequired();
            });
        }
    }
}
```

**Что здесь происходит:**

- `DbSet<Student>` и `DbSet<Group>` — это «виртуальные таблицы», с которыми вы работаете через LINQ (`db.Students.Where(...)`).
- `OnModelCreating` — настройка схемы: имена таблиц, длины строк, связи, поведение при удалении. Это **замена** тем `CREATE TABLE`, которые у вас сейчас неявно прописаны в SQL-запросах.
- `DeleteBehavior.Cascade` означает: если удалить группу, EF удалит всех её студентов. Если вы этого не хотите — поставьте `Restrict` или `SetNull` (но тогда `GroupId` должен быть `int?`).

> **Важно:** если ваша БД уже существует и вы не хотите её пересоздавать, `ToTable("Students")` и `HasKey` должны точно совпадать с реальной схемой. Если имена колонок в БД отличаются от свойств — добавьте `.HasColumnName("...")` для каждого.

---

## Шаг 4. Зарегистрировать `DbContext` в `Program.cs` и убрать репозитории

**Было:**

```csharp
StudentRepository stud_repo = new StudentRepository(connection_string);
builder.Services.AddSingleton(stud_repo);
```

**Стало:**

```csharp
using College_DB.Data;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

var connection_string =
    "Data Source=COMP11A1\\SQLEXPRESS;" +
    "Initial Catalog=College_DB;" +
    "Integrated Security=True;" +
    "TrustServerCertificate=True;";

builder.Services.AddDbContext<CollegeDbContext>(options =>
    options.UseSqlServer(connection_string));

builder.Services.AddRazorPages();
// StudentRepository и GroupRepository больше не регистрируются

var app = builder.Build();
```

**Ключевое различие:** `AddDbContext` регистрирует контекст как **Scoped** — новый экземпляр на каждый HTTP-запрос. Это правильно, потому что `DbContext` **не потокобезопасен**. Ваши `AddSingleton(stud_repo)` были потенциально опасны, если бы два запроса одновременно попытались использовать один и тот же репозиторий с открытым соединением.

Теперь `CollegeDbContext` будет автоматически внедряться в роуты через DI.

---

## Шаг 5. Переписать роуты с Dapper на EF Core

Это самый объёмный шаг, но механический. Вот полный `Program.cs` после переписывания:

```csharp
using College_DB.Data;
using College_DB.Models;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

var connection_string = "Data Source=COMP11A1\\SQLEXPRESS;Initial Catalog=College_DB;Integrated Security=True;TrustServerCertificate=True;";

builder.Services.AddDbContext<CollegeDbContext>(options =>
    options.UseSqlServer(connection_string));

builder.Services.AddRazorPages();

var app = builder.Build();

// GET всех студентов
app.MapGet("/students/all", async (CollegeDbContext db) =>
    Results.Ok(await db.Students.AsNoTracking().ToListAsync()));

// GET студента по id
app.MapGet("/students/{id:int}", async (int id, CollegeDbContext db) =>
{
    var s = await db.Students.AsNoTracking()
                             .FirstOrDefaultAsync(s => s.StudentId == id);
    return s is null ? Results.NotFound() : Results.Ok(s);
});

// POST — добавить студента
app.MapPost("/students/add", async (Student student, CollegeDbContext db) =>
{
    db.Students.Add(student);
    await db.SaveChangesAsync();           // StudentId заполнится автоматически
    return Results.Created($"/students/{student.StudentId}",
                           new { studentId = student.StudentId });
});

// PUT — обновить студента
app.MapPut("/students/{id:int}", async (int id, Student student, CollegeDbContext db) =>
{
    var existing = await db.Students.FindAsync(id);
    if (existing is null) return Results.NotFound();

    existing.FirstName = student.FirstName;
    existing.LastName  = student.LastName;
    existing.Age       = student.Age;
    existing.GroupId   = student.GroupId;

    await db.SaveChangesAsync();
    return Results.NoContent();
});

// DELETE — удалить студента
app.MapDelete("/students/{id:int}", async (int id, CollegeDbContext db) =>
{
    var s = await db.Students.FindAsync(id);
    if (s is null) return Results.NotFound();

    db.Students.Remove(s);
    await db.SaveChangesAsync();
    return Results.NoContent();
});

// группы — аналогично, если GroupRepository тоже заменяете
app.MapGet("/groups/all", async (CollegeDbContext db) =>
    Results.Ok(await db.Groups.AsNoTracking().ToListAsync()));

app.UseHttpsRedirection();
app.UseDefaultFiles();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```

**Разбор по операциям:**

| Операция | Dapper | EF Core | Почему так |
|---|---|---|---|
| **SELECT** | `connection.Query<Student>("SELECT ...")` | `db.Students.AsNoTracking().ToListAsync()` | `AsNoTracking()` отключает отслеживание изменений — для read-only запросов быстрее и меньше памяти  |
| **INSERT** | `INSERT ... OUTPUT INSERTED.StudentId` | `db.Students.Add(student); SaveChangesAsync()` | EF сам сгенерирует `INSERT` и вернёт `StudentId` в свойство после сохранения |
| **UPDATE** | `UPDATE ... WHERE StudentId=@id` | `FindAsync(id)` → изменить поля → `SaveChangesAsync()` | EF отслеживает изменения: вы меняете свойства, он сам строит `UPDATE` только для изменённых колонок |
| **DELETE** | `DELETE FROM ... WHERE id=@id` | `FindAsync(id)` → `Remove()` → `SaveChangesAsync()` | EF удалит строку и, если настроен каскад, связанные записи |

**Обратите внимание:** в `POST` вы больше не передаёте `StudentId` — EF игнорирует его при вставке и заполнит автоматически. В `PUT` вы **обязательно** загружаете существующую сущность через `FindAsync`, а не создаёте новую с тем же id — иначе EF попытается сделать `INSERT` и упадёт на дубликате ключа.

---

## Шаг 6. Создать миграцию (или адаптировать существующую БД)

У вас два варианта, в зависимости от того, что сейчас в базе.

### Вариант A: База пустая / можно пересоздать (рекомендуется для учебного проекта)

Выполните:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Первая команда создаст папку `Migrations/` с C#-кодом, который описывает вашу схему. Вторая — применит её к БД: создаст таблицы `Students` и `Groups` с нужными колонками и связями.

**Проверка:** откройте SQL Server Management Studio / Visual Studio → SQL Server Object Explorer → ваша БД → Tables. Должны появиться обе таблицы.

### Вариант B: В базе уже есть данные, которые нельзя потерять

Тогда `database update` может попытаться пересоздать таблицы. Вместо этого:

1. Сначала сравните, что EF собирается сгенерировать: `dotnet ef migrations script` — посмотрите SQL, который будет выполнен.
2. Если схема уже совпадает с тем, что описано в `DbContext`, **не применяйте миграцию**, а просто пометьте её как применённую: `dotnet ef database update` с ключом `--no-build` не поможет; правильнее — вручную вставить запись в таблицу `__EFMigrationsHistory` (EF создаст её при первом запуске, если её нет). Либо создайте «пустую» миграцию и отредактируйте её Up/Down под реальные изменения.

Для учебного проекта проще первый вариант. Данные можно заново вставить через `POST /students/add` или через SQL.

---

## Шаг 7. Удалить старые репозитории (когда всё заработает)

После того как вы убедились, что все роуты работают и данные читаются/пишутся корректно:

1. Удалите файлы `StudentRepository.cs` и `GroupRepository.cs` (или оставьте `GroupRepository`, если он ещё где-то используется — но лучше тоже перевести на EF).
2. Удалите из `.csproj` пакет `Dapper`, если он больше нигде не используется: `dotnet remove package Dapper`.
3. Убедитесь, что `Microsoft.Data.SqlClient` тоже не нужен напрямую — EF Core использует его внутри через провайдер `SqlServer`, так что явная ссылка не нужна (но и не мешает).

---

## Рекомендации и подводные камни

**1. Не используйте `AddSingleton` для `DbContext`.** Только `AddDbContext` (Scoped). `DbContext` хранит состояние отслеживания изменений и не предназначен для многопоточного использования. `AddSingleton` приведёт к случайным ошибкам `InvalidOperationException: A second operation started on this context`.

**2. `AsNoTracking()` для всех GET-запросов.** Вы ничего не собираетесь менять в данных, которые возвращаете клиенту, поэтому отслеживание только тратит память. Это самый простой способ приблизить производительность EF Core к Dapper .

**3. Для UPDATE не создавайте новый объект.** Если написать `db.Students.Update(student)` с объектом, который пришёл из JSON (без предварительного `FindAsync`), EF пометит **все** свойства как изменённые. Это работает, но генерирует `UPDATE` всех колонок, а не только изменённых, и может привести к неожиданностям с навигационными свойствами. Паттерн `FindAsync → изменить → SaveChanges` безопаснее.

**4. Если схема БД не совпадает с `OnModelCreating`,** EF будет генерировать SQL с неправильными именами колонок. Проверьте `HasColumnName` и `ToTable` для каждой сущности. Для учебного проекта, где вы сами создавали таблицы, это не проблема, но при работе с существующей БД — обязательный шаг.

**5. Миграции — это не страшно, но сначала проверьте.** `dotnet ef migrations script` покажет SQL без выполнения. Прогоните его глазами, прежде чем делать `database update`.

**6. Если что-то сломалось — откатитесь.** Git — ваш друг. Закоммитьте работающую Dapper-версию перед началом, и если EF Core пойдёт не по плану, вы всегда сможете вернуться.

---

```cs
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<CollegeDbContext>();
    db.Database.EnsureCreated();
}
```



