#<!DOCTYPE html>
<html>
<head>
  <title>Study Tracker App</title>
  <style>
    body {
      font-family: Arial;
      background: #0f172a;
      color: white;
      text-align: center;
      padding: 20px;
    }

    h1 {
      color: #38bdf8;
    }

    input, button {
      padding: 10px;
      margin: 5px;
      border-radius: 8px;
      border: none;
    }

    input {
      width: 200px;
    }

    button {
      cursor: pointer;
      background: #38bdf8;
      color: black;
      font-weight: bold;
    }

    .task {
      background: #1e293b;
      margin: 10px auto;
      padding: 10px;
      width: 300px;
      border-radius: 10px;
      text-align: left;
    }

    .done {
      text-decoration: line-through;
      opacity: 0.6;
    }
  </style>
</head>

<body>

  <h1>📚 Study Tracker</h1>

  <input id="taskInput" placeholder="Enter task">
  <input id="dateInput" type="date">
  <button onclick="addTask()">Add</button>

  <div id="taskList"></div>

  <script>
    let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

    function saveTasks() {
      localStorage.setItem("tasks", JSON.stringify(tasks));
    }

    function renderTasks() {
      const list = document.getElementById("taskList");
      list.innerHTML = "";

      tasks.forEach((task, index) => {
        list.innerHTML += `
          <div class="task ${task.done ? 'done' : ''}">
            <b>${task.text}</b><br>
            📅 ${task.date || "No date"}<br><br>

            <button onclick="toggleDone(${index})">
              ${task.done ? "Undo" : "Done"}
            </button>

            <button onclick="deleteTask(${index})">
              Delete
            </button>
          </div>
        `;
      });
    }

    function addTask() {
      const text = document.getElementById("taskInput").value;
      const date = document.getElementById("dateInput").value;

      if (!text) return;

      tasks.push({ text, date, done: false });

      document.getElementById("taskInput").value = "";
      document.getElementById("dateInput").value = "";

      saveTasks();
      renderTasks();
    }

    function toggleDone(index) {
      tasks[index].done = !tasks[index].done;
      saveTasks();
      renderTasks();
    }

    function deleteTask(index) {
      tasks.splice(index, 1);
      saveTasks();
      renderTasks();
    }

    renderTasks();
  </script>

</body>
</html>