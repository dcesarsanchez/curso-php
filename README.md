# Curso PHP

Ejercicios, ejemplos y tareas en **PHP 8** del módulo *Desarrollo Web en Entorno Servidor* (2.º DAW, curso 2026–2027, IES Tetuán de las Victorias).

Es mi repositorio de trabajo del módulo: sigue la misma estructura que el de clase y se va actualizando a medida que avanza el curso.

## Qué se practica

- Sintaxis básica, arrays y funciones
- Formularios, validación y subida de ficheros
- Sesiones y protección frente a ataques CSRF
- Programación orientada a objetos: clases, herencia, interfaces, traits y métodos mágicos
- Acceso a bases de datos con PDO y MySQL, CRUD y patrón MVC

## Tareas destacadas

| Tarea | Qué es |
| --- | --- |
| [`tareas/foro_v1.1/`](tareas/foro_v1.1/) | Miniforo en tres versiones: sin sesiones, con sesiones y con protección CSRF (incluye un ejemplo del ataque) |
| [`tareas/crud-productosPDO/`](tareas/crud-productosPDO/) | CRUD de productos con PDO y estructura MVC |
| [`tareas/pruebaPDO/`](tareas/pruebaPDO/) | CRUD sencillo con PDO y patrón repositorio, con su script SQL |
| [`tareas/fruteria/`](tareas/fruteria/) | Pedido de fruta guardado en sesión, con vistas separadas |
| [`tareas/casino/`](tareas/casino/) | Juego de apuestas con sesiones y cookies |
| [`tareas/biciElectrica/`](tareas/biciElectrica/) | Clase `BiciElectrica` que carga datos desde un CSV |
| [`tareas/formularioImg/`](tareas/formularioImg/) | Formulario de jugador con subida de imagen PNG |
| `tareas/EjercicioDados.php`, `tareas/piedraPapelTijera.php` | Minijuegos: cinco dados y piedra, papel o tijera |

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `soluciones01/` … `soluciones09/` | Relaciones de ejercicios de cada tema |
| `ejemplosformularios/` | Formularios, envío de ficheros y vistas con buffer |
| `POO_ejemplos/` | Programación orientada a objetos |
| `BD_PDO_ejemplos/` | PDO, CRUD y control de acceso con MVC |
| `tareas/` | Tareas de clase |
| `exam/` | Ejercicios de examen |
| `testphp/` | Pruebas |

## Cómo ejecutarlo

Necesitas PHP 8. Desde la carpeta del ejercicio:

```bash
php -S localhost:8000
```

y abre `http://localhost:8000` en el navegador.

Los ejercicios con base de datos necesitan MySQL o MariaDB. Importa el script `.sql` de la carpeta (por ejemplo, `mysql -u root -p < tareas/pruebaPDO/tienda_demo.sql`) y revisa los datos de conexión en su `config.php`.

---

Cesar Sanchez · [@dcesarsanchez](https://github.com/dcesarsanchez)
