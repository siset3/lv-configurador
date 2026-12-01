# Libertad Vertical

## Configurador de packs

[index.html](index.html) es una página autónoma con HTML, CSS y JavaScript. Se puede abrir directamente en el navegador. El configurador permite elegir un pack (Multiaventura, Grupos o VIP Exclusivo), combinar actividades y añadir servicios. El contador empieza en 4 y admite de 1 a 50 participantes. Por defecto están seleccionados el Pack Multiaventura y Barranquismo.

- Las actividades son Barranquismo, Vía Ferrata, Cuevas, Senderismo y Cursos. Los extras son alojamiento, transporte, pícnic con bebida y vídeo POV.
- `updateConfigurator()` actualiza el resumen y genera el enlace de WhatsApp con el pack, los participantes, las actividades y los extras. El mensaje queda preparado para solicitar presupuesto y disponibilidad.
- Los packs se agrupan con `name="lv_pack"`. El resumen identifica las actividades por el prefijo `act_` y los extras por `ext_`. Al añadir o modificar una opción, comprueba que el atributo `for` de la etiqueta coincida con el `id` de su control.

## Idiomas

El configurador incluye español (`es`), inglés (`en`), francés (`fr`), alemán (`de`) e italiano (`it`). Al cargar, toma el primer idioma válido entre el parámetro `?lang=`, la preferencia guardada en `localStorage` con la clave `lv-language` y el idioma del navegador. Si ninguno coincide, usa español.

- En `translations`, la clave es el texto en español. Los cuatro valores van en orden inglés, francés, alemán e italiano.
- Si cambias un texto visible o el `value` de una opción, revisa su clave de traducción. Las etiquetas y los valores pueden tener claves distintas, como ocurre con alojamiento y transporte.
- `applyLanguage()` actualiza los textos visibles, el idioma del documento, el título y las etiquetas accesibles del contador. Después vuelve a generar el resumen y el mensaje de WhatsApp en el idioma seleccionado.

## Informes SEO

[LibertadVertical_SEO.gs](LibertadVertical_SEO.gs) es un script de Google Apps Script vinculado a una hoja de cálculo. Consulta Search Console para la propiedad definida en `SEO.site` y requiere acceso autorizado a esa propiedad. Al abrir la hoja, el menú **SEO Libertad Vertical** permite actualizar el informe manualmente o programar una actualización los lunes en la franja de las 9:00, hora de Madrid.

- `actualizarSEO()` compara dos periodos consecutivos de 28 días y excluye los dos días anteriores a la fecha de ejecución y el propio día de ejecución. Genera tablas por consulta, página, país y dispositivo, así como un histórico diario, un panel comparativo, oportunidades, alertas y un informe.
- Cada ejecución sustituye el contenido de las pestañas que genera y reconstruye el gráfico del panel. Si `SEO.email` tiene un destinatario configurado, también envía el informe por correo.

## Comprobaciones al cambiar el código

- Abre `index.html` y prueba el selector en los cinco idiomas. Cambia el pack, activa y desactiva actividades y extras, y comprueba el resumen y el texto del enlace de WhatsApp sin enviar el mensaje.
- Si modificas el contador, comprueba los límites de 1 y 50 y el singular y plural en el resumen.
- Para validar cambios de SEO con datos reales, usa una hoja de prueba vinculada a Apps Script con acceso a una propiedad de Search Console. Comprueba las pestañas generadas antes de usar la actualización en la hoja habitual.
