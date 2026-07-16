<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Task Manager</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f4f6f8;
    display:flex;
    justify-content:center;
    padding:40px;
}

.container{
    width:700px;
    background:#fff;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,.2);
}

h1{
    text-align:center;
    margin-bottom:20px;
}

.input-group{
    display:flex;
    gap:10px;
    margin-bottom:20px;
}

input{
    flex:1;
    padding:10px;
    border:1px solid #ccc;
    border-radius:5px;
}

button{
    padding:10px 15px;
    border:none;
    cursor:pointer;
    border-radius:5px;
}

#addBtn{
    background:#28a745;
    color:white;
}

.controls{
    display:flex;
    justify-content:space-between;
    margin-bottom:20px;
    gap:10px;
}

select{
    padding:10px;
}

ul{
    list-style:none;
}

li{
    background:#f9f9f9;
    margin-bottom:10px;
    padding:12px;
    border-radius:5px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.completed{
    text-decoration:line-through;
    color:gray;
}

.task-buttons button{
    margin-left:5px;
}

.edit{
    background:#ffc107;
}

.delete{
    background:#dc3545;
    color:white;
}

.done{
    background:#17a2b8;
    color:white;
}

.error{
    color:red;
    margin-bottom:10px;
}

@media(max-width:600px){

.input-group,
.controls{
flex-direction:column;
}

}
</style>

</head>
<body>

<div class="container">

<h1>Task Manager</h1>

<p class="error" id="error"></p>

<div class="input-group">
<input type="text" id="taskInput" placeholder="Enter task">
<button id="addBtn">Add Task</button>
</div>

<div class="controls">
<input type="text" id="search" placeholder="Search Task">
<select id="filter">
<option value="all">All</option>
<option value="pending">Pending</option>
<option value="completed">Completed</option>
</select>
</div>

<ul id="taskList"></ul>

</div>

<script>

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
let editId = null;

const taskInput = document.getElementById("taskInput");
const addBtn = document.getElementById("addBtn");
const taskList = document.getElementById("taskList");
const error = document.getElementById("error");
const search = document.getElementById("search");
const filter = document.getElementById("filter");

function saveTasks(){
    localStorage.setItem("tasks",JSON.stringify(tasks));
}

function renderTasks(){

    taskList.innerHTML="";

    const keyword = search.value.toLowerCase();
    const filterValue = filter.value;

    let filtered = tasks.filter(task=>{

        const matchesSearch = task.text.toLowerCase().includes(keyword);

        let matchesFilter=true;

        if(filterValue==="completed")
            matchesFilter=task.completed;

        if(filterValue==="pending")
            matchesFilter=!task.completed;

        return matchesSearch && matchesFilter;

    });

    if(filtered.length===0){
        taskList.innerHTML="<h3>No Tasks Found</h3>";
        return;
    }

    filtered.forEach(task=>{

        const li=document.createElement("li");

        li.innerHTML=`

        <span class="${task.completed?'completed':''}">
        ${task.text}
        </span>

        <div class="task-buttons">

        <button class="done" onclick="toggleComplete(${task.id})">
        ${task.completed?"Undo":"Done"}
        </button>

        <button class="edit" onclick="editTask(${task.id})">
        Edit
        </button>

        <button class="delete" onclick="deleteTask(${task.id})">
        Delete
        </button>

        </div>
        `;

        taskList.appendChild(li);

    });

}

addBtn.addEventListener("click",()=>{

    const text=taskInput.value.trim();

    if(text===""){
        error.innerText="Task cannot be empty";
        return;
    }

    error.innerText="";

    if(editId){

        tasks=tasks.map(task=>{

            if(task.id===editId){
                task.text=text;
            }

            return task;

        });

        editId=null;
        addBtn.innerText="Add Task";

    }

    else{

        tasks.push({
            id:Date.now(),
            text,
            completed:false
        });

    }

    taskInput.value="";
    saveTasks();
    renderTasks();

});

function deleteTask(id){

    if(confirm("Delete this task?")){

        tasks=tasks.filter(task=>task.id!==id);

        saveTasks();
        renderTasks();

    }

}

function editTask(id){

    const task=tasks.find(task=>task.id===id);

    taskInput.value=task.text;

    editId=id;

    addBtn.innerText="Update Task";

}

function toggleComplete(id){

    tasks=tasks.map(task=>{

        if(task.id===id)
            task.completed=!task.completed;

        return task;

    });

    saveTasks();
    renderTasks();

}

search.addEventListener("input",renderTasks);

filter.addEventListener("change",renderTasks);

renderTasks();

</script>

</body>
</html>
