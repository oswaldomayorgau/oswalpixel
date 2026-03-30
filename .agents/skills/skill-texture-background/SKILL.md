---
name: skill-texture-background
description: Habilidad para cambiar el fondo de una imagen por una textura específica, manteniendo intacto al personaje principal. Las imágenes resultantes deben tener formato, calidad y resolución óptimos para Instagram (Post o Reels).
---

# Skill: Texture Background (skill-texture-background)

Esta habilidad permite tomar una imagen proporcionada por el usuario, recortar o aislar al personaje principal y reemplazar el fondo original por una imagen de textura obtenida del directorio local de texturas de fondo.

## 1. Directorio de Texturas
Las texturas de fondo permitidas para esta habilidad se encuentran en:
`d:\Antigravity\OswalArt\texturas\background`

**Formatos aceptados:**
- **Imágenes:** (PNG, JPG, WEBP) para aplicaciones directas.
- **Archivos Markdown (.md):** Descripciones técnicas y estéticas de texturas que deben leerse y usarse como base para el prompt de generación.

## 2. Instrucciones de Ejecución (Procedimiento)

Cuando el usuario invoque esta habilidad, debes seguir estos pasos:

1.  **Verificar Entradas:**
    *   Asegúrate de que el usuario haya proporcionado la imagen base (la que contiene el personaje).
    *   Verifica si el usuario ha especificado qué textura de `d:\Antigravity\OswalArt\texturas\background` desea usar. **Si no especificó una textura:** Usa `list_dir` y pregunta cuál desea usar.
    *   **Validación de Formato (Obligatorio):** Verifica si el usuario especificó si quiere formato **Post** (1:1 o 4:5) o **Reel/Story** (9:16). **Si no lo ingresó, DEBES PREGUNTARLO antes de proceder con el procesamiento.**

2.  **Procesamiento de la Imagen (Generación/Edición):**
    *   Si la textura seleccionada es un archivo **.md**, lee su contenido (`view_file`) y úsalo como guía detallada para construir el prompt de la herramienta `generate_image`.
    *   Si la textura es una **imagen**, utiliza la herramienta `generate_image` (edit mode) pasándole la imagen del usuario y la textura seleccionada.
    *   **Prompt de Generación:** Instruye al modelo para que mantenga el personaje principal exacto y reemplace todo el fondo con la textura proporcionada (cuando se use una imagen, describe la textura brevemente según su nombre; si se usa un archivo `.md`, incluye los detalles allí descritos).

3.  **Formateo para Instagram:**
    *   Asegúrate de especificar en el prompt de generación o en la configuración de la imagen que el resultado debe tener **alta calidad y alta resolución**.
    *   El formato debe ser adecuado para Instagram, idealmente adaptándose a los formatos de Post (relación de aspecto 1:1 o 4:5) o Reels (relación de aspecto 9:16). Pregunta al usuario si prefiere formato Post o Reel si no lo especificó.

## 3. Destino de las Creaciones
Todas las imágenes resultantes de esta habilidad deben guardarse obligatoriamente en el siguiente directorio:
`d:\Antigravity\OswalArt\.agents\skills\Creations`

Asegúrate de copiar o guardar el archivo generado en esta ubicación con un nombre descriptivo (ej. `fondo_espacial_snoopy.png`).

## 4. Restricciones y Casos Borde
*   **Personaje Invicto:** El personaje en primer plano no debe verse alterado, desfigurado ni perder detalles importantes en el proceso de cambio de fondo.
*   **Texturas Fuera de Carpeta:** No utilices texturas de fondo generadas desde cero a menos que no haya opciones en la carpeta o el usuario lo solicite explícitamente y de manera excepcional. Prioriza *siempre* el directorio `texturas\background`.
