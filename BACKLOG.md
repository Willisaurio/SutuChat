# BACKLOG - P2Chat
Este documento destaca los casos de uso e historias de usuario derivadas
del proyecto P2Chat GUII (Graphic User Interface Implemented)
## Resumen
|ID|Historia|Prioridad|Puntos
|--|--|--|--|-
|HU-01|Enviar Mensaje|Must|2
|HU-02|Recibir Mensaje|Must|3
|HU-03|Enviar/Recibir Archivo|Should|13
|HU-04|Crear Red Privada|Should|?
|HU-05|Compartir clave por QR|Could|3
|HU-06|Crear Grupos|Should|5
|HU-07|Cámara built-in|No|?
|HU-08|Notas de Voz|Could|?
|HU-09|Perfiles|Could|5
|HU-10|Control del servidor|Should|8
|HU-11|Asignación de espacio*|Should|13
## Historias de Usuario
### HU-01/Enviar Mensaje
 **Como** usuario **quiero** enviar un mensaje **para** comunicarme
Prioridad: *Must*. Puntos: **2** 
### HU-02/Recibir Mensaje
**Como** usuario **quiero** recibir un mensaje **para** completar la comunicación
Prioridad: *Must*. Puntos: **3** 
### HU-03/Enviar o Recibir Archivo(s)
**Como** usuario **quiero** enviar archivos **para** que los archivos lleguen a su destino
Prioridad: *Should*. Puntos: **13**
### HU-04/Crear red privada
**Como** Usuario administrador en una empresa, **quiero** crear una red privada **para** usar el chat como herramienta de comunicación privada intraempresarial 
Prioridad: *Should*. Puntos: ?
> Es uno de los factores diferenciales de la aplicación, pero depende más de la parte de red.
### HU-05/Compartir ID de usuario por QR
**Como** usuario **quiero** compartir mi ID con un QR **para** facilitar la creación de contactos (in-app) sin tener que copiar claves de 64 caracteres
Prioridad: *Could*. Puntos: **3**

> No parece tan dificil. No es primordial para la comunicación, pero es un añadido atractivo
### HU-06/Crear Grupos
**Como** usuario **quiero** crear un grupo **para** enviar mensajes grupales y agrupar contactos
Prioridad: *Should*. Puntos: **5**
### HU-07/Cámara de fotos built-in
**Como** usuario **quiero** usar la cámara diréctamente desde la app **para** enviar una foto rápidamente
Prioridad: *Not for now*. Puntos: ?
> No tengo ni idea de cómo implementar esto en Android, 
> el tema de iniciar la cámara, recoger la foto, etc. parace
> muy complicado, pero no tengo ni idea de cuan difícil
> podría ser, así que queda descartado de momento
### HU-08/Notas de Voz
**Como** usuario **quiero** enviar notas de voz **para** agilizar la comunicación
Prioridad: *Could*. Puntos: ?
> La única razón por la que tiene _Could_ y no _Not for now_ porque
> me parece menos prescindible que la cámara, pero igual o más
> complicado de programar e implementar
### HU-09/Perfiles
**Como** Usuario **quiero** personalizar mi perfil **para** darle una identidad a mi cuenta y hacerme más fácil de reconocer
Prioridad: *Could*. Puntos: **5**
### HU-10/Control del servidor
**Como** Administrador de un nodo fuerte **quiero** encender o apagar el servidor **para** aportar a la red o liberar recursos de mi máquina
Prioridad: *Should*. Puntos: **8**
### HU-11/Asignación de Espacio de Relay*
**Como** Administrador de un nodo fuerte **quiero** configurar cuanto espacio voy a reservar para relay de mensajes **para** no consumir demasiados recursos por Relay
\*Esto podría ser o no una función en función de si los servidores de relay forman parte de los propios nodos fuertes<br>
Prioridad: *Should*. Puntos: **8**
## Historias divididas
> HU-03/Envío de archivos<br>
> \|- HU-03.1 imágenes<br>
>  --\|- HU-03.1.1 Configuración del envío de archivos regulares<br>
>  --\|- HU-03.1.2 Muestra/Compatibilidad con imágenes<br>
> \|- HU-03.2 Documentos/Envío e interpretación de documentos<br>
## I.N.V.E.S.T.
|Criterio|¿Se cumle?|Historias a revisar
|--|--|-
|Independent|Sí|N/A
|Negotiable|?
|Valuable|Sí|N/A
|Estimable|?
|Small|No|HU-03
|Testable|Sí?
