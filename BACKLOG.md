# BACKLOG - P2Chat<br>
Este documento destaca los casos de uso e historias de usuario derivadas<br>
del proyecto P2Chat GUII (Graphic User Interface Implemented)<br>
## Resumen<br>
|ID|Historia|Prioridad|Puntos<br>
|--|--|--|--|--|<br>
|HU-01|Enviar Mensaje|Must|2<br>
|HU-02|Recibir Mensaje|Must|3<br>
|HU-03|Enviar/Recibir Archivo|Should|13<br>
|HU-04|Crear Red Privada|Should|?<br>
|HU-05|Compartir clave por QR|Could|3<br>
|HU-06|Crear Grupos|Should|5<br>
|HU-07|Cámara built-in|No|?<br>
|HU-08|Notas de Voz|Could|?<br>
|HU-09|Perfiles|Could|5<br>
|HU-10|Control del servidor|Should|8<br>
|HU-11|Asignación de espacio*|Should|13<br>
## Historias de Usuario<br>
### HU-01/Enviar Mensaje<br>
 **Como** usuario **quiero** enviar un mensaje **para** comunicarme<br>
 Prioridad: *Must*. Puntos: **2** <br>
 ### HU-02/Recibir Mensaje<br>
**Como** usuario **quiero** recibir un mensaje **para** completar la comunicación<br>
Prioridad: *Must*. Puntos: **3** <br>
### HU-03/Enviar o Recibir Archivo(s)<br>
**Como** usuario **quiero** enviar archivos **para** que los archivos lleguen a su destino<br>
Prioridad: *Should*. Puntos: **13**<br>
### HU-04/Crear red privada<br>
**Como** Usuario administrador en una empresa, **quiero** crear una red privada **para** usar el chat como herramienta de comunicación privada intraempresarial <br>
Prioridad: *Should*. Puntos: ?<br>
> Es uno de los factores diferenciales de la aplicación, pero depende más de la parte de red.<br>
### HU-05/Compartir ID de usuario por QR<br>
**Como** usuario **quiero** compartir mi ID con un QR **para** facilitar la creación de contactos (in-app) sin tener que copiar claves de 64 caracteres<br>
Prioridad: *Could*. Puntos: **3**<br>
<br>
> No parece tan dificil. No es primordial para la comunicación, pero es un añadido atractivo<br>
### HU-06/Crear Grupos<br>
**Como** usuario **quiero** crear un grupo **para** enviar mensajes grupales y agrupar contactos<br>
Prioridad: *Should*. Puntos: **5**<br>
### HU-07/Cámara de fotos built-in<br>
**Como** usuario **quiero** usar la cámara diréctamente desde la app **para** enviar una foto rápidamente<br>
Prioridad: *Not for now*. Puntos: ?<br>
> No tengo ni idea de cómo implementar esto en Android, <br>
> el tema de iniciar la cámara, recoger la foto, etc. parace<br>
> muy complicado, pero no tengo ni idea de cuan difícil<br>
> podría ser, así que queda descartado de momento<br>
### HU-08/Notas de Voz<br>
**Como** usuario **quiero** enviar notas de voz **para** agilizar la comunicación<br>
Prioridad: *Could*. Puntos: ?<br>
> La única razón por la que tiene _Could_ y no _Not for now_ porque<br>
> me parece menos prescindible que la cámara, pero igual o más<br>
> complicado de programar e implementar<br>
### HU-09/Perfiles<br>
**Como** Usuario **quiero** personalizar mi perfil **para** darle una identidad a mi cuenta y hacerme más fácil de reconocer<br>
Prioridad: *Could*. Puntos: **5**<br>
### HU-10/Control del servidor<br>
**Como** Administrador de un nodo fuerte **quiero** encender o apagar el servidor **para** aportar a la red o liberar recursos de mi máquina<br>
Prioridad: *Should*. Puntos: **8**<br>
### HU-11/Asignación de Espacio de Relay*<br>
**Como** Administrador de un nodo fuerte **quiero** configurar cuanto espacio voy a reservar para relay de mensajes **para** no consumir demasiados recursos por Relay<br>
\*Esto podría ser o no una función en función de si los servidores de relay forman parte de los propios nodos fuertes<br><br>
Prioridad: *Should*. Puntos: **8**<br>
## Historias divididas<br>
> HU-03/Envío de archivos<br>
> \|- HU-03.1 imágenes<br>
>  --\|- HU-03.1.1 Configuración del envío de archivos regulares<br>
>  --\|- HU-03.1.2 Muestra/Compatibilidad con imágenes<br>
> \|- HU-03.2 Documentos/Envío e interpretación de documentos<br>
## I.N.V.E.S.T.<br>
|Criterio|¿Se cumle?|Historias a revisar<br>
|--|--|-<br>
|Independent|Sí|N/A<br>
|Negotiable|?<br>
|Valuable|Sí|N/A<br>
|Estimable|?<br>
|Small|No|HU-03<br>
|Testable|Sí?<br>
