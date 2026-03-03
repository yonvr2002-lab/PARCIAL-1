# PARCIAL-1
# Respuestas a parcial 1, 1er corte
<img width="1693" height="294" alt="image" src="https://github.com/user-attachments/assets/5582dfd1-95fb-474a-a276-2a93c6b3b93c" />
<img width="1740" height="551" alt="image" src="https://github.com/user-attachments/assets/c71fd230-cd9f-4238-9f14-1343cef4eb4f" />
<img width="1595" height="713" alt="image" src="https://github.com/user-attachments/assets/884f3d22-7e5e-4bc6-879c-1a6f08e7ffb2" />

A. La latencia es el tiempo que tarda un paquete en llegar a su destino, mientras que el jitter es la variación en el retardo entre paquetes consecutivos.
En una llamada VoIP, el jitter tiene un impacto más negativo que la latencia, porque provoca que los paquetes de audio lleguen con retrasos irregulares, generando cortes, saltos y distorsión en la voz.

B. UDP es más eficiente en términos de throughput, debido a que su cabecera es más pequeña y no incorpora mecanismos de control ni retransmisión, lo que reduce la sobrecarga.
TCP es el que ofrece mayor control sobre la pérdida de paquetes, ya que su cabecera incluye números de secuencia y confirmaciones (ACK), lo que permite detectar paquetes perdidos y retransmitirlos.
La diferencia se explica por la anatomía de sus cabeceras:
TCP incorpora campos para control y fiabilidad, mientras que UDP solo contiene la información mínima necesaria para el envío.

C. El protocolo que llena la tabla mostrada por el comando arp -a es ARP.
Su función principal es resolver direcciones IP en direcciones físicas (MAC) dentro de una red local.
Esta información es necesaria para construir la trama Ethernet, ya que dicha trama utiliza direcciones MAC de origen y destino. Por lo tanto, antes de encapsular un paquete IP en una trama Ethernet, el equipo debe conocer la dirección MAC asociada a la IP de destino, información que se obtiene mediante ARP.

D. Dos diferencias clave entre SNMPv2c y SNMPv3 son:
1.	En seguridad, SNMPv2c utiliza community strings enviadas en texto plano, sin autenticación ni cifrado, mientras que SNMPv3 incorpora autenticación, control de acceso por usuario y soporte de cifrado.
2.	En el tipo de mensajes, SNMPv3 añade información de seguridad dentro de sus mensajes (usuario, autenticación y privacidad), mientras que SNMPv2c maneja mensajes sin mecanismos de protección integrados.

E.  Un OID es un identificador que representa de forma única un objeto gestionado dentro de un dispositivo.
La MIB es la base de datos que contiene todos los objetos gestionables, y cada uno de ellos se identifica mediante un OID.
Para conocer la cantidad de bytes recibidos por una interfaz de red se debe utilizar la operación SNMP Get, ya que se trata de una consulta de un valor almacenado en la MIB.
No es adecuado utilizar un Trap, porque los Trap son mensajes no solicitados que el agente envía para notificar eventos, y no para responder a consultas específicas realizadas por el administrador.

<img width="1728" height="872" alt="image" src="https://github.com/user-attachments/assets/f578bdfe-ce49-4f44-b5f9-19d956dd08ec" />
<img width="1574" height="321" alt="image" src="https://github.com/user-attachments/assets/18553fbb-9732-408d-b620-35846ea0a5c9" />

A.  La cabecera Ethernet está compuesta por la dirección MAC de destino, la dirección MAC de origen y el campo Tipo.
La MAC destino identifica al receptor de la trama, la MAC origen identifica al emisor y el campo Tipo indica el protocolo de capa superior encapsulado.
El valor 0x0800 en el campo Tipo indica que la carga útil de la trama corresponde a un paquete IPv4.

B.  El campo Protocolo de la cabecera IPv4 indica qué protocolo de capa superior está encapsulado en el paquete IP. En este caso, el valor 6 identifica a TCP.
El campo TTL (Time To Live) indica el número máximo de saltos que el paquete puede realizar a través de routers. Cada router decrementa este valor en una unidad y, cuando llega a cero, el paquete es descartado.
El TTL es importante porque evita que los paquetes queden circulando indefinidamente en la red debido a bucles de enrutamiento.

C.  En la cabecera TCP, el flag ACK indica que el segmento contiene un acuse de recibo válido y confirma la recepción de datos previos.
El flag PSH indica que los datos deben ser entregados inmediatamente a la aplicación receptora, sin esperar a que se llene el buffer.
El campo Puerto destino: 80 indica que el paquete va dirigido a un servicio web HTTP en el host destino.

D.  Si el mismo paquete se enviara utilizando IPv6, la cabecera IPv6 reemplazaría a la cabecera IPv4 mostrada.
Una mejora notable en su procesamiento por parte de los routers es que la cabecera IPv6 tiene un tamaño fijo y no incluye checksum de cabecera, lo que reduce el trabajo de procesamiento en cada salto y permite un reenvío más eficiente de los paquetes.

<img width="1715" height="535" alt="image" src="https://github.com/user-attachments/assets/edad3d3b-77c9-4802-a59f-15dcef0c3e50" />
<img width="1555" height="524" alt="image" src="https://github.com/user-attachments/assets/0f1487d7-ebd3-4db9-a44c-dacca041b94c" />

A.  El comando pathping 8.8.8.8 permite identificar la ruta hacia el destino y, adicionalmente, medir la calidad del enlace en cada salto, mostrando tiempos de respuesta y porcentaje de pérdida de paquetes por router.
A diferencia de ping, que solo indica conectividad y latencia entre el origen y el destino final, pathping permite detectar en qué punto intermedio de la ruta se presentan pérdidas o degradación.
A diferencia de tracert, que únicamente muestra la ruta, pathping también calcula estadísticas de pérdida de paquetes en cada salto.
El proceso que sigue pathping es el siguiente: primero descubre la ruta hacia el destino utilizando paquetes con valores de TTL crecientes, como lo hace tracert. Luego envía múltiples mensajes ICMP a cada uno de los routers identificados en la ruta y, a partir de las respuestas, calcula la latencia y el porcentaje de pérdida de paquetes por nodo y por enlace.

B.  El comando utilizado (requiere tener instalado Net-SNMP en Windows) es: snmpwalk -v 2c -c public 192.168.1.1 1.3.6.1.2.1.2
•	-v 2c: Especifica la versión del protocolo.
•	-c public: Es la cadena de comunidad de solo lectura.
•	1.3.6.1.2.1.2: Es el OID estándar para el grupo de interfaces (ifTable).
Evento de "authenticationFailure" y ventajas del Trap:
•	Evento provocado: Este mensaje se genera cuando el router recibe una solicitud SNMP con una cadena de comunidad incorrecta (un intento de acceso fallido).
•	Ventaja del Trap vs Polling: La principal ventaja es la inmediatez y la eficiencia. Mientras que el polling requiere que el gestor pregunte periódicamente (consumiendo ancho de banda y CPU), el trap permite que el router informe al gestor en tiempo real solo cuando ocurre un evento crítico, reduciendo el tráfico innecesario en la red.

<img width="1718" height="642" alt="image" src="https://github.com/user-attachments/assets/a703eb32-29ed-4724-bc81-fec0788b75c5" />
<img width="1747" height="739" alt="image" src="https://github.com/user-attachments/assets/359873cf-696d-4c47-a94f-49025f6c37ae" />

- Capas del Modelo OSI Involucradas
Capa de Aplicación (7): Es donde actúan los comandos de Git (add, commit, push) y los protocolos de transferencia como HTTPS o SSH.

Capa de Transporte (4): Utiliza el protocolo TCP para garantizar que los fragmentos del código lleguen completos y en orden mediante el uso de segmentos.

Capa de Red (3): Se encarga del direccionamiento mediante paquetes IP y la determinación de la ruta hacia los servidores de GitHub.

- Protocolos y Estructuras de Datos
DNS e ICMP: Protocolos iniciales para traducir la URL de GitHub y verificar latencia.

TCP/IP: Protocolo base para la conexión persistente.

Estructuras: La información se organiza en Datos (Capa 7), se divide en Segmentos (Capa 4), se empaqueta en Paquetes (Capa 3) y se transmite en Tramas (Capa 2).

- Comandos de Verificación y Diagnóstico
Para asegurar el éxito de la operación antes del push, se pueden utilizar:

ping github.com: Verifica conectividad básica y latencia.

nslookup github.com: Comprueba que el servidor DNS resuelva correctamente la IP del destino.

tracert github.com: Identifica si hay algún nodo intermedio fallido en la ruta.

netstat: Permite ver si la sesión TCP con GitHub se ha establecido correctamente.

- Relación con Conceptos de Teletráfico
El éxito del "viaje del commit" depende de tres factores clave:

Latencia: Si es muy alta, la sincronización con el servidor remoto puede expirar (timeout).

Pérdida de paquetes: Un porcentaje de pérdida elevado impedirá que el commit se complete, obligando a constantes retransmisiones de TCP.

Throughput (Tasa de transferencia): Determina la velocidad real de subida; un bajo throughput hará que el envío de archivos grandes sea lento o inestable.

<img width="1570" height="754" alt="image" src="https://github.com/user-attachments/assets/1231f0cc-17f0-47d1-b6a2-6e970c998f50" />

- Conectividad IP con los servidores de GitHub
Comando a usar: ping github.com.

Capa del modelo OSI: Este comando verifica principalmente la Capa 3 (Red).

Protocolo: Utiliza el protocolo ICMP (Internet Control Message Protocol) para enviar mensajes de "Echo Request" y recibir "Echo Reply".

Propósito: Asegura que existe una ruta lógica activa entre tu máquina local y el destino remoto.

- Obtención de la dirección IP (Resolución de nombres)
Proceso: El equipo envía una consulta a un servidor jerárquico para traducir el nombre de dominio (github.com) en una dirección IP numérica que los routers puedan entender.

Protocolo involucrado: DNS (Domain Name System).

Capa del modelo OSI: Pertenece a la Capa 7 (Aplicación).

Diagnóstico manual: Si la resolución falla, el comando de red indicado para diagnosticarlo es nslookup github.com o dig github.com.

- Impacto del Teletráfico: Latencia alta y variable
Métrica afectada: Se ve afectado principalmente el Jitter (variación de la latencia en el tiempo) y la Latencia misma.

Influencia en el "git push":

Una latencia alta y variable puede provocar que la conexión TCP (Capa 4) sea inestable.

Durante el git push, esto podría causar Timeouts (tiempos de espera agotados), obligando a Git a reintentar el envío de los paquetes de datos constantemente, lo que ralentiza o incluso cancela la operación de subida al repositorio remoto.

<img width="1701" height="783" alt="image" src="https://github.com/user-attachments/assets/62d1e886-b6b1-4cc4-883d-743f6397e3cb" />

Paso 2: Establecimiento de la conexión para el push

- Protocolo de Transporte y Mecanismo de Conexión
Protocolo: Para abrir una conexión fiable antes de enviar datos, Git utiliza TCP (Transmission Control Protocol) en la Capa de Transporte.

Mecanismo (Three-way Handshake): Es el proceso de tres pasos para establecer la conexión sincronizada:

SYN: El cliente envía un segmento con la bandera Synchronize para iniciar la conexión.

SYN-ACK: El servidor responde confirmando la recepción y enviando su propia bandera de sincronización.

ACK: El cliente confirma la recepción del mensaje del servidor. Una vez terminado, la conexión está establecida y lista para transferir datos.

- Observación de Tráfico en Tiempo Real
Herramienta: La herramienta estándar para observar segmentos TCP en tiempo real es Wireshark.

Filtro sugerido: Para ver solo el tráfico hacia o desde GitHub (asumiendo que conoces su IP), usarías el siguiente filtro en la barra de búsqueda de Wireshark:

ip.addr == [IP_DE_GITHUB] o simplemente tcp && ip.addr == [IP_DE_GITHUB]

- Puertos y Capa del Modelo OSI
Puertos Típicos:

Puerto Destino: Generalmente es el 443 (si se usa HTTPS) o el 22 (si se usa SSH).

Puerto Origen: Es un puerto efímero (un número aleatorio alto entre 49152 y 65535) asignado dinámicamente por el sistema operativo del cliente.

Capa OSI: La gestión de estos puertos y la segmentación de los datos se realiza en la Capa 4 (Transporte).

<img width="1721" height="830" alt="image" src="https://github.com/user-attachments/assets/6c904852-5552-48d0-beb4-e348c2020b83" />

Paso 3: Encapsulamiento y enrutamiento de los datos
- El Proceso de Encapsulamiento (PDU por capa)
A medida que los archivos de tu commit bajan por el modelo OSI, se les añade información de control (cabeceras). Las Unidades de Datos de Protocolo (PDU) reciben los siguientes nombres:

Capa de Aplicación: Se denominan simplemente Datos o Mensajes.

Capa de Transporte: Los datos se dividen en Segmentos (con cabecera TCP).

Capa de Red: El segmento se introduce en un Paquete (con cabecera IP que incluye la IP de GitHub).

Capa de Enlace: El paquete se encapsula en una Trama (Frame), lista para ser transmitida como bits por el medio físico.

- Congestión en el camino y Mitigación
Si un router intermedio está congestionado y descarta paquetes, el "git push" se vería afectado por una caída en el throughput y posibles errores de conexión.

Mecanismo de mitigación: Se activaría el Control de Congestión de TCP. Este mecanismo detecta la pérdida de paquetes y reduce automáticamente la ventana de transmisión para no saturar más la red, retransmitiendo los segmentos perdidos.

Comando de diagnóstico: El comando tracert github.com (o pathping) es el ideal, ya que muestra el tiempo de respuesta en cada "salto" y permite identificar exactamente en qué router se están perdiendo los paquetes.

- El campo TTL (Time To Live)
En la cabecera IP, el campo que evita que un paquete dé vueltas infinitas es el TTL (Tiempo de Vida).

Funcionamiento: Es un valor numérico (por ejemplo, 64) que se reduce en 1 unidad cada vez que el paquete atraviesa un router (un salto).

Finalidad: Si el TTL llega a 0 antes de alcanzar su destino, el router descarta el paquete y envía un mensaje de error al emisor. Esto evita que paquetes "huérfanos" saturen los enlaces debido a bucles de enrutamiento.

<img width="1584" height="802" alt="image" src="https://github.com/user-attachments/assets/25ccbfb2-7353-4360-ab38-c2c764c4b5b8" />

Paso 4: Confirmación y fin de la comunicación

- Confirmación de recepción y Fiabilidad
Tipo de mensaje TCP: GitHub utiliza mensajes de tipo ACK (Acknowledgment) para confirmar la recepción correcta de cada segmento de datos.

Relación con pérdida de paquetes y fiabilidad: Este mecanismo es el corazón de la fiabilidad de TCP. Si un paquete se pierde en el camino, el emisor no recibirá el ACK correspondiente y, tras un tiempo de espera, retransmitirá automáticamente los datos. Esto garantiza que el commit llegue íntegro a GitHub a pesar de posibles fallos temporales en la red.

- Cierre ordenado de la conexión
Una vez que el push ha terminado, la conexión no se corta abruptamente, sino que se realiza un cierre en cuatro pasos mediante la bandera FIN:

El cliente envía un segmento FIN indicando que no tiene más datos que mandar.

El servidor responde con un ACK para confirmar la petición de cierre.

El servidor envía su propio FIN para cerrar su lado de la conexión.

El cliente responde con un último ACK, y la conexión se cierra formalmente.

- Monitoreo con SNMP (Perspectiva del Administrador)
Si estuvieras monitoreando el router de salida durante este proceso, podrías observar las siguientes métricas en el agente SNMP:

ifOutOctets / ifInOctets: Cantidad total de bytes transmitidos y recibidos (volumen del push).

ifOutErrors: Paquetes descartados por errores en la interfaz de salida.

ifOutDiscards: Paquetes eliminados debido a congestión en las colas del router.

Versión de SNMP recomendada: Si necesitas que las consultas y los datos del monitoreo viajen cifrados (encriptados), debes utilizar SNMPv3, ya que es la única versión que proporciona autenticación y privacidad (encryption) de forma nativa.
