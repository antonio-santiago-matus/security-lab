# Git y GitHub: lo que aprendi hoy

## La regla de oro

Los comandos de Git se corren ADENTRO de la carpeta del repo.
Si estoy afuera, Git marca error porque no encuentra el .git.

## Comandos que use

    git status
    git add README.md
    git commit -m "mensaje del cambio"
    git push
    git remote -v
    git log --oneline -3

## Conectar con GitHub

    sudo apt install gh
    gh auth login
    git remote add origin https://github.com/antonio-santiago-matus/security-lab.git
    git push -u origin main

## Errores que me salieron

- Corri git remote -v fuera del repo y pense que no tenia remote.
  En realidad ni siquiera estaba adentro.
- El codigo de gh auth login: el cero trae bolita adentro,
  la letra O es el ovalo limpio.
- En la terminal pegar es Ctrl + Shift + V, no Ctrl + V.

## El ciclo de siempre

1. Editar el archivo
2. git status para ver que cambio
3. git add archivo
4. git commit -m "que hice"
5. git push para subirlo a GitHub
