# 🛒 Product Catalog App

Una aplicación full-stack moderna que muestra y gestiona un catálogo de productos, construida con **React** en el frontend y **Django** en el backend.  
Diseñada con enfoque en **usabilidad, estética visual y experiencia de usuario** 🌸

![React](https://img.shields.io/badge/-React-61DAFB?style=flat&logo=react&logoColor=black)
![Django](https://img.shields.io/badge/-Django-092E20?style=flat&logo=django&logoColor=white)
![Material UI](https://img.shields.io/badge/-Material%20UI-0081CB?style=flat&logo=material-ui&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)

---

## 🌟 Características

- ✨ **Interfaz limpia y atractiva** con colores suaves y componentes de Material-UI  
- 📥 **Consumo de API REST** desde React hacia un servicio Django  
- ➕ **Formulario interactivo** para agregar nuevos productos en tiempo real  
- 📊 **Tabla dinámica** con datos estructurados y diseño responsivo  
- 🧪 Ideal para portafolio o base de futuros proyectos de inventario o e-commerce

---

## 🛠️ Tecnologías utilizadas

| Capa        | Tecnología         |
|-------------|--------------------|
| **Frontend** | React.js + Material-UI |
| **Backend**  | Django (Python)    |
| **Estilos**  | Material Design    |
| **API**      | REST (JSON)        |
| **Herramientas** | npm, pip, CORS |

---

## 📂 Estructura del proyecto

product-catalog-app/
├── backend/ # Servicio web en Django
│ └── api_productos/
│ └── productos/ # App con la API de productos
├── frontend/ # Aplicación React
│ └── lab10/
└── README.md

---

## ▶️ Cómo ejecutar el proyecto

### 1. Clona el repositorio
```bash
git clone https://github.com/madelein-milagros/product-catalog-app.git
cd product-catalog-app

2. Inicia el backend (Django)
cd backend
python -m venv venv
# Activa el entorno virtual (Windows):
venv\Scripts\Activate.ps1
pip install -r requirements.txt  # o instala manualmente: django django-cors-headers
python manage.py runserver

La API estará disponible en: http://localhost:8000/api/productos/

3. Inicia el frontend (React)
cd ../frontend/lab10
npm install
npm start
📸 Capturas de pantalla

<img width="765" height="424" alt="image" src="https://github.com/user-attachments/assets/b813c546-3845-4e93-aa26-9d4ffd3aa58f" />

<img width="812" height="402" alt="image" src="https://github.com/user-attachments/assets/b25621c5-7a03-4710-8435-fe312b43a516" />

---

## 📝 Notas para ti:

1. **Reemplaza los placeholders**:
   - En las imágenes: sube tus capturas a GitHub y actualiza los enlaces.
   - En el video: sube tu grabación a YouTube o Drive y pon el enlace real.

2. **Crea un `requirements.txt` en `backend/`** (opcional pero recomendado):
   ```txt
   django==5.0
   django-cors-headers==4.3.1

Hecho con ❤️ por Milagros
