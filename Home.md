# Lista de Tareas Moderna - Una PWA con Firebase

![Banner de la Aplicación](https://via.placeholder.com/1200x400/6a11cb/FFFFFF?text=Lista+de+Tareas+Moderna)

Este proyecto es una **aplicación web progresiva (PWA)** para la gestión de tareas, construida con **HTML, CSS y JavaScript puro**, y potenciada por **Firebase** para la autenticación y la base de datos en tiempo real. La aplicación es completamente funcional sin conexión, instalable en dispositivos móviles y de escritorio, y cuenta con un sistema de despliegue automático.

[![Estado del Despliegue](https://github.com/Frederickiribarren/lista-de-tareas/actions/workflows/deploy.yml/badge.svg)](https://github.com/Frederickiribarren/lista-de-tareas/actions/workflows/deploy.yml)

## ✨ Características Principales

- **Autenticación de Usuarios**: Sistema de inicio de sesión y registro seguro con Firebase Auth.
- **Gestión de Tareas**: Crea, mueve y elimina tareas en tres estados: Pendientes, En Progreso y Terminadas.
- **Persistencia de Datos**: Las tareas se guardan en tiempo real en Firestore y se sincronizan entre dispositivos.
- **Funcionalidad Offline**: La aplicación es completamente funcional sin conexión a internet gracias a un Service Worker.
- **Instalable (PWA)**: Se puede instalar en el escritorio o en la pantalla de inicio de un dispositivo móvil.
- **Diseño Responsivo**: Interfaz adaptada para una experiencia óptima tanto en escritorio como en móviles.
- **Notificaciones de Actualización**: Avisa al usuario cuando hay una nueva versión disponible y permite actualizar con un solo clic.
- **Exportación a PDF**: Permite descargar la lista de tareas actual en formato PDF.

## 🛠️ Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3 (con variables), JavaScript (ES6+)
- **Backend y Base de Datos**: Firebase (Authentication, Firestore)
- **Librerías**:
    - [SweetAlert2](https://sweetalert2.github.io/): Para diálogos y notificaciones elegantes.
    - [html2pdf.js](https://github.com/eKoopmans/html2pdf.js): Para la funcionalidad de exportación a PDF.
- **DevOps**: [GitHub Actions](https://github.com/features/actions) para Integración y Despliegue Continuo (CI/CD).

## 🚀 Instalación y Uso

Para ejecutar este proyecto en tu entorno local, sigue estos pasos:

1.  **Clona el repositorio**:
    ```bash
    git clone https://github.com/Frederickiribarren/lista-de-tareas.git
    cd lista-de-tareas
    ```

2.  **Configura Firebase**:
    - Crea un nuevo proyecto en la [Consola de Firebase](https://console.firebase.google.com/).
    - Habilita **Authentication** (con el proveedor "Correo electrónico/Contraseña") y **Firestore Database**.
    - Copia la configuración de tu proyecto de Firebase y pégala en la parte superior del archivo `js/auth.js`.
    - Aplica las reglas de seguridad de `firestore.rules` en la pestaña "Reglas" de tu base de datos Firestore.

3.  **Ejecuta la aplicación**:
    - La forma más sencilla de ejecutar el proyecto es usando una extensión de servidor en vivo para tu editor de código, como **Live Server** para Visual Studio Code.
    - Haz clic derecho en `index.html` y selecciona "Open with Live Server".

## 📈 Proceso de Desarrollo y Commits Relevantes

Este proyecto fue un proceso iterativo. A continuación, se destacan los commits más importantes que marcaron la evolución de la aplicación.

- **`feat: Initial task management structure`**:
    - **Descripción**: Creación de la estructura HTML y CSS inicial. Implementación de la lógica básica para añadir tareas al DOM y el sistema de arrastrar y soltar para escritorio.

- **`feat: Implement Firebase authentication`**:
    - **Descripción**: Integración de Firebase Auth. Se diseñó una interfaz de doble panel para el registro e inicio de sesión en escritorio.
    - **Desafío y Solución**: La interfaz de escritorio no era usable en móviles. Se resolvió implementando un modal de SweetAlert2 para el registro en pantallas pequeñas.

- **`feat: Convert to Progressive Web App (PWA)`**:
    - **Descripción**: Se añadieron el `manifest.json` y un `sw.js` (Service Worker) para hacer la aplicación instalable y funcional sin conexión.
    - **Desafío y Solución**: Se corrigieron errores de rutas de iconos y de `fetch` en modo offline mejorando la estrategia de caché a "Stale-While-Revalidate".

- **`ci: Add GitHub Actions workflow for automatic deployment`**:
    - **Descripción**: Creación de un flujo de trabajo (`deploy.yml`) para automatizar el despliegue a GitHub Pages.
    - **Desafío y Solución**: Se solucionó un error de permisos (`Permission denied`) otorgando permisos de escritura a la acción de despliegue.

- **`feat: Add PWA update notification system`**:
    - **Descripción**: Implementación de un sistema de notificación no intrusivo que avisa al usuario cuando hay una nueva versión de la aplicación disponible, con opciones para actualizar o descartar.

- **`refactor: Improve mobile UX for task movement`**:
    - **Descripción**: Se reemplazó el "arrastrar y soltar" en móviles por un menú de acción contextual más intuitivo y rápido, que aparece al tocar una tarea.

- **`fix: Implement Firestore security rules`**:
    - **Descripción**: Se añadieron reglas de seguridad en `firestore.rules` para garantizar que cada usuario solo pueda acceder y modificar sus propias tareas, solucionando una vulnerabilidad crítica.
