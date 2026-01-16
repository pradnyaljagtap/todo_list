<template >
    <h1>TODO LIST</h1>
    <div class="container">
        <div class="input-section">
            <input placeholder="Add task" v-model="currtask"/>
            <button @click="addtask">Add Task</button>
        </div>
<div class="task-list">
    <h3>Tasks:</h3>
    <ul v-if="tasks.length > 0">
        <li v-for="(task, index) in tasks" :key="index" class="task-item">
            <div class="left">
                <input type="checkbox" />
                <span>{{ task }}</span>
            </div>

            <div class="right">
                <button class="edit" @click="editTask(task)">Edit</button>
                <button class="delete" @click="deleteTask(task)">Delete</button>
            </div>
</li>
    </ul>
    <div v-else>No tasks added yet.</div>
</div>
   

</div>
</template>

<script setup>
    import { ref } from 'vue'
    
    const tasks = ref([])
    const currtask = ref('')

    const addtask = () => {
        if(currtask.value.trim() === '') alert("Task cannot be empty")
        else{
        tasks.value.push(currtask.value)
        currtask.value = ''
        }
    }

    const deleteTask = (task) => {
        tasks.value = tasks.value.filter(t => t !== task)
    }   

    const editTask = (task) =>{
        const editedTo = prompt("Edit task:", task)
        if(editedTo){
            const index = tasks.value.indexOf(task)
            tasks.value[index] = editedTo
        }
    }
</script>

<style scoped>
    * {
        font-family: "Segoe UI", "Poppins", Arial, sans-serif;
    }
    h1 {
    text-align: center;
    }

    .container {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-top: 30px;
    }

    .input-section {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
    }

    .input-section input {
    padding: 8px;
    font-size: 16px;
    width: 220px;
    }

    .input-section button {
    padding: 8px 14px;
    font-size: 16px;
    cursor: pointer;
    border-radius: 4px;
    border: none;
    background: #2ecc71;
    color: white;

    }

    .task-list {
    width: 400px;
    background: #ffffff;
    padding: 20px;
    border-radius: 10px;
    border: 1px solid black ;
    }

    .task-list h3 {
    text-align: center;
    margin-bottom: 15px;
    }

    .task-list ul {
    list-style: none;
    padding: 0;
    margin: 0;
    }

    .task-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    /* background: #f5f5f5; */
    padding: 10px 12px;
    border-radius: 6px;
    margin-bottom: 10px;
    }

    .task-item .left {
    display: flex;
    align-items: center;
    gap: 10px;
    }

    .task-item .right {
    display: flex;
    gap: 8px;
    }

    .task-item button {
    padding: 4px 10px;
    font-size: 14px;
    cursor: pointer;
    border-radius: 4px;
    border: none;
    }

    .task-item .edit {
    background: #3498db;
    color: white;
    }

    .task-item .delete {
    background: #e74c3c;
    color: white;
    }

</style>