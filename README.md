# 💍 Invitación Web – Proyecto Demo

Este repositorio contiene una **invitación web interactiva** desarrollada con tecnologías web estándar. El proyecto nace como una invitación real de casamiento y luego se adapta a una **versión demo**, reemplazando datos personales por personajes ficticios (Peeta Mellark y Katniss Everdeen – *Los Juegos del Hambre*), con el objetivo de poder compartirlo públicamente como proyecto de portfolio.

---

## 🎯 Objetivo del proyecto

* Diseñar una **landing page responsive** y visualmente atractiva.
* Implementar un **formulario de confirmación de asistencia (RSVP)**.
* Conectar el formulario con **Google Sheets** como base de datos.
* Trabajar buenas prácticas de HTML, CSS y JavaScript puro.
* Separar lógica, estilos y estructura.

---

## 🛠️ Tecnologías y herramientas utilizadas

### Frontend

* **HTML5**

  * Estructura semántica (`header`, `section`, `footer`, etc.)
  * Formularios accesibles

* **CSS3**

  * Variables CSS (`:root`)
  * Flexbox y Grid
  * Diseño responsive (mobile-first)
  * Animaciones y transiciones

* **JavaScript (Vanilla JS)**

  * Manipulación del DOM
  * Manejo de eventos
  * Envío de datos vía `fetch`
  * Separación de lógica por responsabilidades

---

### Backend (sin servidor)

* **Google Sheets** como base de datos
* **Google Apps Script** como backend ligero

  * Recepción de datos del formulario
  * Escritura en Sheets
  * Endpoint tipo API REST (`doPost`)

---

## 📂 Estructura del proyecto

```text
├── index.html        # Estructura principal
├── style.css         # Estilos globales
├── main.js           # Lógica JS (formulario, interacciones)
└── README.md         # Documentación del proyecto
```

---

## 🧠 Conceptos clave aplicados

* Separación de responsabilidades (HTML / CSS / JS)
* Uso de APIs externas (Google Apps Script)
* Formularios sin recarga de página
* Responsive Design
* Reutilización del proyecto cambiando solo endpoints y assets

---
## 📊 Visualización de datos (Google Sheets)

Para fines demostrativos, este proyecto expone un Google Sheets en modo solo lectura, donde cualquier persona puede ver en tiempo real cómo se cargan los datos enviados desde el formulario.

🔗 Google Sheets (solo lectura):
https://docs.google.com/spreadsheets/d/1rvfw_rVrmH9im-TFK-PUuZ3DneFklpJs0U3uFUslzB4/edit?gid=0#gid=0

⚠️ El Sheet utilizado en esta demo:
- No contiene datos personales reales
- Está configurado como solo lectura
- Utiliza información ficticia

## 🔗 Flujo de datos (RSVP)

1. Usuario completa el formulario
2. JavaScript captura los datos
3. `fetch()` envía la información al endpoint de Apps Script
4. Apps Script guarda los datos en Google Sheets
5. Se devuelve una respuesta al frontend

---

## 🚀 Cómo reutilizar el proyecto

1. Clonar el repositorio
2. Crear un **Google Sheet nuevo**
3. Crear un **Apps Script nuevo** vinculado a ese Sheet
4. Publicar el Script como Web App
5. Reemplazar la URL del endpoint en `main.js`

```js
const SCRIPT_URL = "https://script.google.com/macros/s/XXXXXXXX/exec";
```

---

## 📌 Posibles mejoras futuras

* Validaciones más avanzadas
* Panel de administración
* Confirmación por email
* Animaciones más complejas
* Migración a framework (React / Vue)

---

## 👤 Autor

**Leandro Calviño**

Estudiante de Ingeniería en Sistemas

Desarrollador web en formación

---

## 🏹 Disclaimer

Este proyecto utiliza personajes ficticios con fines educativos y demostrativos. No está afiliado ni relacionado oficialmente con *The Hunger Games*.

### 🤖 Uso de Inteligencia Artificial

Durante el desarrollo del proyecto se utilizó Inteligencia Artificial como herramienta de apoyo, principalmente para:

- Resolución de dudas técnicas
- Mejora de estructura y organización del código
- Revisión de buenas prácticas
- Apoyo en documentación
- La arquitectura, implementación y decisiones finales del proyecto fueron realizadas y validadas por el autor.
