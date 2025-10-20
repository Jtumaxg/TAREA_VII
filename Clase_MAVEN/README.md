# 📘 Proyecto Java - Conexión a MariaDB

Este proyecto en Java demuestra cómo conectar una base de datos **MariaDB** mediante **JDBC** para realizar operaciones básicas como insertar, asignar cursos, listar, actualizar y eliminar registros de estudiantes.

## 🧩 Descripción
El programa:
1. Se conecta a la base de datos `demo_bd` con usuario `root` y contraseña `*****`.
2. Inserta 3 estudiantes.
3. Asigna 2 cursos por estudiante.
4. Muestra los datos con un `JOIN`.
5. Permite actualizar el horario de un curso.
6. Elimina un estudiante (con eliminación en cascada).

## ⚙️ Requisitos
- Java 17+
- Maven
- MariaDB
- Driver JDBC de MariaDB

## 🗃️ Base de datos
```sql
CREATE DATABASE demo_bd;
USE demo_bd;

CREATE TABLE estudiante (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100),
  edad INT
);

CREATE TABLE cursos_asignados (
  id INT AUTO_INCREMENT PRIMARY KEY,
  estudiante_id INT,
  nombre VARCHAR(100),
  horario VARCHAR(50),
  FOREIGN KEY (estudiante_id) REFERENCES estudiante(id) ON DELETE CASCADE
);
