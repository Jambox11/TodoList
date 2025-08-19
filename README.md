# ✅ TodoList Smart Contract

## Overview  
The **TodoList** contract is a simple on-chain task manager built with **Solidity**. It allows users to create, update, toggle, and delete todo items stored directly on the blockchain.  

This contract is ideal for developers learning **Solidity basics**, experimenting with **structs, arrays, and storage**, or building simple dApps like decentralized task managers.

---

## ✨ Features  

- **Create Todo** – Add a new todo item with a title and description.  
- **Toggle Completion** – Mark a todo as completed or incomplete.  
- **Delete Todo** – Remove a todo item by its ID.  
- **Update Title** – Modify the title of an existing todo.  
- **Update Description** – Modify the description of an existing todo.  
- **Get All Todos** – Fetch all todos stored on-chain.  
- **Get Specific Todo** – Retrieve details of a single todo item by ID.  

---

## 🔧 Contract Details  

- **Solidity Version:** `^0.8.24`  
- **License:** UNLICENSED  
- **Storage:**  
  - `Todo` struct (id, title, description, isDone)  
  - `todos[]` – dynamic array holding all todo items  
  - `todoCount` – tracks the number of todos  

---

## 📜 Functions  

### `createTodo(string _title, string _description)`  
Creates a new todo with the given title and description.  

### `toggleCompleted(uint256 _id)`  
Toggles the completion status (`true/false`) of a todo.  

### `deleteTodo(uint256 _id)`  
Deletes a todo by shifting the array and reducing the todo count.  

### `updateTodoTitle(string _title, uint _id)`  
Updates the title of a todo.  

### `updateTodoDescription(string _description, uint _id)`  
Updates the description of a todo.  

### `getAllTodos() → Todo[]`  
Returns the entire list of todos.  

### `getspecificTodos(uint _id) → Todo`  
Fetches details of a specific todo by its ID.  

---

## 🚀 Contract
0x94d6C59bEe98987fdD3aE0a950fD6081f80E1c57

