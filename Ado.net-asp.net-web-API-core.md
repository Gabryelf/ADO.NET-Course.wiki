# Переход с консоли на Web API

.

## Шаг 1. Создание проекта

В терминале (в папке, где хочешь создать проект):

```bash
dotnet new webapi -n DBConnect.Web
cd DBConnect.Web
```

Или через Visual Studio: **Create new project → ASP.NET Core Web API**.

## Шаг 2. Установка пакета для SQL Server

В NuGet-консоли или через CLI:

```bash
dotnet add package Microsoft.Data.SqlClient
```

## Шаг 3. Структура проекта

```
DBConnect.Web/
├── Models/
│   └── Student.cs
├── Data/
│   └── StudentRepository.cs
├── Program.cs
└── appsettings.json
```

## Шаг 4. Модель (переносим как есть)

**Models/Student.cs**

```csharp
namespace DBConnect.Web.Models
{
    public class Student
    {
        public int StudentId { get; set; }
        public string FirstName { get; set; } = string.Empty;
        public string LastName { get; set; } = string.Empty;
        public int Age { get; set; }
    }
}
```

> `ToString()` убрали — в вебе он не нужен. Поля сделал nullable-safe (по умолчанию пустые строки), чтобы компилятор не ругался.

## Шаг 5. Репозиторий (переносим почти как есть)

**Data/StudentRepository.cs**

```csharp
using Microsoft.Data.SqlClient;
using DBConnect.Web.Models;

namespace DBConnect.Web.Data
{
    public class StudentRepository
    {
        private readonly string _connectionString;

        public StudentRepository(string connectionString)
        {
            _connectionString = connectionString;
        }

        public List<Student> GetAll()
        {
            var result = new List<Student>();

            using var connection = new SqlConnection(_connectionString);
            connection.Open();

            using var command = new SqlCommand(
                "SELECT StudentId, FirstName, LastName, Age FROM Students", connection);

            using var reader = command.ExecuteReader();
            while (reader.Read())
            {
                result.Add(new Student
                {
                    StudentId = reader.GetInt32(0),
                    FirstName = reader.GetString(1),
                    LastName  = reader.GetString(2),
                    Age       = reader.GetInt32(3)
                });
            }

            return result;
        }
    }
}
```

> Я заменил `SqlConnection connection = new...` на `using var connection = ...` — это идиоматичнее и автоматически закрывает соединение даже при исключении.

## Шаг 6. Строка подключения в appsettings.json

**appsettings.json**

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=TraineeDB;Integrated Security=True;TrustServerCertificate=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## Шаг 7. Program.cs — минимальный API

```csharp
using DBConnect.Web.Data;
using DBConnect.Web.Models;

var builder = WebApplication.CreateBuilder(args);

// 1. Регистрируем репозиторий в DI-контейнере
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection")
    ?? throw new InvalidOperationException("Connection string not found");

builder.Services.AddSingleton(new StudentRepository(connectionString));

// 2. Разрешаем CORS (если HTML будет открываться отдельно, напр. из file://)
builder.Services.AddCors(o => o.AddDefaultPolicy(p =>
    p.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader()));

var app = builder.Build();
app.UseCors();

// 3. Эндпоинт: получить всех студентов в JSON
app.MapGet("/api/students", (StudentRepository repo) =>
{
    var students = repo.GetAll();
    return Results.Ok(students);
});

// 4. Отдаём index.html как статическую страницу
app.UseDefaultFiles();
app.UseStaticFiles();

app.Run();
```

### Что тут происходит

- **`AddSingleton(new StudentRepository(...))`** — репозиторий без состояния, его можно держать один на всё приложение. Если позже решишь использовать `IDbConnection` через DI, можно переделать на `AddScoped`.
- **`MapGet("/api/students", ...)`** — минимальный API-эндпоинт. `StudentRepository` автоматически **инжектится** ASP.NET Core'ом — тебе не нужно создавать его вручную, как в консоли.
- **`Results.Ok(students)`** — автоматически сериализует `List<Student>` в JSON (используется `System.Text.Json`).

## Шаг 8. HTML-страница

Создай папку **`wwwroot`** в корне проекта, а в ней файл **`index.html`**:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Журнал студентов</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
        h1 { color: #2c3e50; }
        table { border-collapse: collapse; background: white; box-shadow: 0 2px 6px rgba(0,0,0,.1); }
        th, td { padding: 10px 20px; border-bottom: 1px solid #eee; text-align: left; }
        th { background: #2c3e50; color: white; }
        tr:hover { background: #f0f7ff; }
        #error { color: #c0392b; }
    </style>
</head>
<body>
    <h1>Список студентов</h1>
    <button onclick="loadStudents()">Обновить</button>
    <p id="error"></p>
    <table id="studentsTable">
        <thead>
            <tr>
                <th>ID</th><th>Имя</th><th>Фамилия</th><th>Возраст</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>

    <script>
        async function loadStudents() {
            const errorEl = document.getElementById('error');
            const tbody = document.querySelector('#studentsTable tbody');
            errorEl.textContent = '';
            tbody.innerHTML = '';

            try {
                const res = await fetch('/api/students');
                if (!res.ok) throw new Error('HTTP ' + res.status);

                const students = await res.json();
                if (students.length === 0) {
                    tbody.innerHTML = '<tr><td colspan="4">Список пуст</td></tr>';
                    return;
                }

                for (const s of students) {
                    const tr = document.createElement('tr');
                    tr.innerHTML = `
                        <td>${s.studentId}</td>
                        <td>${s.firstName}</td>
                        <td>${s.lastName}</td>
                        <td>${s.age}</td>`;
                    tbody.appendChild(tr);
                }
            } catch (e) {
                errorEl.textContent = 'Ошибка загрузки: ' + e.message;
            }
        }

        // Загружаем при открытии страницы
        loadStudents();
    </script>
</body>
</html>
```

> Обрати внимание: в JS свойства называются **camelCase** (`studentId`, `firstName`) — так по умолчанию сериализует `System.Text.Json`. Если хочется `PascalCase`, добавь `.AddJsonOptions(o => o.JsonSerializerOptions.PropertyNamingPolicy = null)` в `AddControllers`/`ConfigureHttpJsonOptions`.

## Шаг 9. Запуск

```bash
dotnet run
```

Открой в браузере адрес из консоли (обычно `https://localhost:7000` или `http://localhost:5000`), увидишь таблицу со студентами.

Если хочешь посмотреть «чистый» JSON — открой напрямую:
```
http://localhost:5000/api/students
```

---

## Что дальше (если захочешь развивать)

1. **Добавить CRUD**: `MapPost`, `MapPut`, `MapDelete` + методы `Add`, `Update`, `Delete` в репозитории.
2. **Группы**: сделай `GroupRepository` по той же схеме, эндпоинт `/api/groups`, страницу `groups.html`.
3. **DTO вместо моделей БД**: для POST/PUT обычно делают отдельные классы (`CreateStudentDto`), чтобы не давать клиенту управлять `StudentId`.
4. **Контроллеры вместо Minimal API**: если эндпоинтов станет много, переходи на `[ApiController]` + сервис-классы.
5. **Параметризованные запросы** для INSERT/UPDATE — обязательно через `SqlParameter`, не через конкатенацию строк (SQL-инъекции).

.