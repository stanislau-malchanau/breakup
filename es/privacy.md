---
title: "Política de privacidad de No Contact: Breakup Reset"
lang: es
---

# Política de privacidad de No Contact: Breakup Reset

*Esta es una traducción. Si difiere de la [versión en inglés](../privacy), prevalece la versión en inglés.*

Fecha de entrada en vigor: 2026-12-29

Esta política explica cómo No Contact: Breakup Reset (en tu pantalla de inicio, «No Contact»; la «App»), creada por Stanislau Malchanau («nosotros»), trata tu información. En resumen: **nada de lo que escribes en la App se envía a tu ex, a nosotros ni a nadie más. La App no tiene función de envío ni cuenta. Tus mensajes, notas y fechas se quedan en tu iPhone y, si usas iCloud, en tu propio iCloud privado, donde no podemos verlos. El micrófono solo se usa mientras mantienes pulsado o activas su botón, y el sonido nunca se graba.**

## 1. Datos que guarda la App

La App guarda en tu dispositivo:

- los mensajes que le das a la gallina en lugar de enviarlos, con la hora, la longitud y tus respuestas a sus preguntas (qué esperabas de una respuesta y, por la mañana, si todavía quieres enviarlo);
- los momentos que marcaste: que querías escribir, llamar o mirar un perfil, y cuándo se te pasó;
- los contactos que anotas (te escribieron, una respuesta práctica, miraste, enviaste algo), con la hora y una nota si la añades;
- el día desde el que cuentas y tus historias anteriores, si terminaste una y empezaste otra;
- tu plan para las horas difíciles, las palabras que te escribes y las fechas difíciles que añades;
- el nombre y el teléfono de una persona tuya a la que llamar, solo si la añades;
- cuándo gritaste al micrófono, durante cuántos segundos y a qué volumen aproximado (sección 4);
- tus ajustes, lo que la App ya te mostró y un mensaje sin terminar en el campo.

La App nunca pide tu nombre ni el nombre de la persona a la que no quieres escribir.

Si activas «Picotear para siempre» en la App, el texto de cada mensaje nuevo se borra dos minutos después de dárselo a la gallina; solo quedan la hora y la longitud.

Estas notas pueden ser sensibles. No tenemos servidores que las reciban, no tenemos acceso a ellas, y la App nunca las envía a un servicio de IA en línea.

## 2. iCloud

Si tienes la sesión iniciada en iCloud, la App guarda una copia de tus notas en la base de datos privada de tu propia cuenta de iCloud mediante CloudKit de Apple, para que vuelvan en un iPhone nuevo y aparezcan en el segundo. Lo que escribes (mensajes, notas, palabras para ti, planes, fechas difíciles, el nombre y el número) va a campos que CloudKit cifra. Esta copia no depende de una suscripción. No podemos verla ni leerla. Cuando una nota cambia, el servicio push de Apple puede despertar la App para que recoja el cambio; ese aviso no lleva ninguno de tus datos. Puedes desactivarlo para la App en Ajustes de iOS > [tu nombre] > iCloud. La copia de seguridad en iCloud de tu iPhone también puede incluir los datos de la App, según las condiciones de Apple.

## 3. Palabras sobre la muerte o hacerse daño

Cuando le das un mensaje a la gallina, la App lo compara en tu iPhone con una lista corta de frases sobre la muerte y hacerse daño. Si alguna coincide, una línea tranquila te ofrece una persona a la que llamar. La coincidencia no se guarda como tal, no se comunica a nadie, no bloquea nada y no forma parte de nuestras estadísticas de uso.

## 4. Micrófono y voz

Puedes hablar o gritar en lugar de escribir. Es opcional, e iOS te pide permiso antes.

- El micrófono solo escucha mientras mantienes pulsado su botón, o después de activarlo con un toque hasta que vuelves a tocar, y nunca más de un minuto y medio seguido.
- Del sonido se mide el volumen, se convierte en texto en el propio iPhone y desaparece al instante. Nunca se graba, se guarda ni se envía, ni a nosotros ni a Apple.
- Las palabras aparecen en el campo del mensaje, como si las hubieras escrito.
- Si tu iPhone aún no tiene el modelo de idioma para el reconocimiento de voz en el dispositivo, iOS lo descarga una vez de Apple, por wifi. Nada de lo que dices forma parte de esa descarga.
- Después de un grito, la App guarda la hora, el número de segundos y los decibelios aproximados. Ningún sonido.

## 5. Notificaciones, widgets y actividades en directo

Los recordatorios se programan en tu iPhone, y solo si permites las notificaciones. Su texto nunca contiene tus mensajes; un recordatorio antes de tu hora difícil puede repetir el plan que escribiste tú. Los widgets muestran el número de días y la gallina con datos de tu dispositivo; el widget de la pantalla de bloqueo muestra un número sin decir qué cuenta.

Mientras la gallina sostiene tu mensaje, una actividad en directo puede mostrar una barra de dos minutos, sin una palabra sobre el mensaje. Para quitarla a tiempo cuando la App está cerrada, la App envía a nuestro pequeño servidor de retransmisión el token push de Apple de esa actividad en directo y la hora en que termina. No se envía ningún texto, número de días, nombre, correo, cuenta ni identificador del dispositivo. El servidor pasa la actualización al servicio push de Apple y borra enseguida el token y la hora. Funciona en Cloudflare Workers; como cualquier servicio de internet, Cloudflare ve la dirección IP de una solicitud al entregarla y puede guardar por poco tiempo registros técnicos por seguridad y fiabilidad, según su propia política de privacidad (https://www.cloudflare.com/privacypolicy/); nosotros no guardamos esa dirección. Si desactivas las actividades en directo para la App en los ajustes de iOS, no se envía nada.

## 6. Compras

Las suscripciones las vende y gestiona Apple a través del App Store. No recibimos tus datos de pago. Apple le dice a la App si tu suscripción está activa, qué plan elegiste y su precio, si la renovación está activada y si hay una oferta disponible para tu cuenta de Apple. Apple también avisa a nuestro servidor cuando una suscripción se renueva, se cancela, termina o se reembolsa; lo usamos solo como estadística. La sección 7 dice qué parte de eso llega a nuestras estadísticas de uso.

## 7. Estadísticas de uso e informes de fallos

Para saber qué ayuda y dónde estorba, la App envía señales de uso anónimas a TelemetryDeck, un servicio de análisis de TelemetryDeck GmbH (Augsburgo, Alemania) con servidores en la UE. Aparte del motor de código abierto Godot, que dibuja el mundo de la gallina y no envía nada, su código es el único de la App que no viene de Apple ni de nosotros.

Una señal nombra una acción en la App y nada sobre su contenido: por ejemplo, que se terminó un paso del primer inicio, que se dio un mensaje a la gallina, que se alcanzó un hito, que se activó el bloqueo, que se mostró la pantalla de suscripción o una oferta, que se eligió un plan, o que una suscripción empezó, se renovó, se restauró, terminó o se reembolsó, que la App pidió una valoración o, como código de error corto, que algo no funcionó, como que el App Store no respondiera. Lleva una hora redondeada y detalles técnicos generales: las versiones de la App y de iOS, el modelo del dispositivo, el idioma, la región y la zona horaria, y ajustes de pantalla y accesibilidad como el modo oscuro o el tamaño del texto. Cuando una suscripción empieza o se renueva, su señal lleva también el plan, su precio convertido a dólares estadounidenses, la moneda y el país de tu App Store, para ver qué planes se eligen.

Una señal nunca contiene el texto ni la longitud de un mensaje, una fecha, tu número de días, el tipo de contacto que anotaste, tus respuestas a la gallina, tu plan, tus palabras para ti, el hecho de que se te ofreció ayuda, tu nombre, tu correo, tu cuenta de Apple ni tu ubicación. Tu instalación se identifica solo con un identificador aleatorio que la App mezcla con sal y resume antes de enviarlo, así que las señales no pueden llevar hasta ti ni seguirse entre apps. TelemetryDeck no guarda direcciones IP ni usa cookies. Vemos estas señales solo como estadísticas para mejorar la App; no las vendemos, no las compartimos con anunciantes ni las usamos para rastrearte. La App no contiene código de publicidad ni de rastreo y no te sigue en otras apps o sitios web.

Aparte, si eliges compartir análisis con los desarrolladores en Ajustes de iOS > Privacidad y seguridad > Análisis y mejoras, Apple puede darnos estadísticas de uso e informes de fallos agregados y anónimos. No te identifican.

## 8. Game Center

La App cuenta logros por días sin contacto y por días con la App. Se quedan en la App hasta que actives «Mostrar en Game Center». A partir de ahí, si tienes la sesión iniciada en Game Center, los logros conseguidos se comunican a Game Center de Apple con tu cuenta de Game Center y se tratan según la política de privacidad de Apple (https://www.apple.com/legal/privacy/). Un logro solo dice que se alcanzó un hito. Los amigos con quienes compartes Game Center pueden ver que usas la App y lo que alcanzaste; lo controlas en Ajustes de iOS > Game Center. Si desactivas la opción o eliges «Borrar todo», la App pide a Game Center que los elimine. No recibimos tu identidad de Game Center.

## 9. Face ID, contactos y archivos que envías

- **Face ID o Touch ID.** Si bloqueas tus notas, es iOS quien comprueba tu identidad y solo le dice a la App sí o no. La App nunca recibe datos de tu cara ni de tu huella.
- **Contactos.** La App no tiene acceso a tu agenda. Cuando eliges a quién llamar, iOS muestra su propia lista y le da a la App solo el contacto que tocas. Solo se llama cuando lo tocas.
- **Exportación.** El archivo de texto con tus mensajes se crea en tu dispositivo y va solo adonde tú lo envías desde el menú de compartir. Contiene lo que escribiste, así que compártelo solo con personas de confianza.
- **Escribirnos.** «Escríbenos» abre tu app de correo con un mensaje que indica el modelo del dispositivo y las versiones de iOS y de la App. Lo ves todo antes de enviarlo. Usamos tu correo solo para responderte.

## 10. No es terapia ni ayuda en una emergencia

La App es una herramienta para no enviar un mensaje. No es un producto sanitario, ni una terapia, ni un servicio de crisis. Si estás en peligro o piensas en acabar con tu vida, llama al número de emergencias o busca una línea de ayuda en https://findahelpline.com. Ese sitio lo gestionan otras personas y tiene su propia política de privacidad; la App lo abre en tu navegador solo cuando lo tocas.

## 11. Lo que la App no hace

La App no lee tus mensajes, llamadas, fotos, ubicación, contactos ni datos de salud, no sabe quién es tu ex ni puede contactar con esa persona, y no tiene cuenta, inicio de sesión, publicidad, chat ni muro público.

## 12. Menores

La App está hecha para personas de 13 años o más. No se dirige a menores de 13 años y no recopila a sabiendas información personal de nadie, tampoco de menores de 13 años (o de la edad equivalente en tu país). Todo lo que una persona escribe se queda en su dispositivo y en su propio iCloud.

## 13. Conservación y eliminación de datos

Los datos permanecen mientras tú los conserves. Puedes borrar el texto de un mensaje o eliminar un contacto cuando quieras, dejar que los textos se borren solos («Picotear para siempre») y eliminarlo todo con «Borrar todo» en los ajustes, que quita las notas de este iPhone y de tu iCloud. Al borrar la App, sus datos desaparecen del iPhone; la copia en iCloud se puede eliminar en Ajustes de iOS > [tu nombre] > iCloud > Almacenamiento. Como no tenemos ninguna copia, no nos queda nada más que borrar. Las señales de uso son anónimas y no se pueden relacionar contigo, y nuestro servidor no guarda ningún token de una actividad en directo cuando termina, así que ahí tampoco hay datos personales que buscar o borrar.

Para que una nota eliminada no vuelva desde tu otro iPhone, en su lugar queda una marca vacía en la App y en tu iCloud: un número aleatorio y el momento en que se eliminó, nada de su contenido.

Ni borrar tus notas ni borrar la App cancela una suscripción. La cancelas en Ajustes de iOS > [tu nombre] > Suscripciones.

## 14. Tus derechos

Según dónde vivas (por ejemplo, con el RGPD en la UE, el UK GDPR, la CCPA/CPRA en California, la APPI en Japón, la PIPA en Corea o la LGPD en Brasil), puedes tener derecho a acceder a tus datos personales, corregirlos, eliminarlos o trasladarlos, y a oponerte a su tratamiento o limitarlo. Como no tenemos tus datos, ejerces estos derechos directamente en tu dispositivo y en iCloud, como se describe arriba; la exportación te da tus mensajes en un archivo de texto. También puedes escribirnos con cualquier solicitud o pregunta y presentar una reclamación ante tu autoridad de protección de datos.

No vendemos ni compartimos información personal en el sentido de la CCPA/CPRA.

## 15. Cambios

Si esta política cambia, actualizaremos la fecha de arriba y, si los cambios son importantes, te lo diremos en la App.

## 16. Contacto

Stanislau Malchanau, Belarús
Correo: 7tam.official@gmail.com
