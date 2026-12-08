# Museo Aventura, corrección de audio y referencias reales

## Qué cambia
- 18 archivos OGG pregrabados en `audio/`, reproducidos mediante el control HTML5. No dependen de SpeechSynthesis ni de las voces instaladas en Android.
- La voz es sintética de eSpeak, por lo que no es una interpretación humana expresiva.
- Para las 9 obras del Prado se han configurado enlaces a posibles reproducciones completas en Wikimedia Commons. **No se han podido descargar ni validar individualmente todos esos enlaces** por bloqueo de acceso a los servidores externos; algunos pueden fallar.
- Para las 9 obras del Reina Sofía no se incluyen reproducciones sin derechos verificados. Se permite cargar una fotografía propia en el dispositivo, sin subirla al servidor.
- Las fotos añadidas se guardan en el navegador del móvil. Para uso offline de esas imágenes, deben añadirse antes de desconectarse.

## Actualizar GitHub Pages
Descomprime y sube todos los archivos y la carpeta `audio/` a la raíz de tu repositorio, reemplazando los anteriores. Comprueba que `index.html` está en la raíz. Espera a que GitHub Pages despliegue la actualización. En Chrome, cierra y reabre la PWA. Si ves contenido antiguo, borra los datos de ese sitio y vuelve a instalarla (esto elimina el progreso local).

## Límites
- No se ha probado la versión en un Android real.
- Los enlaces externos de imágenes no están garantizados, y no son recursos offline precargados.
- No se garantiza que las salas indicadas sigan vigentes.
- Las narraciones son más cortas que el objetivo original de 45–90 segundos.
- No se ha actualizado el sitio de GitHub del usuario.
