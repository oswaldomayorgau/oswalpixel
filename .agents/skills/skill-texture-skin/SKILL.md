---
name: skill-texture-skin
description: Habilidad para cambiar la textura de la piel de un personaje dentro de una imagen, por una textura específica. Las imágenes resultantes deben tener formato, calidad y resolución óptimos para Instagram (Post o Reels).
---

# Skill: Texture Skin (skill-texture-skin)

Esta habilidad permite tomar una imagen proporcionada por el usuario e intervenir exclusivamente en las áreas de piel del personaje principal para reemplazarlas o superponerlas con una imagen de textura proveniente del directorio local de texturas de piel.

## 1. Directorio de Texturas
Las texturas de piel permitidas para esta habilidad se encuentran en:
`d:\Antigravity\OswalArt\texturas\skin`

**Formatos aceptados:**
- **Imágenes:** (PNG, JPG, WEBP) para aplicaciones directas.
- **Archivos Markdown (.md):** Descripciones técnicas y estéticas de texturas (ej. `rock.md`) que deben leerse y usarse como base para el prompt de generación.

## 2. Instrucciones de Ejecución (Procedimiento)

1.  **Verificar Entradas:**
    *   Revisa que el usuario haya subido la imagen del personaje a editar.
    *   Verifica si el usuario indicó qué textura de piel en `d:\Antigravity\OswalArt\texturas\skin` se debe aplicar. **Si no especificó una textura:** Usa `list_dir` y pregunta cuál desea usar.
    *   **Validación de Formato (Obligatorio):** Verifica si el usuario especificó si quiere formato **Post** (1:1 o 4:5) o **Reel/Story** (9:16). **Si no lo ingresó, DEBES PREGUNTARLO antes de proceder con el procesamiento.**

2.  **Edición y Aplicación de Textura:**
    *   Si la textura seleccionada es un archivo **.md**, lee su contenido (`view_file`) y úsalo como guía detallada para construir el prompt de la herramienta `generate_image`.
    *   Si la textura es una **imagen**, sube tanto la imagen original como la textura al contexto de la herramienta.
    *   **Prompt de Generación:** Instruye al modelo de imagen para que aplique la textura de entrada específicamente sobre las zonas de la piel humana/del personaje expuestas en la imagen original, sin alterar la ropa, el cabello y preservando los rasgos faciales clave.

3.  **Formato para Redes Sociales (Instagram):**
    *   Asegúrate de que la petición especifique una salida de **alta calidad y alta resolución**.
    *   Verifica si el uso está destinado a un "Instagram Post" (ratio 1:1 o 4:5) o "Instagram Reel / Story" (ratio 9:16). Ajusta el recorte o pide al usuario que defina el formato si falta ese detalle.

## 3. Destino de las Creaciones
Todas las imágenes resultantes de esta habilidad deben guardarse obligatoriamente en el siguiente directorio:
`d:\Antigravity\OswalArt\.agents\skills\Creations`

Asegúrate de copiar o guardar el archivo generado en esta ubicación con un nombre descriptivo (ej. `snoopy_rock_lava.png`).

## 4. Restricciones y Casos Borde
*   **Aislamiento de la Textura:** La textura de "skin" (ej. escamas, metal, tatuajes, madera, etc.) solo debe mapearse a lo que originalmente se identifica como piel.
*   **Uso de Archivos Locales:** Evita generar texturas procedimentales "al vuelo" a menos que no haya archivos en la carpeta de localizaciones. Prioriza las texturas pre-definidas del directorio `texturas\skin`.
