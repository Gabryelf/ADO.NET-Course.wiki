```cs
// Добавление студента
app.MapPost("students", (Student student) =>
{
    var id = student_repo.CreateStudent(
        student.FirstName,
        student.LastName,
        student.Age,
        student.GroupId);

    return Results.Created($"/students/{id}", new { studentId = id });
});

// Изменение студента
app.MapPut("students/{id:int}", (int id, Student student) =>
{
    student_repo.UpdateStudent(id, student.FirstName, student.LastName, student.Age, student.GroupId);
    return Results.NoContent();
});

// Удаление студента
app.MapDelete("students/{id:int}", (int id) =>
{
    student_repo.DeleteStudent(id);
    return Results.NoContent();
});
```

```cs
public int CreateStudent(string first_name, string last_name, int age, int group_id)
{
    using (var connection = new SqlConnection(_conn_str))
    {
        var sql = "INSERT INTO Students(FirstName, LastName, Age, GroupId) " +
                  "VALUES(@firstName, @lastName, @age, @groupId); " +
                  "SELECT CAST(SCOPE_IDENTITY() AS INT);";

        return connection.QuerySingle<int>(sql, new
        {
            firstName = first_name,
            lastName = last_name,
            age = age,
            groupId = group_id
        });
    }
}

public void UpdateStudent(int id, string first_name, string last_name, int age, int group_id)
{
    using (var connection = new SqlConnection(_conn_str))
    {
        var sql = "UPDATE Students SET FirstName=@firstName, LastName=@lastName, " +
                  "Age=@age, GroupId=@groupId WHERE StudentId=@id";

        connection.Execute(sql, new
        {
            id = id,
            firstName = first_name,
            lastName = last_name,
            age = age,
            groupId = group_id
        });
    }
}

public void DeleteStudent(int id)
{
    using (var connection = new SqlConnection(_conn_str))
    {
        connection.Execute("DELETE FROM Students WHERE StudentId=@id", new { id = id });
    }
}
```

```html
<!-- ===== Форма добавления / редактирования ===== -->
<section id="studentFormSection" style="display:none; margin-top: 20px;">
    <h2 id="formTitle">Добавить студента</h2>

    <form id="studentForm" onsubmit="submitStudent(event)">
        <input type="hidden" id="studentId" />

        <label>
            Имя
            <input type="text" id="firstName" required />
        </label>

        <label>
            Фамилия
            <input type="text" id="lastName" required />
        </label>

        <label>
            Возраст
            <input type="number" id="age" min="1" max="150" required />
        </label>

        <label>
            ID группы
            <input type="number" id="groupId" min="1" required />
        </label>

        <button type="submit" id="submitBtn">Сохранить</button>
        <button type="button" onclick="hideStudentForm()">Отмена</button>
    </form>

    <p id="formStatus" role="status" aria-live="polite"></p>
</section>

<!-- ===== Кнопка "Добавить" рядом с таблицей студентов ===== -->
<!-- Вставьте её перед <table id="studentsTable"> -->
<button onclick="showCreateForm()">+ Добавить студента</button>
```

```javascript
/* ============================================================
   CREATE / UPDATE / DELETE студента
   ============================================================ */

function showCreateForm() {
    document.getElementById('formTitle').textContent = 'Добавить студента';
    document.getElementById('studentForm').reset();
    document.getElementById('studentId').value = '';
    document.getElementById('formStatus').textContent = '';
    document.getElementById('studentFormSection').style.display = 'block';
    document.getElementById('firstName').focus();
}

function showEditForm(id, firstName, lastName, age, groupId) {
    document.getElementById('formTitle').textContent = `Редактировать студента #${id}`;
    document.getElementById('studentId').value = id;
    document.getElementById('firstName').value = firstName;
    document.getElementById('lastName').value = lastName;
    document.getElementById('age').value = age;
    document.getElementById('groupId').value = groupId;
    document.getElementById('formStatus').textContent = '';
    document.getElementById('studentFormSection').style.display = 'block';
}

function hideStudentForm() {
    document.getElementById('studentFormSection').style.display = 'none';
}

async function submitStudent(event) {
    event.preventDefault();

    const id = document.getElementById('studentId').value;
    const status = document.getElementById('formStatus');

    const payload = {
        firstName: document.getElementById('firstName').value.trim(),
        lastName:  document.getElementById('lastName').value.trim(),
        age:       parseInt(document.getElementById('age').value, 10),
        groupId:   parseInt(document.getElementById('groupId').value, 10)
    };

    const isEdit = id !== '';
    const url    = isEdit ? `/students/${id}` : '/students';
    const method = isEdit ? 'PUT' : 'POST';

    try {
        const res = await fetch(url, {
            method: method,
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
        });

        if (!res.ok) {
            throw new Error(`HTTP ${res.status}`);
        }

        status.textContent = isEdit ? 'Изменения сохранены.' : 'Студент добавлен.';
        hideStudentForm();
        await loadStudents();   // обновляем таблицу
    } catch (err) {
        status.textContent = `Ошибка: ${err.message}`;
        console.error(err);
    }
}

async function deleteStudent(id, firstName, lastName) {
    if (!confirm(`Удалить студента "${firstName} ${lastName}" (id=${id})?`)) {
        return;
    }

    try {
        const res = await fetch(`/students/${id}`, { method: 'DELETE' });

        if (res.status === 204 || res.ok) {
            document.getElementById('loadStatus').textContent =
                `Студент ${firstName} ${lastName} удалён.`;
            await loadStudents();
        } else {
            throw new Error(`HTTP ${res.status}`);
        }
    } catch (err) {
        document.getElementById('loadStatus').textContent = `Ошибка удаления: ${err.message}`;
        console.error(err);
    }
}
```