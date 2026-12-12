---
title: "Foliato – Política de privacidad"
description: "Política de privacidad de la aplicación móvil Foliato (Firmar Documentos PDF), de Estanislao R. Pérez Nartallo"
draft: false
---

*[Read in English](/projects/foliato/privacy-policy/)*

*Última actualización: 12 de diciembre de 2026*

Esta política de privacidad explica cómo trata Foliato ("la App") la información cuando la usas en iOS o Android.

## A quién se aplica esta política

- **App**: Foliato.
- **Nombre en Google Play y en la App Store**: Firmar Documentos PDF (español), PDF Signature: Offline Tools (inglés), y el nombre traducido equivalente en cada uno de los demás idiomas de la App.
- **Nombre de paquete / bundle ID**: `codes.tanis.foliato`.
- **Desarrollador**: Estanislao R. Pérez Nartallo, desarrollador individual que publica como tanis.codes.
- **Contacto**: a través de [GitHub](https://github.com/tanisperez).

El desarrollador es la persona responsable de la App y de esta política.

## Tus ficheros nunca salen de tu dispositivo

Foliato es un visor y un conjunto de herramientas para PDF que funciona íntegramente en tu dispositivo. Abrir, ver, unir, dividir, reordenar, rotar, firmar, marcar con agua, numerar, proteger un PDF con contraseña, quitar una contraseña o convertir imágenes en un PDF: cada una de estas operaciones la realiza la App de forma local. Foliato no tiene ningún componente de servidor: nunca sube un PDF, una imagen ni ninguna parte de su contenido a ningún sitio, y no tiene forma de hacerlo.

Hay dos funciones que se conectan a Internet, descritas por completo en "Las dos funciones que se conectan a Internet" más abajo. Ninguna envía tu documento. La App también habla con Google Play o la App Store sobre Foliato Pro, como se explica en "Foliato Pro (compra integrada)".

## Copias temporales que crea el sistema operativo

Cuando eliges un PDF o una imagen a través del selector de ficheros o de fotos del sistema, es el sistema operativo, no Foliato, quien copia ese fichero a la caché privada de la App para que pueda leerlo. Esa copia es local a tu dispositivo, no es accesible para nadie más, y el propio sistema operativo la elimina periódicamente.

En iOS en concreto, abrir un PDF desde otra app mediante "Abrir con" puede dejar una copia en la carpeta `Documents/Inbox` de la App, que es como iOS entrega los ficheros entrantes a una aplicación. Esa copia también es local a tu dispositivo y se rige por las propias reglas de almacenamiento de iOS.

## Contraseñas de PDF

Foliato puede abrir PDF protegidos con contraseña, proteger un PDF con contraseña y quitarla. Todo ocurre en tu dispositivo: el cifrado y el descifrado los hace la propia App y el PDF no se envía a ningún sitio. **La contraseña de un PDF nunca se guarda ni se transmite.** La escribes, Foliato la usa mientras ese documento se abre o se procesa y después se olvida, así que te la volverá a pedir la próxima vez. Foliato no puede recuperar una contraseña que hayas perdido y no tiene copia de ella.

## Qué escribe Foliato en tus PDF

Un PDF que guarda Foliato lleva "Foliato App" como creador y la versión de Foliato como productor, en los metadatos del propio PDF, como hacen la mayoría de herramientas de PDF. Foliato no añade nada más sobre ti ni sobre tu dispositivo. Un sello de firma visible muestra solo lo que tú decidas poner en él.

## Enlaces dentro de un PDF

Si un PDF contiene un enlace y lo tocas, Foliato lo abre en tu navegador. No se abre nada si no lo tocas.

## Acceso a la fototeca

Foliato solo solicita acceso a tu fototeca para la herramienta Imagen a PDF, y únicamente para leer las fotos concretas que selecciones para esa conversión. La App no explora tu fototeca más allá de lo que eliges, y no accede a la cámara, al micrófono, a los contactos ni a la ubicación.

## Las dos funciones que se conectan a Internet

Todo lo demás en Foliato funciona sin ninguna conexión. Dos funciones, y solo esas dos, hacen una petición a un servidor de terceros cuando las usas.

**1. Firmar con certificado.** Cuando firmas un PDF con tu propio certificado digital, Foliato hace dos peticiones:

- **Una petición de sello de tiempo** a una autoridad de sellado pública (DigiCert, después Sectigo y, como último recurso, FreeTSA, en ese orden y deteniéndose en la primera que responda). Recibe un hash SHA-256 del valor de la firma: una huella de longitud fija que no se puede convertir de nuevo en tu documento ni en tu firma.
- **Una comprobación de revocación** al servidor OCSP que figura dentro de tu certificado, que normalmente es la autoridad que lo emitió. Recibe el número de serie del certificado, hashes del nombre y de la clave pública del emisor, y un valor aleatorio.

**2. Comprobar el certificado de una firma.** Cuando abres una firma que lleva un PDF y consultas su certificado, Foliato pregunta a la autoridad emisora del firmante, con el mismo tipo de petición, si ese certificado ha sido revocado. Esta comprobación está **activada por defecto** y puedes desactivarla en cualquier momento en Ajustes, en "Comprobar revocación en línea". No se ejecuta para los certificados que tienes guardados en Foliato.

**Lo que nunca se envía:** tu PDF ni ninguna parte de su contenido, el certificado en sí, tu clave privada, ninguna contraseña (ni la de tu certificado ni la de un PDF), tu nombre, ni ningún identificador de cuenta o de dispositivo (Foliato no tiene ninguno).

**Lo que pueden ver los servidores que reciben la petición:** como en cualquier petición por Internet, tu dirección IP y la hora de la petición. Además, el número de serie identifica un certificado que su emisor sabe a quién emitió, así que conviene tratarlo como información sobre ese certificado. Esos servidores son de terceros, no de Foliato, y tratan esa información según sus propias políticas, incluido el tiempo que la conservan. Foliato no recibe nada de eso.

**HTTP sin cifrar.** Muchos de estos servicios públicos solo ofrecen HTTP sin cifrar, así que quien controle la red a la que estás conectado podría ver la petición. No contiene ningún documento ni nada secreto, y Foliato comprueba la firma criptográfica de las respuestas antes de fiarse de ellas.

**Sin conexión, sin problema.** Si no tienes conexión o un servidor no responde, la firma funciona igualmente (sin el sello de tiempo) y la pantalla del certificado indica simplemente que no se pudo hacer la comprobación.

## Qué se guarda en tu dispositivo

Foliato guarda lo siguiente de forma local, usando el almacenamiento estándar de aplicaciones del sistema operativo:

- **Tus preferencias**: idioma, tema claro/oscuro, si se comprueba la revocación en línea y si el sello visible de la firma muestra tu número de documento.
- **Un contador de exportaciones completadas**, que se usa únicamente para decidir cuándo es razonable mostrar el diálogo nativo del sistema para "valorar esta app" (a través de las APIs de valoración propias de Apple y Google). Foliato no sabe si realmente has dejado una valoración; eso lo gestiona por completo la App Store o Google Play.
- **Tus firmas guardadas y tus sellos personalizados**, solo los que decidas guardar.
- **Si tienes Foliato Pro desbloqueado**, para que siga funcionando sin conexión.
- **Certificados guardados, solo si decides guardarlos.** El fichero de certificado (`.p12` o `.pfx`) que guardas se almacena cifrado en el dispositivo (AES-256-GCM). La clave de cifrado se guarda en el Llavero de iOS o en el Keystore de Android, ligada a este dispositivo y sin pasar a otro dispositivo mediante una copia de seguridad. **La contraseña de tu certificado no se guarda nunca**: Foliato te la pide cada vez que firmas. Puedes borrar un certificado guardado en cualquier momento en Ajustes (deslízalo hacia la izquierda), y si desinstalas la app, Foliato elimina cualquier clave que haya quedado la próxima vez que se instale.

Nada de esto sale nunca de tu dispositivo.

## Foliato Pro (compra integrada)

Foliato Pro es una compra única y opcional que desbloquea funciones extra, como firmar en lote, guardar varias firmas y decorar un PDF con sellos y marcas. Se vende a través de Google Play en Android y de la App Store en iOS, y la compra la gestionan por completo Google o Apple según sus propias políticas de privacidad. El desarrollador nunca ve tu nombre, tus datos de pago ni tu cuenta de la tienda.

Para mostrar el precio y comprobar si tienes Pro, la App pide a la tienda el producto y tus compras anteriores de ese producto. La App solo guarda la respuesta, si tienes Pro o no, en tu dispositivo.

## Ninguna recogida de datos

Foliato no tiene cuentas, ni servidor, ni analítica, y no recoge información personal. Aparte de la consulta a la tienda sobre Foliato Pro, las únicas peticiones que hace la app son las descritas arriba, que van directamente desde tu dispositivo al servidor de sellado de tiempo o de la autoridad de certificación; Foliato nunca las recibe. En concreto:

- **Sin cuenta ni registro**: no se requiere ni se solicita nombre, correo electrónico ni ningún otro identificador personal.
- **Sin analítica ni seguimiento**: no se usa ningún SDK de analítica, red publicitaria ni servicio de seguimiento de terceros.
- **Sin datos de ubicación**: la App no accede a la ubicación de tu dispositivo.
- **Sin cámara ni micrófono**: la App no accede a la cámara ni al micrófono.
- **Sin anuncios**: la App no muestra publicidad.
- **Sin suscripciones**: Foliato Pro es un pago único, y el desarrollador no recoge ningún dato de la compra.

## Privacidad de menores

Foliato no recoge conscientemente ninguna información de nadie, incluidos los menores de 13 años.

## Cambios en esta política

Si esta política cambia en el futuro, la versión actualizada se publicará en esta misma URL con una nueva fecha de "Última actualización".

## Contacto

Si tienes alguna pregunta sobre esta política de privacidad, contacta con Estanislao R. Pérez Nartallo abriendo un issue en [GitHub](https://github.com/tanisperez).
