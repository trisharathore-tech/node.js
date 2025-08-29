Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. It allows you to run JavaScript on the server side, enabling you to build scalable network applications. Node.js is event-driven, non-blocking, and designed for building fast and efficient applications.

mkdir my-node-project
cd my-node-project

npm init -y

npm install express


const http = require('http'); 


const server = http.createServer((req, res) => {
    res.statusCode = 200; 
    res.setHeader('Content-Type', 'text/plain'); 
    res.end('Hello, World!\n'); 
});


const PORT = 3000;


server.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}/`);
});


node server.js
Server running at http://localhost:3000/
Hello, World!