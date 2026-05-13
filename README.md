# SABES-VALLE-DORADO
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>DANIEL</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background-color: #f2f2f2;
}

header {
    background-color: #0066cc;
    color: white;
    text-align: center;
    padding: 15px;
}

nav {
    background-color: #003366;
}

nav a {
    color: white;
    padding: 14px 20px;
    display: inline-block;
    text-decoration: none;
}

nav a:hover {
    background-color: #0055aa;
}

section {
    padding: 20px;
}

input, button {
    margin: 5px;
    padding: 8px;
}

</style>
</head>

<body>

<header>
    <h1>SABES Valle Dorado</h1>
    <p>Sistema Escolar</p>
</header>

<nav>
    <a href="#inicio">Inicio</a>
    <a href="#login">Iniciar Sesión</a>
    <a href="#panel">Panel Alumno</a>
</nav>

<section id="inicio">
    <h2>Bienvenido</h2>
    <p>Plataforma escolar para alumnos del SABES Valle Dorado.</p>
</section>

<section id="login">
    <h2>Iniciar Sesión / Registro</h2>

    <input type="text" id="nombre" placeholder="Nombre del alumno">
    <input type="password" id="password" placeholder="Contraseña">
    <br>
    <button onclick="registrar()">Registrarse</button>
    <button onclick="login()">Iniciar Sesión</button>

    <p id="mensaje"></p>
</section>

<section id="panel">
    <h2>Panel del Alumno</h2>

    <p><b>Alumno:</b> <span id="usuarioActivo"></span></p>

    <h3>Calificaciones</h3>
    <input type="text" id="materia" placeholder="Materia">
    <input type="number" id="calificacion" placeholder="Calificación">
    <button onclick="guardarCalificacion()">Guardar</button>

    <h3>Asistencia</h3>
    <select id="asistencia">
        <option>Presente</option>
        <option>Falta</option>
    </select>
    <button onclick="guardarAsistencia()">Guardar</button>

    <h3>Datos Guardados</h3>
    <ul id="listaDatos"></ul>

</section>

<script>

let usuarioActual = null;

function registrar() {
    let nombre = document.getElementById("nombre").value;
    let pass = document.getElementById("password").value;

    if (nombre && pass) {
        let alumno = {
            password: pass,
            datos: []
        };

        localStorage.setItem(nombre, JSON.stringify(alumno));
        document.getElementById("mensaje").innerText = "Alumno registrado ✅";
    }
}

function login() {
    let nombre = document.getElementById("nombre").value;
    let pass = document.getElementById("password").value;

    let alumno = JSON.parse(localStorage.getItem(nombre));

    if (alumno && alumno.password === pass) {
        usuarioActual = nombre;
        document.getElementById("usuarioActivo").innerText = nombre;
        mostrarDatos();
