# LIBRARY
-- 1. Creando base de datos
CREATE DATABASE IF NOT EXISTS biblioteca;
USE biblioteca;

-- 2. Creacion de tablas 

CREATE TABLE IF NOT EXISTS usuarios (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    correo VARCHAR(50) UNIQUE
);

CREATE TABLE IF NOT EXISTS libros (
    id_libro INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    autor VARCHAR(50),
    disponible BOOLEAN DEFAULT TRUE
);

CREATE TABLE IF NOT EXISTS prestamos (
    id_prestamo INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT,
    id_libro INT,
    fecha_prestamo DATE,
    fecha_devolucion DATE,
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario),
    FOREIGN KEY (id_libro) REFERENCES libros(id_libro)
);

-- 3. Insertando datos (DML)

INSERT INTO usuarios (nombre, correo)
VALUES 
('Juan Perez', 'juan@gmail.com'),
('Maria Lopez', 'maria@gmail.com');

INSERT INTO libros (titulo, autor)
VALUES
('Cien años de soledad', 'Gabriel Garcia Marquez'),
('El principito', 'Antoine de Saint-Exupéry');

INSERT INTO prestamos (id_usuario, id_libro, fecha_prestamo)
VALUES (1, 1, CURDATE());

-- 4. Consultas (DML)

SELECT * FROM usuarios;
SELECT * FROM libros;
SELECT * FROM prestamos;

-- 5. Controles de acceso (DCL)
