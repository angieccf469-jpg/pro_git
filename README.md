Informe sobre Git y GitHub
🔹 ¿Qué es Git?

Git es un sistema de control de versiones que permite guardar los cambios que se hacen en los archivos de un proyecto, y regresar a versiones anteriores si es necesario.
Sirve para trabajar en equipo y mantener un historial de los avances del proyecto.

🔹 ¿Qué es GitHub?

GitHub es una plataforma en línea donde se guardan los proyectos que usan Git.
Permite compartir código, colaborar con otras personas y almacenar los repositorios en la nube.

- Principales comandos de Git
Comando	Descripción
git init	Inicia un nuevo repositorio local en la carpeta.
git add .	Agrega todos los archivos al área de preparación (stage).
git commit -m "mensaje"	Guarda los cambios en la versión local con un mensaje.
git branch -M main	Cambia o crea la rama principal llamada “main”.
git remote add origin URL	Conecta el repositorio local con el remoto en GitHub.
git push -u origin main	Envía (sube) los archivos al repositorio remoto.
git status	Muestra el estado de los archivos (si hay cambios pendientes o no).

- Paso a paso para subir un proyecto a GitHub

.Abrir la terminal en la carpeta del proyecto.

.Escribir git init para iniciar el repositorio local.

.Crear o editar un archivo, por ejemplo README.md.

.Agregar los archivos con git add .

.Guardar los cambios con git commit -m "Primer commit".

.Conectar el repositorio local con GitHub:
git remote add origin https://github.com/angieccf469-jpg/pro_git.git

.Enviar los archivos a GitHub:
git push -u origin main

- Evidencias
(captura1.png)
(captura2.png)
(captura3.png)
(captura4.png)
(captura5.png)