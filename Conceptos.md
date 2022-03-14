## IPCONFIG

> Este comando muestra todos los valores de configuración de red TCP/IP actuales, actualiza la configuración del DHCP y del DNS. Al utilizar el comando ipconfig sin parámetros, muestra la versión 4 del protocolo de internet (IPv4) y las direcciones IPv6, la máscara de subred y la puerta de enlace predeterminada para todos los adaptadores. /all,/displaydns,/flushdns,/registerdns,/release,/release6,/renew,/renew6,/setclassid,/showclassid,/?  [1]

## PING

>Verifica el estado de conectividad de nivel IP(IP-level) a otra computadora TCP/IP, enviando mensajes de control de internet. Ping, es el comando TCP/IP principal, utilizado para solucionar los problemas de conectividad, accesibilidad y resolución de nombres. Al utilizar este comando sin parámetros, muestra el contenido de ayuda. también sirve para verificar ciertas direcciones ip, como la del pc utilizada. /t, /a, /n, /l, /f, /v, /r, /s, /j, /k, /w, /R, /S, /4, /? [2]

## TRACERT

>Esta es una de las principales herramientas de diagnóstico que determina la ruta tomada a un destino mediante el envío de solicitudes de eco del protocolo ICMP o mensajes ICMPv6 al destino con valores de campo de tiempo de vida (TTL) que se mantienen incrementando. Este comando determina la ruta al enviar el primer mensaje de solicitud de eco con un TTL de 1 e incrementando el TTL una vez en cada transmisión subsiguiente; realiza está acción hasta que el objetivo responda o se alcance el número máximo de saltos, por defecto el número máximo de saltos es 30, sin embargo, se puede especificar usando el parámetro /h. /d, /h, /j, /w, /R, /S, /4, /6, /? [3]

## NETSTAT
>Muestra las conexiones TCP activas, los puertos en los que la computadora está escuchando, las estadísticas de Ethernet, la tabla de enrutamiento de IP, las estadísticas de IPv4 (para los protocolos IP, ICMP, TCP y UDP) y las estadísticas de IPv6 (para IPv6, ICMPv6, TCP sobre IPv6 y UDP sobre protocolos IPv6). -a, -b, -e, -n, -o, -p, -s, -r, <interval>, /?[3]

## PATHPING

>Este comando nos sirve para verificar y analizar la latencia de red o perdida de paquetes de datos utilizando saltos o hops entre los dos extremos (Dirección de Origen y Dirección de Destino). Para obtener la información se envía mensajes de eco durante un tiempo determinado a cada router de los equipos de origen y destino con el fin de evaluar los resultados obtenidos por cada enrutador. [12]

## TELNET

>Es un protocolo de acceso remoto, este es considerado un protocolo bastante inseguro al no tener las conexiones cifradas. Este protocolo es normalmente utilizado como método de asistencia para solucionar problemas en un equipo desde otro. Para usar este comando es necesario que ambos equipos tengan el protocolo activado, un equipo 1 le envía al equipo 2 una solicitud de acceso y el equipo 2 responde solicitando un usuario y contraseña. [13]

## NET

* NET ACCOUNT: Actualiza la base de datos de cuentas de usuarios y además modifica los requisitos de contraseñas e inicio de sesión de todas las cuentas de un equipo.
* NET COMPUTER: Nos permite eliminar o añadir equipos del dominio.
* NET CONFIG: Nos permite observar información básica de la estación de trabajo o del servidor.
* NET CONTINUE: Volver a poner en marcha algún servicio que se haya pausado en el servidor.
* NET FILE: Visualizar y cerrar archivos abiertos en el servidor.
* NET GROUP/ NET LOCALGROUP: Visualizar y añadir un grupo ya sea en el servidor local, en un host local o la base de datos del dominio. A su vez nos permite visualizar y añadir usuarios a un grupo. También sirve para añadir comentarios.
* NET HELP: Nos muestra ayuda de un comando solicitado.
* NET HELPMSG: Solicitar ayuda al sistema acerca de un mensaje de error.
* NET PAUSE: Pausar algún servicio en el servidor.
* NET PRINT: Permite la visualización y manejo de los trabajos de impresión.
* NET SESSION: Nos permite visualizar información acerca de sesiones iniciadas y las termina.
* NET SHARE: Visualización y manejo de los recursos compartidos.
* NET START: Observar y ejecutar servicios.
* NET STATISTICS: Muestra el registro de estadísticas para el servicio locar de Workstation o servidor.
* NET STOP: Detener servicios en un servidor.
* NET TIME: Sincroniza o visualizar el reloj de este equipo con el de otro equipo o dominio.
* NET USE: Se utiliza mayormente para conectar o desconectar un recurso compartido o equipo.
* NET USER: Visualizar un usuario o modificar las características de este. [14]

## ROUTE

>Este comando nos permite visualizar, agregar o eliminar rutas de un servidor, con el fin de llevar un mejor control en la tabla de enrutamiento del sistema. En la tabla de enrutamiento las entradas pueden ser originadas desde protocolos dinámicos o estáticos. Este protocolo junto con el complemento MMC nos da la posibilidad de visualizar y modificar todo el enrutamiento IP y las rutas estáticas.[15]

## ARP

> El commando Address Resolution Protocol - Protocolo de resolución de direcciones se encarga de convertir las direcciones de internet, en las direcciones exclusivas de hardware del área local. Este se usa para comunicar dos nodos que se encuentre en redes LAN diferentes utilizando direcciones de hardware de bajo nivel.[16]

## NBTSTAT

> El comando nos permite ver las estadísticas del protocolo y conexiones TCP/IP actuales utilizando NBT (NetBIOS sobre TCP/IP). por lo tanto, es una herramienta que nos permite solucionar problemas con la resolución de nombres llevada a cabo por NetBIOS. En donde encontramos los siguientes comandos:
* NBTStat –n:  muestra los nombres que fueron registrados de forma local en el sistema por aplicaciones, tales como el servidor y el redirector.
* NBTStat –c: muestra la caché de nombres NetBIOS, que contiene las traslaciones nombre-dirección para otras computadoras.
* NBTStat –R: purga la caché de nombres y la carga de nuevo desde el fichero LMHOSTS.
* NBTStat –a: <nombre> realiza un comando de estado del adaptador NetBIOS contra la computadora especificada por nombre. El comando de estado de adaptador devuelve la tabla de nombres NetBIOS para esa computadora además de la dirección MAC de la tarjeta adaptadora.
* NBTStat –S:  lista las sesiones NetBIOS en curso y sus estados, incluyendo estadísticas.[17]


## NETSH

>Netsh es un “command-line scripting utility” que nos permite mostrar y modificar la configuración de red de un computador que está actualmente operando. Se utiliza para configuras los equipos remotos y locales ya que nos permite un grupo de comandos en modo de lotes.[18]

## GETMAC

>El comando nos retorna como su nombre lo dice la dirección MAC y la lista de los protocolos asociados a la dirección para las tarjetas de red de cada computador, ya sea de manera local o por la red, este comando es útil cuando se desee pasar la MAC un analizador de red, o para saber los protocolos actuales en use en cada adaptador.[19]
