## a) Un administrador de red digita el comando de red mostrado en la Figura 1. ¿Qué significa la dirección de red que se encuentra entre los corchetes?

![image](https://user-images.githubusercontent.com/78450717/158216378-b5276689-f794-462f-8628-d749f4a525e1.png)


> La dirección que se encuentra dentro de los corchetes es la dirección IP privada que tiene nuestro Router que así mismo es una IP de la red local.

>Además de esto nos permite ver el tamaño del paquete de datos enviado en bits, el tiempo que tarda en enviarlo y en recibir respuesta del host. Por otro lado, el TTL(time to live) es el mecanismo que utiliza para limitar la duración de la información que circula por la red y se realiza para que el paquete no esté recorriendo la red infinitamente y se pueda descartar cuando llegue el momento. Así mismo, nos muestra el número de paquetes enviados, recibidos y perdidos.[4] Finalmente nos muestra el tiempo de aproximación de ida y vuelva en milisegundos el cual nos sirve para saber el tiempo promedio que tardaron las 4 peticiones de PING.  

## b) Un administrador de red digita el comando de red mostrado en la Figura 2. ¿Qué quiere decir Tiempo de espera agotado para esta solicitud?
![image](https://user-images.githubusercontent.com/78450717/158216456-a6c81e50-7c7d-4c48-b5da-5e4499662059.png)


>Esto quiere decir que no ha podido establecer contacto con el host de destino, también se observa en la información de los paquetes que se enviaron 4 paquetes y se recibieron 0, lo que significa que hay 4 paquetes perdidos. [5]


## c) Un administrador de red digita el comando de red mostrado en la Figura 3. Explique el significado de: (1) bytes=32, (2) tiempo=7ms, y (3) T’0TL=64.
![image](https://user-images.githubusercontent.com/78450717/158216613-5e84f8f4-29d2-484e-9370-dc4f96f6fa39.png)


>Como se mencionó anteriormente en la respuesta de la pregunta a, los bites hacen referencia al tamaño del paquete de datos enviados, que en este caso es de 32 bites, el tiempo hace alusión a los milisegundos que se tardó en enviar el paquete y recibir respuesta del host de destino. Que como se ve en la imagen primero tardo 7ms y luego 3ms. Finalmente el TTL que en este caso es de 64 alude al tiempo de vida del paquete de datos, además en cada salto que da hasta llegar al host se descuenta uno y esto tiene el fin de no permitir que el paquete recorra la red infinitamente. [5]


## d) Un administrador de red digita el comando de red mostrado en la Figura 4. ¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico?

![image](https://user-images.githubusercontent.com/78450717/158216661-42b77879-03fc-4924-8a77-7317ca467511.png)


> Utilizando el comando arp-g el cual cumple la misma función que el comando arp-a nos permite visualizar una lista de los dispositivos encontrados en la cache ARP del host, es decir las combinaciones de direcciones para todas las interfaces de red que utilizan ARP. En dicha lista se observa la dirección lógica (IP), la dirección física (MAC) y la forma en la que ha sido generada ya sea estática o dinámica.


>Por otro lado, el direccionamiento dinámico se encuentra constituido de una fecha y de un vencimiento, donde esta es eliminada de la cache al cumplirse el tiempo de vencimiento, en cambio el direccionamiento estático estará disponible hasta que el dispositivo se apague o se vuelva a encender y la cache se borra por completo.[6]



## e) Un administrador de red digita el comando de red mostrado en la Figura 5. Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica.

![image](https://user-images.githubusercontent.com/78450717/158216706-b8f86558-02bd-418a-9ea9-448a162a057b.png)

>El comando netstat-r es utilizado para visualizar la tabla de enrutamiento de la red actual. 

> Destino de red: Compete a la red de destino (host) a donde se dirigirá el paquete de datos enviado. [7]

>Mascara de red: Esta es una combinación de bits cuya función es indicar a otros dispositivos que parte de la dirección IP es el numero de la red (incluyendo la subred) y que parte es del host. En este caso se utiliza para demarcar la máscara de subred a la que se debe ir.[7]

>Puerta de acceso: Precisa el portal que se usa para enviar paquetes.[8]

>Interfaz: Indica la interfaz del host local, por donde salen los paquetes de datos para mas adelante llegar al destino.[7]

>Métrica: Indican el número mínimo de saltos necesarios para alcanzar la red de destinos con el fin de dar prioridad.[8]

## f)Un administrador de red digita el comando de red mostrado en la Figura 6. ¿Para qué sirve esa información? ¿Realiza la misma función de netstat –p TCP?

![image](https://user-images.githubusercontent.com/78450717/158217430-6cc20c04-26fe-4301-9c8c-ef6d07a8a1ac.png)

netstart/ y netstart -p TCP realizan la misma función la cual es presentar información sobre el estado de los protocolos de transporte (TCP, SCTP O UDP). Utilizando el comando netstart-p puedes decidir cual protocolo visualizar. Por otro lado, utilizando el comando netstart/ solo muestra las conexiones con el protocolo especifico en este caso TCP.[9]


## g) Un administrador de red digita el comando de red mostrado en la Figura 7. ¿Qué significa Traza? ¿Qué indica el número de saltos? ¿Qué significa el <1 ms en cada salto? ¿Para qué se realiza una Traza? ¿En qué momento es útil utilizar el comando Tracert?

![image](https://user-images.githubusercontent.com/78450717/158217490-599aff12-fdb1-4a4c-bef2-4ee3aaa0b0fa.png)


> La primera línea de salida del comando tracert nos describe lo que se va a realizar, en este caso la palabra” Traza” nos indica una ruta de rastreo, luego vemos el sistema y la dirección IP del destino. Luego se observan el número de saltos o hops máximo que se utilizaran durante la ruta. Un salto es producido cuando un paquete de datos pasa de un segmento de red al siguiente, entonces el conteo de saltos hace alusión al número de dispositivos por los cuales el paquete de datos debe pasar para llegar al destino. [10]
En cada salto se nos proporciona la información en ms del RTT (Round Trip Time) de los tres paquetes que este comando envía por defecto. El RTT es el tiempo necesario para que el paquete de datos realice un salto o hop y se devuelva, esto algunas veces también es reconocido como latencia. [10]
El comando Traza es utilizado para seguir el camino que toman los paquetes de datos que vienen desde un host. Este comando nos permite observar una estadística de la latencia de red de los paquetes, representado en una estimación de la distancia (hops o saltos) a la que se encuentra ambos equipos (Emisor / receptor). [11]
Este comando se usa a la hora de averiguar si hay algún problema en el trayecto hacia un equipo de red interna, externa o sitio web, es decir verifica que la comunicación con el host de destina se pierde o se interrumpe en algún momento. Este comando es bastante útil en redes locales muy grandes. [11]




