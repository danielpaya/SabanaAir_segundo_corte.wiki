# Diseño y Validación del Componente de Conectividad IoT para la Red de Monitoreo de Calidad del Aire en Sabana Centro

## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  
Docente: Juan Manuel Aranda López King  

### Integrantes
- Daniel Felipe Pallares Klein — 0000322826
- Juan Sebastián Ulloa Mejía — 0000271579

---

## 1. Propósito de esta entrega

Esta wiki documenta específicamente el **componente de conectividad IoT** del proyecto de monitoreo de calidad del aire desarrollado por el equipo. Su propósito es responder al enunciado de la actividad, que exige:

- diseñar la conectividad de la solución IoT;
- definir el tipo de red y los protocolos de comunicación;
- incorporar MQTT en la arquitectura propuesta;
- validar el diseño mediante simulación en Cisco Packet Tracer;
- explicar cómo esta conectividad se integraría con el proyecto real basado en ESP32.

Por tanto, esta entrega **no reemplaza** la wiki del prototipo físico previamente desarrollado. La wiki anterior documenta el sistema embebido autónomo; la presente wiki documenta la **extensión del sistema hacia un ecosistema IoT conectado**.

---

## 2. Relación con el proyecto base

El proyecto base del equipo consiste en un sistema IoT de bajo costo para monitoreo local de calidad del aire, construido sobre un ESP32 y sensores ambientales. En su versión actual, el prototipo:

- adquiere variables de calidad del aire y meteorológicas;
- procesa localmente los datos en el ESP32;
- clasifica el estado ambiental;
- muestra el resultado en LCD;
- activa alertas locales mediante buzzer y LED.

Ese desarrollo fue concebido inicialmente para operar sin depender de una infraestructura externa de red. Sin embargo, la actividad actual exige diseñar y validar cómo ese sistema podría escalar hacia una **red de nodos IoT**, con conectividad inalámbrica, gateway, servidor o plataforma, y usuario final.

En consecuencia, esta entrega plantea una arquitectura donde múltiples nodos de monitoreo se conectan a una infraestructura de red para enviar sus datos hacia una plataforma central, manteniendo al mismo tiempo la lógica de procesamiento local en el ESP32.

---

## 3. Proceso identificado y beneficio de la conectividad IoT

El proceso identificado es el **monitoreo distribuido de calidad del aire** en distintos puntos de una zona de interés. El profesor aclaró que la propuesta debía representar una **red de nodos de calidad de aire** y no un único dispositivo aislado. Por esta razón, el diseño de conectividad se planteó como una **Wireless Sensor Network (WSN)** con múltiples nodos de captura distribuidos.

La conectividad IoT aporta valor al proceso porque permite:

- desplegar varios nodos de monitoreo en distintos puntos;
- recolectar datos de forma distribuida;
- centralizar la información en un servidor o plataforma IoT;
- escalar el sistema más allá de un único prototipo;
- habilitar un usuario final o dashboard para visualización remota.

Así, el sistema deja de ser solo un dispositivo embebido local y pasa a formar parte de un ecosistema IoT completo.

---

## 4. Diseño general de la solución de conectividad

### 4.1 Enfoque de red

Se seleccionó una arquitectura basada en **Wi-Fi** para la conexión de los nodos, debido a que:

- el ESP32 soporta conectividad Wi-Fi de forma nativa [1], [5];
- permite una implementación de bajo costo y rápida integración;
- facilita la validación en entorno de laboratorio mediante Cisco Packet Tracer;
- es adecuada para un prototipo académico con enfoque de expansión futura.

La propuesta conceptual integra los siguientes componentes:

- **Nodos sensores**: cada nodo representa un dispositivo de captura ambiental basado en ESP32;
- **Gateway**: router inalámbrico que concentra el tráfico de los nodos;
- **Servidor / plataforma IoT**: punto central donde se reciben, organizan y exponen los datos;
- **Conectividad a Internet**: enlace futuro desde el gateway hacia una plataforma o broker accesible remotamente;
- **Usuario final / dashboard**: interfaz de visualización y consulta de la información.

### 4.2 Ecosistema IoT propuesto

La solución se organiza en capas:

#### Capa de percepción
- Nodos de medición de calidad del aire basados en ESP32.
- Sensores de partículas y variables ambientales del proyecto base.

#### Capa de borde o edge
- Procesamiento local en cada nodo.
- Clasificación del estado ambiental antes de transmitir.

#### Capa de conectividad
- Wi-Fi como medio de acceso.
- IPv4 para direccionamiento local.
- MQTT como protocolo principal de intercambio de telemetría.

#### Capa de integración
- Gateway local.
- Servidor o broker MQTT.
- Plataforma IoT local o en Internet.

#### Capa de aplicación
- Dashboard web.
- Usuario final o técnico de monitoreo.

### 4.3 Diagrama lógico del ecosistema

A nivel lógico, la arquitectura propuesta es la siguiente:

```text
Nodo 1 (ESP32) ----
                    \
Nodo 2 (ESP32) ------> Gateway / Router ---> Broker MQTT / Plataforma ---> Usuario final / Dashboard
                    /
Nodo 3 (ESP32) ----
```

Esta representación responde a la aclaración hecha por el profesor: no se propone un único sensor, sino una **red de nodos** integrados dentro de un ecosistema IoT completo.

---

## 5. Protocolos investigados y selección tecnológica

### 5.1 Protocolos relevantes para el sistema

Durante el análisis del componente de conectividad se consideraron los siguientes protocolos y niveles:

- **Wi-Fi (IEEE 802.11)**: acceso inalámbrico de cada nodo al gateway [5].
- **IPv4**: direccionamiento y comunicación entre dispositivos dentro de la red local.
- **ICMP**: validación de conectividad mediante pruebas de ping.
- **HTTP**: verificación de acceso a servicios de aplicación en el servidor durante la simulación.
- **MQTT**: protocolo de mensajería ligero para telemetría IoT [3], [6].

Adicionalmente, en el prototipo real siguen existiendo buses locales como I2C, UART y ADC para la interacción entre el ESP32 y los sensores, pero esos protocolos pertenecen a la capa interna del dispositivo y no al componente de conectividad de esta entrega.

### 5.2 Justificación del uso de MQTT

MQTT fue incorporado explícitamente en la propuesta porque el enunciado lo exige y porque es adecuado para una red de monitoreo ambiental. Según la especificación oficial, MQTT define una arquitectura cliente-servidor sobre una conexión de transporte ordenada y bidireccional [6]. En aplicaciones IoT, esto suele implementarse mediante el modelo **publisher / broker / subscriber**, ampliamente usado para telemetría ambiental [3].

MQTT es apropiado en este proyecto por las siguientes razones:

- reduce la complejidad de intercambio de datos entre múltiples nodos y una plataforma central;
- desacopla los nodos emisores del usuario o dashboard receptor;
- permite escalar de un único prototipo a una red de varios nodos;
- es un protocolo ampliamente adoptado en aplicaciones de monitoreo remoto [3].

### 5.3 Implementación conceptual de MQTT en el sistema

En la arquitectura propuesta, cada ESP32 funcionaría como **publisher**, publicando periódicamente las variables medidas y el estado clasificado del ambiente. Un broker MQTT recibiría los mensajes y los pondría a disposición de los clientes suscritos.

Ejemplo de tópicos propuestos:

- `sabana/aire/nodo1/pm25`
- `sabana/aire/nodo1/estado`
- `sabana/aire/nodo2/pm25`
- `sabana/aire/nodo2/estado`
- `sabana/aire/nodo3/pm25`
- `sabana/aire/nodo3/estado`

Ejemplo de mensaje consolidado en formato JSON:

```json
{
  "node_id": "nodo1",
  "pm25": 18,
  "temp": 23.6,
  "hum": 61.2,
  "estado": "Precaucion"
}
```

Este mecanismo es coherente con la estructura de monitoreo ambiental basada en MQTT reportada en la literatura [3].

---

## 6. Validación en Cisco Packet Tracer

### 6.1 Alcance de la simulación

La simulación en Cisco Packet Tracer se utilizó para validar la **arquitectura de conectividad**, no para ejecutar literalmente el prototipo físico sobre ESP32. Esta diferencia es importante.

En la simulación:

- las **tablets** representan conceptualmente los nodos IoT;
- el **router inalámbrico** representa el gateway local;
- el **servidor** representa la plataforma de recepción y exposición de datos;
- el **acceso web** representa el punto de consumo de información por parte del usuario.

Por tanto, la simulación verifica:

- asociación de múltiples nodos a la red Wi-Fi;
- direccionamiento IP;
- comunicación con el gateway;
- acceso al servidor;
- flujo básico de datos en la red.

No verifica directamente:

- la lectura real de sensores;
- la ejecución del firmware del ESP32;
- la publicación real MQTT dentro de Packet Tracer.

### 6.2 Topología implementada

Se implementó una topología con:

- 3 nodos inalámbricos simulados;
- 1 router inalámbrico como gateway;
- 1 servidor central.


![Topología de la red simulada](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/topologia.png?raw=true)

Esta topología sí cumple con la aclaración posterior del profesor, ya que representa una **red de múltiples nodos** y no un único nodo aislado.

### 6.3 Parámetros de configuración

La red local se configuró con los siguientes valores:

- SSID: `SabanaAir`
- Seguridad: `WPA2-PSK`
- Clave: `IofT2026`
- Gateway: `192.168.10.1`
- Servidor: `192.168.10.2`
- Nodos por DHCP: `192.168.10.100`, `192.168.10.102`, `192.168.10.103`



![Configuración del router](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/Router_configuration.png?raw=true)

![Configuración de un nodo inalámbrico](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/tablet_configuration.png?raw=true)



![Configuración del servidor](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/Server_configuration.png?raw=true)

### 6.4 Pruebas realizadas

#### 6.4.1 Asociación de nodos a la red inalámbrica

Se configuraron tres tablets para conectarse al SSID `SabanaAir` con autenticación WPA2-PSK. Cada una recibió una dirección IP mediante DHCP, evidenciando que los nodos lograron integrarse correctamente a la red local.

#### 6.4.2 Prueba de conectividad ICMP

Se ejecutaron pruebas de ping desde los nodos hacia el servidor (`192.168.10.2`), obteniendo respuesta exitosa sin pérdida de paquetes. Esto confirmó la conectividad IP entre los nodos y el servidor a través del gateway.



![Prueba de ping exitosa](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/ping.png?raw=true)

#### 6.4.3 Prueba de acceso a servicio HTTP

Se accedió desde los nodos al servidor mediante navegador web, usando la dirección `http://192.168.10.2`. La carga correcta de la página validó la conectividad a nivel de aplicación.


![Acceso HTTP desde un nodo al servidor](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/Conexcion_tablet_servidor.png?raw=true) 

### 6.5 Simulación del flujo de paquetes

Para complementar la validación, se utilizó el modo **Simulation** de Cisco Packet Tracer, el cual permite visualizar la propagación de paquetes en la red y entender el comportamiento interno del intercambio de datos. Cisco describe Packet Tracer como una herramienta de simulación y visualización de redes, y señala que su modo de simulación permite observar la transferencia de datos y la propagación de tráfico a través de la red [4].

En esta práctica, el modo de simulación se utilizó para observar el intercambio entre nodos, router y servidor durante las pruebas de conectividad. Se identificó que algunos eventos visuales del simulador muestran descartes o marcas de paquete fallido al retorno del tráfico, pero esto no se interpretó como una falla real debido a que:

- el ping presentó 0 % de pérdida;
- el servidor respondió correctamente;
- el acceso HTTP fue exitoso;
- los nodos mantuvieron conectividad estable.

En consecuencia, esos eventos se interpretan como parte de la representación simplificada del simulador y no como una falla funcional de la arquitectura.



[![Ver simulación del flujo de paquetes](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/topologia.png?raw=true)](https://drive.google.com/file/d/1dcKcvRoDjxlwjxayUZa3txI98DyMgN0J/view?usp=sharing)


### 6.6 Dificultades encontradas y solución

Durante el proceso se identificaron varias dificultades, que fueron resueltas progresivamente:

1. **Topología inicial con un solo nodo**.  
   La aclaración posterior del profesor obligó a ampliar la solución para representar una red distribuida. Esto se resolvió agregando dos nodos adicionales y reformulando la arquitectura como WSN.

2. **Desajuste inicial de direccionamiento**.  
   En una etapa temprana, el router operaba en una red distinta a la esperada. El problema se resolvió corrigiendo la configuración del gateway a la red `192.168.10.0/24` y renovando la asignación DHCP de los nodos.

3. **Selección inicial de un dispositivo cliente inadecuado**.  
   Se intentó usar una laptop que no disponía de la interfaz inalámbrica adecuada. Para simplificar la simulación y garantizar conectividad, se reemplazó por dispositivos tipo tablet.

4. **Ausencia de broker MQTT nativo en la versión usada de Packet Tracer**.  
   Esto impidió una implementación MQTT funcional dentro del simulador. La solución adoptada fue validar la red y documentar MQTT como parte del diseño conceptual y de la continuidad hacia el sistema real.

### 6.7 Resultado de la validación

La validación en Cisco Packet Tracer demostró que la arquitectura propuesta soporta:

- múltiples nodos conectados de manera inalámbrica;
- comunicación de los nodos con un gateway;
- interacción con un servidor central;
- visualización del flujo de paquetes y del acceso a servicios.

Con esto se cumple la parte de la actividad relacionada con la **validación del componente de conectividad**.

---

## 7. Cómo se integra esta conectividad con el sistema real en ESP32

### 7.1 Aclaración fundamental

La simulación en Packet Tracer no es una ejecución directa del firmware del ESP32. El valor de la simulación es que permite validar la **arquitectura de red** que luego debe ser implementada en el sistema real.

En el proyecto real, cada nodo estaría compuesto por:

- ESP32;
- sensores de calidad del aire y variables ambientales;
- lógica local de procesamiento;
- visualización local y alertas.

A ese nodo se le agregaría conectividad Wi-Fi y publicación MQTT.

### 7.2 Correspondencia entre simulación y sistema real

| Elemento en Packet Tracer | Elemento real en el proyecto |
|---|---|
| Tablet PC0, PC1, PC2 | Nodos de monitoreo con ESP32 |
| WRT300N | Gateway / punto de acceso |
| Server0 | Broker MQTT, plataforma o servidor de datos |
| Navegador web | Dashboard o cliente de visualización |

### 7.3 Implementación futura en el ESP32

La documentación oficial de Espressif indica que el ESP32 soporta modo estación, modo punto de acceso y coexistencia estación/AP, además de autenticación WPA/WPA2/WPA3 [5]. Esto hace viable su integración a la arquitectura propuesta.

Además, la literatura reciente reporta implementaciones de conectividad y adquisición ambiental sobre ESP32, confirmando su pertinencia como plataforma de bajo costo para monitoreo distribuido [1], [2].

El flujo esperado de implementación en el nodo real es el siguiente:

1. iniciar el ESP32;
2. conectarse a la red Wi-Fi del gateway;
3. conectarse al broker MQTT;
4. leer sensores y procesar localmente los datos;
5. publicar el resultado clasificado;
6. mantener alerta local y trazabilidad remota.

Ejemplo conceptual mínimo:

```cpp
WiFi.begin("SabanaAir", "IofT2026");

while (WiFi.status() != WL_CONNECTED) {
  delay(500);
}

client.connect("nodo1");
client.publish("sabana/aire/nodo1/estado", "Precaucion");
```

### 7.4 Extensión hacia una plataforma IoT en Internet

La arquitectura completa no se detiene en la red local. Una versión extendida del sistema puede conectar el gateway local con una plataforma IoT accesible por Internet. Esto permitiría:

- almacenar históricos;
- consultar múltiples zonas desde un dashboard;
- escalar el número de nodos;
- generar análisis comparativos por ubicación.

Por esta razón, aunque la validación se haya realizado en una red local simulada, el diseño contempla una capa superior de plataforma y usuario final, tal como exigió la aclaración docente.

---

## 8. Colaboración del equipo

La actividad fue desarrollada por dos integrantes, con distribución de responsabilidades complementarias.

### 8.1 Roles

- **Daniel Felipe Pallares Klein**: organización de la documentación, revisión de la arquitectura de conectividad, consolidación de la wiki.
- **Juan Sebastián Ulloa Mejía**: construcción y validación de la topología en Cisco Packet Tracer, pruebas de conectividad y recolección de evidencias visuales.

### 8.2 Coordinación

El equipo realizó sesiones de revisión para:

- alinear la simulación con las aclaraciones del profesor;
- ajustar la propuesta para representar una red de nodos y un ecosistema IoT completo;
- verificar que la documentación respondiera a la rúbrica y al enunciado.

---

## 9. Conclusiones

Esta entrega permitió transformar un prototipo local basado en ESP32 en una propuesta de conectividad IoT mucho más completa y escalable. A partir de la aclaración docente y de la rúbrica, la solución fue reformulada como una **red de nodos de calidad del aire**, conectados mediante una infraestructura inalámbrica con gateway, servidor y usuario final.

La simulación en Cisco Packet Tracer validó satisfactoriamente:

- la asociación de múltiples nodos a una red Wi-Fi;
- la comunicación entre nodos, gateway y servidor;
- el acceso a servicios de aplicación;
- la viabilidad del flujo de datos dentro de la red.

Aunque la publicación MQTT no fue ejecutada directamente en Packet Tracer, sí fue incorporada de forma explícita en el diseño y en la estrategia de implementación futura sobre ESP32.
---

## 10. Referencias

[1] V. Barral Vales et al., “Fine Time Measurement for the Internet of Things: A Practical Approach Using ESP32,” IEEE Internet of Things Journal, vol. 9, no. 19, pp. 18305–18316, 2022. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/09733026.pdf)

[2] E. Gupta et al., “ESP32-Based Dual-Connectivity Data Logger for Continuous Environmental Monitoring for AI Applications,” 2025. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/67915d7c-514c-47a9-ab4a-4aaa68f28fcb.pdf)

[3] R. K. Kodali y B. Sarjerao, “MQTT based Air Quality Monitoring,” 2017. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/MQTT-based-air-quality-monitoring.pdf)

[4] Cisco, *Cisco Packet Tracer Data Sheet*. Cisco Networking Academy. [En línea]. Disponible en: https://www.cisco.com/c/dam/en_us/training-events/netacad/course_catalog/docs/Cisco_PacketTracer_DS.pdf

[5] Espressif Systems, “ESP32 Wi-Fi Driver Overview,” *ESP-IDF Programming Guide*. [En línea]. Disponible en: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/wifi.html

[6] A. Banks y R. Gupta, *MQTT Version 3.1.1*. OASIS Standard, 2014. [En línea]. Disponible en: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html
