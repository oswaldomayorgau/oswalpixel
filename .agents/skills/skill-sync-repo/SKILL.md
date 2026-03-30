---
name: skill-sync-repo
description: Sincroniza y sube todos los archivos del proyecto actual al repositorio GitHub oswaldomayorgau/oswalpixel.
---

# Skill: Sync Repo (skill-sync-repo)

Esta habilidad automatiza el proceso de inicialización, commit y subida de todos los archivos del proyecto al repositorio oficial en GitHub.

## 1. Repositorio de Destino
`https://github.com/oswaldomayorgau/oswalpixel.git`

## 2. Instrucciones de Ejecución

// turbo-all

1.  **Inicialización:** Si no existe el directorio `.git`, inicializa el repositorio local:
    ```powershell
    git init
    ```

2.  **Configuración de Remoto:** Asegura que el remoto `origin` esté configurado correctamente:
    ```powershell
    git remote remove origin
    git remote add origin https://github.com/oswaldomayorgau/oswalpixel.git
    ```

3.  **Seguimiento de Archivos:** Agrega todos los archivos nuevos y modificados al área de preparación:
    ```powershell
    git add .
    ```

4.  **Confirmación de Cambios:** Crea un commit con un mensaje descriptivo automático:
    ```powershell
    git commit -m "Update project files: Texturas y skins actualizadas"
    ```

5.  **Subida al Servidor:** Asegura que la rama principal sea `main` y sube los cambios:
    ```powershell
    git branch -M main
    git push -u origin main
    ```

## 3. Consideraciones
*   Esta habilidad asume que el usuario tiene configuradas las credenciales de GitHub (SSH o Git Credential Manager) en su sistema local.
*   Si hay conflictos, el usuario deberá resolverlos manualmente antes de reintentar el push.
