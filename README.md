# SQL Book Database Analysis

Este proyecto realiza un análisis detallado de una base de datos de libros mediante consultas SQL. La base incluye información sobre títulos, autores, editoriales, calificaciones de usuarios y reseñas. El objetivo principal es comprender el mercado editorial, evaluar el comportamiento de los usuarios más activos y explorar oportunidades para un nuevo producto relacionado con libros.

---

## 📌 Objetivo

- Analizar una base de datos compuesta por libros, autores, editoriales, calificaciones y reseñas.
- Identificar patrones de publicación por año.
- Detectar editoriales y autores con mayor producción.
- Evaluar la actividad y comportamiento de los usuarios dentro del sistema.
- Comprender la correlación entre calificaciones y reseñas.
- Generar insights que puedan apoyar una propuesta de valor para un nuevo producto de libros.

---

## 🗄️ Descripción de las Tablas

### **books**
- `book_id` — identificador del libro  
- `author_id` — identificador del autor  
- `title` — título del libro  
- `num_pages` — número de páginas  
- `publication_date` — fecha de publicación  
- `publisher_id` — editorial  

### **authors**
- Información sobre autores registrados en el sistema.

### **publishers**
- Datos de editoriales que publican los libros.

### **ratings**
- `username` — usuario que calificó  
- `book_id` — libro calificado  
- `rating` — puntuación dada (1–5)

### **reviews**
- `review_id`  
- `username`  
- `book_id`  
- `text` — texto de la reseña  

---

## 🧹 Preparación e Inspección Inicial

- Verificación estructural de todas las tablas.
- Conteo de filas, columnas y valores nulos.
- Exploración de relaciones entre entidades.
- Revisión del ERD (diagrama de entidad–relación) para comprender la estructura.

---

## 📊 Análisis Realizado

- **Publicaciones por año:**  
  Se observó que el 81.9% de los títulos fueron publicados después del año 2000.

- **Editoriales más productivas:**  
  *Penguin Books* destaca como la editorial con mayor número de publicaciones.  
  *Hachette* sobresale por producir libros de mayor número de páginas.

- **Autores más influyentes:**  
  J.K. Rowling y la ilustradora Mary GrandPré destacan en calificaciones y aceptación por parte del público.

- **Actividad de usuarios:**  
  Los usuarios que califican más de 50 libros tienden a escribir en promedio unas 24 reseñas, lo que indica un segmento altamente participativo.

---

## 🧪 Consultas SQL Relevantes

Entre las consultas incluidas están:

- Conteo de publicaciones por año.
- Ranking de editoriales según total de libros publicados.
- Identificación de autores con mayor número de obras.
- Relación entre calificaciones y reseñas.
- Promedio de reseñas realizadas por usuarios altamente activos.

---

## 📈 Resultados Principales

- El mercado editorial moderno muestra un aumento significativo en publicaciones después del 2000.
- Algunas editoriales producen más cantidad, mientras otras destacan por el volumen y calidad de las obras.
- Los usuarios altamente activos son clave para la interacción y retroalimentación dentro de la plataforma.
- Existen bases sólidas para diseñar un producto enfocado en usuarios que consumen y reseñan libros de manera intensiva.

---

## 🛠 Tecnologías Utilizadas

- **SQL**
- **PostgreSQL**
- **Python (para consultas complementarias)**
- **Jupyter Notebook**

---

## 📁 Archivos del Proyecto

- `sql-book-database-analysis.ipynb` — Notebook con todas las consultas y análisis.
- Tablas originales de libros, autores, editoriales, ratings y reseñas (dependiendo de acceso en entorno).

---

## 📬 Contacto

Proyecto desarrollado como parte del portafolio analítico de **Monica Baca**.
