
# Documentación sobre el Desarrollo
**María Alejandra Cabrera, Juan Felipe Gómez, Simon Montoya**
### Video de explicación de la red

https://www.youtube.com/watch?v=UUVTdUCKN9g&ab_channel=MaleCabrera

## Elementos de red

Switches: Dispositivos que conectan varios dispositivos en una red local y que permite la comunicación entre ellos.
Access Point: Dispositivo que permite a dispositivos inalámbricos conectarse a una red.
Router: Dispositivo que dirige el tráfico de datos entre diferentes redes y permite la comunicación entre ellas.
Laptop, PC, Smartphone, Tablet: Dispositivos finales que se conectan a la red para acceder a distintos servicios.

## Tipo de red

La red utilizada es una red local (LAN), ya que conecta dispositivos dentro de un área limitada, como una casa en el caso de Anita Gonzales y su familia.

## Topología

La topología empleada es una topología en estrella extendida. En este diseño, cada switch representa una base central al que se conectan los dispositivos (PC, Access Point) en una forma de estrella, además los switches están conectados entre ellos para extender la red, lo que simplifica la expansión y la administración de dispositivos adicionales, lo cual también evita la sobrecarga de dispositivos, lo cual podría degradar el rendimiento de la red.

## Arquitectura

La red utiliza una arquitectura cliente-servidor para acceder a Internet, esto porque los dispositivos “cliente”, como las PC, smartphones y tablets, solicitan servicios al “servidor”, que en este caso es el router que les proporciona acceso a Internet y así a Netflix.

## Servicios

Esta red da servicios de conectividad, enrutamiento y acceso a Internet a los dispositivos conectados (Anita y su familia), de igual manera hay servicios de conectividad inalámbrica, seguridad, y una ampliación de cobertura, los cuales proporciona el Access Point.

## Modelos

La red funciona a través de un modelo OSI (Modelo de Interconexión de Sistemas Abiertos), el cual se basa en el concepto de dividir un sistema de comunicación en siete capas. La capa física se ocupa de las conexiones físicas, como los cables Ethernet y las conexiones inalámbricas. Los switches gestionan el movimiento de datos en la capa de enlace de datos, mientras que los routers lo hacen en la capa de red. La capa de transporte garantiza la entrega de datos mediante protocolos como el TCP o el DHCP. La capa de sesión establece y administra las conexiones de los elementos, la capa de presentación maneja el formato de datos, y la capa de aplicación ofrece finalmente el servicio directo a las aplicaciones y usuarios.

## Protocolos

La red utiliza varios protocolos para comunicarse y transmitir datos, los cuales incluyen el protocolo TCP/IP para la comunicación en la capa de red, y protocolos como DHCP para la asignación dinámica de direcciones IP a los dispositivos en la red. 

## Funcionalidad paso a paso:

### 1. Dispositivos y conexiones iniciales:

Hay 2 PC conectados al Switch 1, y 2 PC conectadas al Switch 2, lo que proporciona conectividad por cable para los dispositivos de escritorio, también hay un Access Point que da conectividad inalámbrica para un smartphone, una tablet y una laptop.

![WhatsApp Image 2024-02-18 at 6 17 28 PM](https://github.com/Simon-Montoya/Home-Network-Cisco-Packet-Tracer/assets/159563090/fed8e840-08a9-4f05-a6a6-f2e45460b1ad)
                 _**Topologia de la red local**_
### 2. Interconexión de dispositivos:

El Switch 1 y el Access Point están conectados al Switch 2, lo cual permite la interconexión entre los dispositivos conectados a esos switches.

### 3. Conexión al enrutador:

El Switch 2 está conectado a un router que funciona como un repetidor del router madre (el principal) así que los dispositivos de la red local se conectan a Internet a través de este router.

### 4. Conexión del router al proveedor de servicios de Internet:

El router está conectado a un router de acceso inalámbrico (el Home Router wireless router). El router de acceso inalámbrico proporciona la conexión a Internet a través del ISP, permitiendo que los dispositivos de la red local accedan a la web y otros servicios en línea.

### 5. Permitir el acceso a la página web:

Para permitir que la chica y su familia naveguen por una Netflix desde sus dispositivos, hay que asegurarse de que el router esté conectado a Internet y configurado con las direcciones IPs correctas para permitir el flujo de datos hacia la web entre los distintos elementos.


### 6. Navegación web desde dispositivos personales:

Una vez que la configuración esté completa, Anita Gonzales y sus familiares pueden acceder a Netflix desde sus dispositivos personales (PC, smartphone, tablet, laptop) conectados a la red local, solo es que abran un navegador web en sus dispositivos y busquen la aplicación.

## Conclusión:

El diseño de la red propuesto ofrece una estructura que cumple con los requisitos de conectividad para la chica y su familia, la combinación de dispositivos (switches, un access point y routers), proporciona una infraestructura bien organizada para soportar tanto la conectividad cableada como inalámbrica. Para abordar el desafío de permitir que ella chica y sus familiares naveguen por una página web desde sus dispositivos personales, se necesita de un conectividad a Internet a través de una configuración de routers, esto implica la asignación de direcciones IP, la gestión del tráfico y la implementación de políticas de seguridad, se utiliza una contraseña para proteger la red contra amenazas externas y garantizar la integridad de los datos. Teniendo en cuenta, se puede concluir con que el diseño de la red proporciona una base para cumplir con los requisitos de conectividad de Anita Gonzales y su familia a través de Netflix desde sus dispositivos.

## Desafios encontrados: 

Uno de los principales desafíos encontrados fue la configuración de los dispositivos de red, especialmente de los routers y switches debido a la asignación de direcciones IP y la configuración de la conectividad entre los dispositivos. Adicionalmente, la saturación de conexiones en el switch 2 planteaba dificultades, por lo que había una señal un 25% más débil al utilizar el ping desde el primer PC hasta la última laptop, lo que también demuestra  la importancia de considerar la escalabilidad de la red pues a medida que se agregan más dispositivos y usuarios, es fundamental asegurarse de que la de red pueda adaptarse y crecer de forma correcta. Al haber tantos dispositivos conectados al mismo switch, fue necesario modificar la red y cambiar unos dispositivos del segundo al primer switch, con eso la señal volvió a ser del 100% entre los dispositivos.

## Referencias

[1] CARLOS ALEJANDRO FLORES, "1125 - CREAR UNA RED SIMPLE CON PACKET TRACER" YouTube, 2020. [Online]. Available: https://www.youtube.com/watch?v=FA0D6bQjPg4&ab_channel=CARLOSALEJANDROFLORESHILAZACA [Accessed: Feb. 17, 2024].

[2] MasterHeHeGar, "18 - Cómo crear una Red Inalámbrica simple en Packet Tracer (CyERD)" YouTube, 2012. [Online]. Available: https://www.youtube.com/watch?v=LeS9eeKYRI0&ab_channel=MasterHeHeGar. [Accessed: Feb. 17, 2024].

[3] Josué Fortis, "Clase 3 - Red inalámbrica WIFI con Access Point con Cisco Packet Tracer" YouTube, 2017. [Online]. Available: 
https://www.youtube.com/watch?v=qRKTaR3jiGg&t=7s&ab_channel=Josu%C3%A9Fortis. [Accessed: Feb. 17, 2024].

[4] Josué Fortis, "Clase 2 - Red local con Cisco Packet Tracer" YouTube, 2017. [Online]. Available: 
https://www.youtube.com/watch?v=WAihcBkF8UM&t=3s&ab_channel=Josu%C3%A9Fortis. [Accessed: Feb. 17, 2024].

[5] Cloudflare, "¿Qué es el modelo OSI?" Cloudflare. [Online]. Available: https://www.cloudflare.com/es-es/learning/ddos/glossary/open-systems-interconnection-model-osi/. [Accessed: Feb. 17, 2024].

[6] KIO Networks, "¿Qué son y para qué sirven los protocolos de comunicación de redes? " KIO Networks Blog. [Online]. Available: https://www.kio.tech/blog/data-center/protocolos-de-comunicaci%C3%B3n-de-redes#:~:text=Un%20protocolo%20es%20un%20conjunto,a%20trav%C3%A9s%20de%20una%20red.. [Accessed: Feb. 17, 2024].

[7] Lucidchart, "¿Qué es un modelo de base de datos?" Lucidchart Blog. [Online]. Available: https://www.lucidchart.com/pages/es/que-es-un-modelo-de-base-de-datos#:~:text=El%20modelo%20de%20red%20se,con%20conjuntos%20de%20registros%20relacionados.. [Accessed: Feb. 17, 2024].

[8] ReactiveProgramming.io, "Estilos Arquitectónicos: Cliente-Servidor," ReactiveProgramming.io Blog. [Online]. Available: https://reactiveprogramming.io/blog/es/estilos-arquitectonicos/cliente-servidor. [Accessed: Feb. 17, 2024].

[9] Alestra, "Los diferentes tipos de redes y sus usos," Alestra Blog. [Online]. Available: https://www.alestra.mx/blog/los-diferentes-tipos-de-redes-y-sus-usos. [Accessed: Feb. 17, 2024].

[10] OSCAR BLANCARTE,"Arquitectura Cliente-Servidor" OSCAR BLANCARTE Blog. [Online]. Available: https://reactiveprogramming.io/blog/es/estilos-arquitectonicos/cliente-servidor. [Accessed: Feb. 17, 2024].

[11] Skills for all. "Exploring Networking with Cisco Packet Tracer." [Online]. Available: https://skillsforall.com/course/exploring-networking-cisco-packet-tracer?courseLang=en-US. [Accessed: Feb. 17, 2024].





