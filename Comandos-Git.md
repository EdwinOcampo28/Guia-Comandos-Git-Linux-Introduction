git init
iniciar un repositorio Git

git remote add origin "URL"
agregar repositorio remoto

git remote set-url origin "URL"
cambiar URL de repositorio remoto

git remote -v
verificar URL del repositorio remoto

git config --global user.name "TuNombre"
configurar nombre de usuario global

git config --global user.email "tuemail@correo.com"
configurar email global

git config --global core.editor "code --wait"
definir editor de código (VSCode)

git config --global -e
editar archivo de configuración global

git status
verificar estado del repositorio

git add .
añadir cambios al área de preparación (staging)

git commit -m "Mensaje"
guardar cambios con mensaje

git log
listar commits realizados

git branch
ver ramas o crear nuevas

git branch "NombreRama"
crear nueva rama

git checkout "NombreRama"
cambiar a otra rama

git checkout -b "NombreRama"
crear y cambiar a la nueva rama

git merge "NombreRama"
combinar rama con la rama actual

git fetch origin
traer cambios del repositorio remoto

git pull
traer y combinar cambios del repositorio remoto

git push
subir cambios al repositorio remoto

git rm "Archivo"
eliminar archivo del repositorio y staging

git clone "URL"
clonar repositorio remoto en local

#Edwin-Ocampo