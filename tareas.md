# � Checklist de Aprendizaje - Programación para Principiantes

> Plan práctico para aprender GitHub, Visual Studio Code, GitHub Pages e Innerloop desde cero

---

## ✅ 1. Fundamentos de GitHub

- [ ] Crear una cuenta en GitHub (https://github.com)
- [ ] Verificar tu correo electrónico en GitHub
- [ ] Completa tu perfil de GitHub con tu nombre y foto
- [ ] Lee la página "Hello World" de GitHub (guía básica)
- [ ] Entiende qué es un repositorio (carpeta de proyecto en GitHub)
- [ ] Entiende qué es un commit (guardar cambios)
- [ ] Entiende qué es un branch (rama o versión del proyecto)
- [ ] Crea tu primer repositorio público en GitHub
- [ ] Añade un archivo README.md a tu repositorio
- [ ] Realiza tu primer commit directamente en GitHub (editar archivo)

---

## ✅ 2. Instalación de Visual Studio Code

- [ ] Descargar Visual Studio Code desde https://code.visualstudio.com
- [ ] Instalar Visual Studio Code en tu computadora
- [ ] Abrir VS Code y familiarizarte con la interfaz
- [ ] Ubicar el panel de archivos (a la izquierda)
- [ ] Ubicar el editor de código (en el centro)
- [ ] Ubicar la terminal integrada (abajo)
- [ ] Abrir una carpeta en VS Code
- [ ] Crear un archivo de prueba (test.txt)
- [ ] Escribir texto en el archivo
- [ ] Guardar el archivo (Ctrl+S)

---

## ✅ 3. Git Básico en tu Computadora

- [ ] Descargar Git desde https://git-scm.com
- [ ] Instalar Git en tu computadora
- [ ] Abrir la terminal/cmd en tu computadora
- [ ] Configurar tu nombre en Git: `git config --global user.name "Tu Nombre"`
- [ ] Configurar tu email en Git: `git config --global user.email "tu@email.com"`
- [ ] Crear una carpeta para tu proyecto
- [ ] Abrir esa carpeta en VS Code
- [ ] Abrir terminal en VS Code (Ver > Terminal)
- [ ] Inicializar Git en tu carpeta: `git init`
- [ ] Crear un archivo README.md
- [ ] Verificar cambios con: `git status`

---

## ✅ 4. Conexión entre GitHub y tu Computadora

- [ ] Generar una clave SSH en tu computadora
- [ ] Copiar tu clave SSH pública
- [ ] Agregar tu clave SSH a GitHub (Configuración > SSH Keys)
- [ ] Clonar un repositorio de GitHub a tu computadora
- [ ] Entender qué significa "clonar" un repositorio
- [ ] Hacer cambios a un archivo en tu carpeta local
- [ ] Hacer commit de cambios: `git add .` y `git commit -m "Mensaje"`
- [ ] Hacer push (subir cambios a GitHub): `git push`
- [ ] Verificar en GitHub que tus cambios aparecen
- [ ] Hacer pull (descargar cambios): `git pull`

---

## ✅ 5. Visual Studio Code - Características Principales

- [ ] Instalar extensión "Git Graph" para ver historial
- [ ] Instalar extensión "Markdown Preview Enhanced" para previsualizar Markdown
- [ ] Usar la paleta de comandos (Ctrl+Shift+P)
- [ ] Crear y guardar múltiples archivos en un proyecto
- [ ] Organizar archivos en carpetas
- [ ] Abrir la terminal integrada (Ctrl+Ñ)
- [ ] Ejecutar comandos básicos en la terminal
- [ ] Usar el panel de Source Control (icono rama)
- [ ] Visualizar cambios sin guardar
- [ ] Deshacer cambios (Ctrl+Z)

---

## ✅ 6. GitHub Pages - Crear tu Primer Sitio Web

- [ ] Comprender que GitHub Pages sirve para crear sitios web gratis
- [ ] Crear un nuevo repositorio con nombre: `tu-usuario.github.io`
- [ ] Reemplazar "tu-usuario" con tu nombre real de GitHub
- [ ] Clonar este repositorio a tu computadora
- [ ] Crear un archivo `index.html` en la carpeta
- [ ] Escribir contenido HTML básico en el archivo:
  - `<h1>Mi Primer Sitio Web</h1>`
  - `<p>¡Hola mundo!</p>`
- [ ] Guardar el archivo
- [ ] Hacer commit: `git add . && git commit -m "Agrego index.html"`
- [ ] Hacer push: `git push`
- [ ] Verificar tu sitio en: `https://tu-usuario.github.io`
- [ ] Editar el contenido HTML (agregar más texto o elementos)
- [ ] Hacer commit y push de los cambios
- [ ] Verificar que los cambios aparecen en tu sitio

---

## ✅ 7. HTML y CSS Básico para GitHub Pages

- [ ] Aprender qué es HTML (estructura de página web)
- [ ] Aprender qué es CSS (diseño y colores)
- [ ] Crear un archivo `style.css`
- [ ] Agregar estilos básicos:
  ```
  body { background-color: lightblue; }
  h1 { color: navy; }
  ```
- [ ] Vincular CSS en tu `index.html`: `<link rel="stylesheet" href="style.css">`
- [ ] Agregar una imagen a tu sitio web
- [ ] Crear una lista de elementos
- [ ] Crear un párrafo con múltiples líneas
- [ ] Cambiar colores de fondo
- [ ] Cambiar tamaño de letras
- [ ] Hacer commit de cambios
- [ ] Verificar cambios en tu sitio web

---

## ✅ 8. Innerloop - Introducción

- [ ] Visitar el sitio oficial de Innerloop: https://innerloop.io
- [ ] Crear una cuenta en Innerloop
- [ ] Verificar tu correo electrónico en Innerloop
- [ ] Completar tu perfil básico
- [ ] Entender que Innerloop es una plataforma de desarrollo local
- [ ] Descargar Innerloop CLI (herramienta de línea de comandos)
- [ ] Instalar Innerloop CLI en tu computadora
- [ ] Verificar instalación: `innerloop --version`
- [ ] Leer la documentación básica de Innerloop
- [ ] Crear tu primer archivo de configuración de Innerloop

---

## ✅ 9. Innerloop - Configuración Inicial

- [ ] Navegar a la carpeta de tu proyecto en terminal
- [ ] Inicializar Innerloop: `innerloop init`
- [ ] Responder las preguntas de configuración
- [ ] Revisar el archivo `.innerloop.yaml` creado
- [ ] Entender qué significa cada sección del archivo
- [ ] Agregar tu repositorio de GitHub a Innerloop
- [ ] Configurar el tipo de ambiente (desarrollo, producción)
- [ ] Crear tu primer workflow en Innerloop
- [ ] Ejecutar: `innerloop build`
- [ ] Verificar que no hay errores

---

## ✅ 10. Innerloop - Primer Proyecto Práctico

- [ ] Crear un proyecto simple (ej: sitio web HTML/CSS)
- [ ] Agregar el proyecto a Innerloop
- [ ] Configurar el archivo `.innerloop.yaml` para tu proyecto
- [ ] Ejecutar `innerloop run` para probar localmente
- [ ] Verificar que el proyecto funciona en tu máquina
- [ ] Hacer cambios al código
- [ ] Ejecutar `innerloop build` nuevamente
- [ ] Verificar cambios se aplican correctamente
- [ ] Hacer commit de cambios a GitHub
- [ ] Hacer push a GitHub
- [ ] Verificar que todo funciona en GitHub Pages

---

## ✅ 11. Git Avanzado (Básico útil)

- [ ] Crear un branch nuevo: `git checkout -b mi-rama`
- [ ] Cambiar entre branches
- [ ] Hacer cambios en tu nuevo branch
- [ ] Hacer commit en el nuevo branch
- [ ] Hacer push del branch: `git push origin mi-rama`
- [ ] Crear un Pull Request (PR) en GitHub
- [ ] Revisar cambios en el PR
- [ ] Hacer merge del PR a main
- [ ] Eliminar el branch después del merge
- [ ] Entender qué es un conflicto de merge (teórico)

---

## ✅ 12. Documentación del Proceso de Aprendizaje

### Crear tu diario de aprendizaje

- [ ] Crear un archivo `APRENDIZAJE.md` en tu repositorio
- [ ] Documentar qué aprendiste sobre GitHub
- [ ] Documentar qué aprendiste sobre Git
- [ ] Documentar qué aprendiste sobre Visual Studio Code
- [ ] Documentar qué aprendiste sobre GitHub Pages
- [ ] Documentar qué aprendiste sobre Innerloop
- [ ] Agregar ejemplos de comandos que usaste
- [ ] Describir los pasos del primer proyecto completado
- [ ] Anotar problemas que encontraste y cómo los solucionaste
- [ ] Hacer commit de tu diario de aprendizaje

### Documentación en README

- [ ] Actualizar tu `README.md` principal
- [ ] Explicar en qué contexto aprendiste estas herramientas
- [ ] Agregar una sección de "Cómo empezar"
- [ ] Incluir comandos básicos útiles
- [ ] Agregar links a recursos externos
- [ ] Describir tu primer proyecto completado
- [ ] Incluir hints o tips que aprendiste
- [ ] Hacer commit de los cambios
- [ ] Hacer push a GitHub

### Crear ejemplos documentados

- [ ] Crear una carpeta `ejemplos/` en tu repositorio
- [ ] Guardar código de ejemplo que funcionó
- [ ] Agregar comentarios explicativos en cada ejemplo
- [ ] Crear un `ejemplos/README.md` índice
- [ ] Explicar qué hace cada ejemplo
- [ ] Incluir cómo ejecutar cada ejemplo
- [ ] Hacer commit y push de ejemplos

---

## 🎉 Proyecto Final Integrador

- [ ] Crear un sitio web en GitHub Pages usando todo lo aprendido
- [ ] Incluir HTML, CSS y contenido propio
- [ ] Usar un repositorio en GitHub
- [ ] Documentar el proceso completo
- [ ] Hacer al menos 5 commits importantes
- [ ] Usar branches y hacer un Pull Request
- [ ] Actualizar la documentación
- [ ] Compartir el link de tu sitio web
- [ ] Revisar que todo funciona correctamente
- [ ] ¡Celebrar tu primer proyecto completado! 🚀

---

**Estado:** Iniciado febrero 7, 2026  
**Objetivo:** Completar todas las tareas ✨
