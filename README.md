# Museo Aventura · versión funcional inicial (NO publicación final)

## Qué incluye
- PWA sin framework ni servicios externos, con 9 misiones para Prado y 9 para Reina Sofía.
- Narraciones escritas y lectura por `speechSynthesis` (voz offline no garantizada en todos los teléfonos).
- Pistas, fotografía opcional sin envío, validación manual, puntos, progreso local y diploma imprimible.
- Service Worker que precarga los archivos incluidos. No contiene reproducciones de las obras.
- Enlace compartible con Web Share API o copia manual.

## Publicar gratis
1. Descomprime el ZIP y sube el contenido de esta carpeta a un repositorio de GitHub.
2. En Settings > Pages, selecciona Deploy from a branch, rama main, carpeta raíz.
3. Abre la URL HTTPS que GitHub Pages indique y espera a que termine la instalación del Service Worker.
4. Instala desde Chrome (Android) o Safari (iPhone), prueba con modo avión y registra evidencia real.
5. También puedes publicar los archivos estáticos con Cloudflare Pages.

## Modificar obras
Edita `data.json`. Cada museo tiene `route` con `title`, `artist`, `floor`, `room`, `challenge`, `question`, `narration` y `minutes`. Mantén identificadores únicos dentro de cada museo. Cambia la versión `CACHE` en `sw.js` después de actualizar recursos.

## Limitaciones pendientes para cumplir la especificación completa
- Falta QR generado localmente; no se simula.
- Faltan imágenes de referencia licenciadas, porque no se ha acreditado permiso para redistribuirlas.
- Narraciones ampliadas a duración estimada de 45-90 segundos; la duración real depende de la voz y su velocidad.
- No se ha realizado una visita física ni comprobado que las obras sigan expuestas en las salas citadas.
- Los tiempos de desplazamiento no se han validado sobre el terreno.
- No se han realizado pruebas de instalación y offline en teléfonos reales.
- SVG como icono único; para máxima compatibilidad PWA deben añadirse PNG 192 y 512.
- No se ha desplegado públicamente: no hay enlace de producción comprobado.

## Fuentes oficiales de referencia
- Prado, plano: https://servicios.museodelprado.es/doclinks/pdf/visita/plano/m/2025/plano_esp.pdf
- Reina Sofía, plano: https://cms.museoreinasofia.es/sites/default/files/Visita/plano.pdf
- Reina Sofía, Guernica: https://www.museoreinasofia.es/en/collections/room-20510/

**Aviso:** salas y exhibición sujetas a cambios. La fotografía está restringida en algunas salas, especialmente la zona 205 del Reina Sofía. Consultar normas el día de visita.

## Retos por edad
Cada obra tiene `challenges.explorador` y `challenges.detective`, con consigna, pista, pregunta abierta y validación. La dificultad se aplica al seleccionar la edad.

## Imágenes de referencia
La pantalla de cada obra permite añadir una imagen propia o autorizada (máximo 4 MB), guardada en IndexedDB del dispositivo para uso offline. No se transmite al servidor. La aplicación no incluye 18 reproducciones de obras debido a las licencias y la imposibilidad de descargar fuentes verificadas en este entorno. Existe una vista previa online para Las Meninas, que no debe confundirse con disponibilidad offline. Para una distribución completa, obtener 18 reproducciones con licencias compatibles e incluirlas como archivos locales en el Service Worker.

## Estado legal de imágenes (07-12-2026)
No se han podido descargar los archivos multimedia desde Wikimedia en este entorno (HTTP 403). Por tanto, el paquete NO contiene reproducciones originales de las 18 obras. El manifiesto `data.json` contiene enlaces a páginas de referencia verificadas para El jardín de las delicias, Las Meninas, Un mundo y Guernica, pero esos enlaces NO son una autorización general de redistribución.

- El jardín de las delicias: https://commons.wikimedia.org/wiki/File:The_Garden_of_Earthly_Delights_by_Bosch_High_Resolution.jpg
- Las Meninas (detalle): https://commons.wikimedia.org/wiki/File:Las_Meninas_detail.jpg
- Un mundo: https://commons.wikimedia.org/wiki/Category:A_world_by_%C3%81ngeles_Santos
- Guernica (fotografía CC0 declarada por fotógrafo, derechos subyacentes no acreditados): https://commons.wikimedia.org/wiki/File:Guernica_-_Pablo_Picasso_-_1937_-_Museo_Nacional_Centro_de_Arte_Reina_Sof%C3%ADa_a_Madrid,_2024.jpg
- El Reina Sofía advierte que para reproducir las imágenes de las obras pueden requerirse permisos de sus titulares: https://guernica.museoreinasofia.es/aviso-legal

El modo offline para imágenes solo funciona para imágenes aportadas localmente por el usuario mediante la función existente. No se debe anunciar un paquete de imágenes completo.

## Entrega utilizable
Este ZIP se puede desplegar como web estática. Las imágenes originales de las obras NO están incluidas, pero se pueden añadir individualmente desde el teléfono y quedan en IndexedDB. No existe enlace público todavía, ni se han realizado pruebas en dispositivos reales. No se afirma que sea una entrega final validada.
