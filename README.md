<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Library Management System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:#0f172a;
    color:white;
    padding:20px;
}

h1{
    text-align:center;
    color:#38bdf8;
    margin-bottom:25px;
}

.dashboard{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
    margin-bottom:25px;
}

.card{
    background:#1e293b;
    padding:20px;
    border-radius:12px;
    text-align:center;
}

.card h2{
    color:#38bdf8;
    font-size:30px;
}

.section{
    background:#1e293b;
    padding:20px;
    border-radius:12px;
    margin-bottom:25px;
}

.section h2{
    color:#38bdf8;
    margin-bottom:15px;
}

input, select{
    width:100%;
    padding:10px;
    margin:8px 0;
    border:none;
    border-radius:6px;
    background:#334155;
    color:white;
}

button{
    background:#38bdf8;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:6px;
    cursor:pointer;
}

button:hover{
    background:#0284c7;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:15px;
}

th{
    background:#0284c7;
    padding:12px;
}

td{
    padding:12px;
    border-bottom:1px solid #334155;
    text-align:center;
}

.delete-btn{
    background:#ef4444;
    padding:8px 12px;
}

.delete-btn:hover{
    background:#dc2626;
}
</style>
</head>
<body>

<h1>📚 Library Management System</h1>

<!-- Dashboard -->
<div class="dashboard">

    <div class="card">
        <h2 id="totalBooks">0</h2>
        <p>Total Books</p>
    </div>

    <div class="card">
        <h2 id="availableBooks">0</h2>
        <p>Available Books</p>
    </div>

    <div class="card">
        <h2 id="issuedBooks">0</h2>
        <p>Issued Books</p>
    </div>

    <div class="card">
        <h2 id="newBooks">0</h2>
        <p>New Books</p>
    </div>

</div>

<!-- Add Book -->
<div class="section">

    <h2>Add Book</h2>

    <input type="text" id="bookName" placeholder="Book Name">

    <input type="text" id="author" placeholder="Author Name">

    <select id="status">
        <option value="Available">Available</option>
        <option value="Issued">Issued</option>
        <option value="New">New Arrival</option>
        <option value="Purchased">Purchased</option>
    </select>

    <button onclick="addBook()">Add Book</button>

</div>

<!-- Library Records -->
<div class="section">

    <h2>Library Records</h2>

    <table>
        <thead>
            <tr>
                <th>Book Name</th>
                <th>Author</th>
                <th>Status</th>
                <th>Action</th>
            </tr>
        </thead>

        <tbody id="bookTable"></tbody>
    </table>

</div>

<script>

let books = [];

function addBook(){

    const name = document.getElementById("bookName").value;
    const author = document.getElementById("author").value;
    const status = document.getElementById("status").value;

    if(name === "" || author === ""){
        alert("Please fill all fields");
        return;
    }

    books.push({
        name,
        author,
        status
    });

    displayBooks();

    document.getElementById("bookName").value="";
    document.getElementById("author").value="";
}

function displayBooks(){

    let table = document.getElementById("bookTable");
    table.innerHTML = "";

    let available = 0;
    let issued = 0;
    let newBook = 0;

    books.forEach((book,index)=>{

        if(book.status === "Available") available++;
        if(book.status === "Issued") issued++;
        if(book.status === "New") newBook++;

        table.innerHTML += `
        <tr>
            <td>${book.name}</td>
            <td>${book.author}</td>
            <td>${book.status}</td>
            <td>
                <button class="delete-btn"
                onclick="deleteBook(${index})">
                Delete
                </button>
            </td>
        </tr>
        `;
    });

    document.getElementById("totalBooks").innerText = books.length;
    document.getElementById("availableBooks").innerText = available;
    document.getElementById("issuedBooks").innerText = issued;
    document.getElementById("newBooks").innerText = newBook;
}

function deleteBook(index){
    books.splice(index,1);
    displayBooks();
}

</script>

</body>
</html>
