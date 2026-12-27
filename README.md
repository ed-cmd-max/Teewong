# TAEWOONG | Plataforma de Gestión Deportiva

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

## Descripción

Plataforma web desarrollada para la gestión digital de una academia de taekwondo.

El sistema integra un portal institucional con herramientas administrativas orientadas al seguimiento deportivo, la gestión de estudiantes y el control de mensualidades.

## Demostración

[Acceder a la aplicación publicada](https://taewong.netlify.app/index.html)

## Funcionalidades principales

- Portal informativo de la academia.
- Gestión de estudiantes y perfiles.
- Seguimiento del progreso deportivo.
- Administración de mensualidades.
- Gestión de expedientes de estudiantes.
- Generación de documentos PDF.
- Aula virtual.
- Administración de galería multimedia.
- Gestión de usuarios y roles.
- Información de programas, horarios y costos.

## Arquitectura

El proyecto utiliza React y Vite para la interfaz web, Supabase para los servicios de backend y PostgreSQL para la persistencia de datos.

El frontend está desplegado en Netlify.

## Tecnologías utilizadas

| Componente | Tecnología |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Herramienta de construcción | Vite |
| Backend as a Service | Supabase |
| Base de datos | PostgreSQL |
| Despliegue | Netlify |
| Control de versiones | Git y GitHub |

## Estructura del proyecto

```text
Teewong/
├── public/
├── src/
│   ├── App.jsx
│   ├── AulaPage.jsx
│   ├── GalleryManager.jsx
│   ├── PaymentsPanel.jsx
│   ├── StudentDossierEditor.jsx
│   ├── StudentProgress.jsx
│   ├── dossierPdf.js
│   ├── lib/
│   ├── main.jsx
│   └── styles.css
├── supabase/
├── .env.example
├── package.json
├── vite.config.js
└── netlify.toml
```

## Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/ed-cmd-max/Teewong.git
cd Teewong
```

### 2. Instalar dependencias

```bash
npm ci
```

### 3. Configurar variables de entorno

Crear un archivo `.env` utilizando `.env.example` como referencia y configurar las credenciales correspondientes a un proyecto propio de Supabase.

### 4. Ejecutar la aplicación

```bash
npm run dev
```

### 5. Generar la versión de producción

```bash
npm run build
```

## Seguridad y privacidad

Las credenciales privadas y los datos personales de los estudiantes no deben publicarse en el repositorio.

## Autor

**Eduardo Céspedes Endara**

Software Developer | Full Stack & Mobile

[LinkedIn](https://www.linkedin.com/in/eduardo-céspedes/) | [GitHub](https://github.com/ed-cmd-max)
