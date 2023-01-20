# Gestión de usuarios
## Registro
Introduciendo un correo electrónico, un nombre de usuario y una contraseña se generará un nuevo usuario en la base de datos

Condiciones:
* Un email existente
* Un nombre de usuario no registrado anteriormente
* Un nombre de usuario no ofensivo o contra las reglas

Estimacion: 3 días

## Inicio de sesión
Se podrá acceder a la función de iniciar sesión una vez se haya registrado el usuario en la aplicación. Cada vez que cierre la aplicación será necesario que el usuario inicie sesión.

Condiciones:
* Que el usuario se haya registrado previamente
* El usuario deberá introducir el usuario y contraseña correctamente

Estimacion: 2 días

## Cerrar sesión
Se podrá acceder a la función de cerrar sesión una vez este registrado el usuario y logeado con su correspondiente cuenta. Por defecto cada vez que cierre la aplicación se cierra sesión.

Condiciones:
* El usuario tenga creada una cuenta y estar iniciado
* El usuario cada vez que cierre la aplicación se cierre sesión.

Estimacion: 1 días

## Activar micrófono 🎤
Durante las llamadas se tendrá la opción de activar o desactivar el micrófono, esta funcionalidad se implementa con la interfaz de la llamada y podremos crear teclas rápidas que nos faciliten el trabajo.

Condiciones:
* El usuario tenga creada una cuenta e iniciar sesión correctamente.
* El usuario tenga amigos agregados.
* El usuario disponga de los elementos necesarios para poner realizar una llamada o videollamada: dispositivo con entrada de voz y salida de audio o en 
  el caso de videollamada contar también con una cámara.

## Conectarse a canal
Los canales de las llamadas en nuestra aplicación se mostraran cuando estén activos, de tal forma que al usuario se le permite ver que otros usuarios estén en la llamada antes de entrar a ella, entre otros datos como el tiempo de la llamada.

## Gestión de dispositivos 🎧
Se podran conectar todo tipo de dispositivos para que sean usados por LestSpeak. Incluso se podra ajustar que dispositivos se desea usar como entrada/salida de audio en caso de que tengamos conectados varios. En caso de que dispongamos de un dispositivo de grabación se podra también añadir para que esta sea usada en las videollamadas.

# Funciones de la aplicación
LestSpeak proporciona las funcionalidades básicas para una aplicación de comunicación pero se centra en los detalles que permiten diferenciar las funcionalidades de LestSpeak de otras aplicaciones de comunicación. A continuación se explican: 

## Voz y vídeo
Esta función nos permite realizar una llamada al usuario que queramos o incluso realizar videollamada. También se podrá realizar llamadas y videollamadas en los grupos de amigos que tenga el usuario.
Además esta función es compatible con la funcionalidad de compartir pantalla. 

Condiciones:
* El usuario tenga creada una cuenta e iniciar sesión correctamente.
* El usuario tenga amigos agregados.
* El usuario disponga de los elementos necesarios para poner realizar una llamada o videollamada: dispositivo con entrada de voz y salida de audio o en 
  el caso de videollamada contar también con una cámara.

Estimación: 5 días

## Amigos
Los usuarios podran añadir a una lista a sus amigos, para ello deberan enviar una solicitud que debera ser aceptada por ellos. 
Condiciones:
* El usuario envia solicitud de amistad correctamente
* El usuario recibe la solicitud correctamente

Estimacion: 3 días

## Grupos
A los usuarios se les permite crear grupos e invitar a sus amigos a el, donde podran chatear o realizar una llamada de grupo.
Condiciones:
* El usuario debe señalar los amigos a los que meter al grupo
* El usuario debe tener el nombre de los grupos pensados

Estimacion: 3 días

## Texto e imágenes
Dentro de un chat individual o de grupo, además de enviar texto, se podran compartir imagenes, videos o otros tipos de archivos.
## Notificación 🔔
A cada usuario le podran llegar notficaciones de la app, que seran mesajes sencillos o avisos sobre mensajes recibidos o llamadas entrantes que podamos recibir.

## Llamadas grupales
Como ya hemos mencionado se podrán crear llamadas grupales, partiendo de una llamada individual se podrán añadir nuevos participantes a la llamada.
Condiciones:
* Conocer el nombre de usuario de la otra persona

Estimacion: 4 días

# Soporte
## Tema
El usuario podrá cambiar el tema de colores de la aplicación a la forma que desee, contando con las opciones siguientes:
* Modo default.
* Modo oscuro.
* Modo para daltónicos.

Tendremos una __[web][tema]__ que permita ver y cambiar tus temas con tu cuenta.
Condiciones:
* El usuario tenga creada una cuenta e iniciar sesión correctamente.

Estimación: 2 días.

## Cambiar idioma
Se tendra soperte para Español e Ingles. Podremos acceder a esta opcion desde los ajustes de nuestro usuario ⚙️

## Lista de amigos
Podras tener a tus amigos o cercanos y ver cuando estas conectados a __LeastSpeak__

## Ayuda al usuario
El usuario tendra soporte de ayudas en caso de dudas o problemas con el funcionamiento de __LestSpeak__.
Se dara soporte a preguntas frecuentes sobre el funcionamiento de la aplicación en esta [web][preguntas].
Tambien se podran poner en contacto con nuestros personal cualificado tanto por llamada o por correo electronico.
          999 88 77 66 📞 | lestspeaksoporte@gmail.com 📧 

## Privacidad
[Web de politicas de privacidad][privacidad]

# Pagos 💳
Se podran realizar los pagos en la aplicación mediante tres formas:
## Tarjeta de crédito
Se podran realizar pagos a traves de tarjeta de credito de forma segura con tu banco.
## PayPal
Otro medio de pago sera mediante [__Paypal__][paypal].
## Paysafecard
Permite realizar pagos con una tarjeta de prepago [__playsafecard__][tarjeta].

[privacidad]: http://LestSpeak.net/PoliticasPrivacidad/
[tema]: http://LestSpeak.net/Temas/
[preguntas]: http://LestSpeak.net/PreguntasFrecuentes/
[tarjeta]: https://www.paysafecard.com/es/
[paypal]: https://www.paypal.com/es/home
