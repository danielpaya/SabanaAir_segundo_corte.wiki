# Diseño y Validación del Componente de Conectividad IoT para la Red de Monitoreo de Calidad del Aire en Sabana Centro

## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  
Docente: Juan Manuel Aranda López King  
Fecha: Marzo 2026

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

Por tanto, esta entrega **no reemplaza** la wiki del prototipo físico previamente desarrollado. La wiki anterior documenta el sistema embebido autónomo; la presente wiki documenta la **extensión del sistema hacia un ecosistema IoT conectado**, incorporando de manera explícita criterios de diseño de ingeniería, arquitectura de hardware y software, modelado UML, topología de red, documentación modular y validación frente a requisitos mínimos.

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

La conectividad IoT aporta valor al proceso porque permite:

- desplegar varios nodos de monitoreo en distintos puntos;
- recolectar datos de forma distribuida;
- centralizar la información en un servidor o plataforma IoT;
- escalar el sistema más allá de un único prototipo;
- habilitar un usuario final o dashboard para visualización remota;
- mantener trazabilidad histórica para análisis comparativos;
- facilitar mantenimiento, diagnóstico y expansión futura.

Así, el sistema deja de ser solo un dispositivo embebido local y pasa a formar parte de un ecosistema IoT completo.

---

## 4. Alcance, requerimientos y restricciones de diseño

### 4.1 Alcance de esta entrega

Esta entrega incluye:

- diseño de la arquitectura de conectividad para múltiples nodos basados en ESP32;
- selección del tipo de red y protocolos principales;
- incorporación explícita de MQTT en el diseño;
- validación de la arquitectura de red mediante Cisco Packet Tracer;
- definición de la relación entre la simulación y el sistema real.

### 4.2 Fuera de alcance

Esta entrega no incluye:

- ejecución real del firmware del ESP32 dentro de Packet Tracer;
- medición física real de sensores durante la simulación;
- despliegue real de un broker MQTT productivo en la nube;
- validación metrológica del sistema de calidad del aire;
- desarrollo completo de dashboard web o aplicación móvil.

### 4.3 Requerimientos funcionales de conectividad

- **RC-01:** permitir la conexión de múltiples nodos a una red inalámbrica local.
- **RC-02:** asignar direccionamiento IP válido a cada nodo.
- **RC-03:** permitir comunicación entre nodos, gateway y servidor central.
- **RC-04:** soportar el intercambio futuro de telemetría mediante MQTT.
- **RC-05:** permitir acceso a una capa de aplicación o visualización desde el servidor.
- **RC-06:** mantener la compatibilidad con el procesamiento local ya implementado en el ESP32.

### 4.4 Requerimientos no funcionales

- **RNC-01:** bajo costo y facilidad de replicación.
- **RNC-02:** simplicidad de implementación en entorno académico.
- **RNC-03:** escalabilidad a varios nodos.
- **RNC-04:** integración natural con ESP32.
- **RNC-05:** seguridad básica de acceso inalámbrico.
- **RNC-06:** modularidad para futuras extensiones hacia Internet o plataforma cloud.

### 4.5 Restricciones de diseño identificadas

#### Técnicas
- Uso del **ESP32** como nodo real del sistema.
- Integración con sensores ya definidos en el proyecto base.
- Persistencia del procesamiento local en el microcontrolador.
- Validación de conectividad en **Cisco Packet Tracer**, herramienta que no ejecuta directamente el firmware real del ESP32 ni emula de forma completa un broker MQTT productivo.

#### Económicas
- Solución orientada a prototipo académico de **bajo costo**.
- Aprovechamiento de Wi-Fi integrado en el ESP32 para evitar hardware adicional de radio.

#### Operativas
- Necesidad de una arquitectura sencilla de desplegar en laboratorio.
- Necesidad de representar conceptualmente el ecosistema IoT aunque algunos componentes no se ejecuten exactamente como en el sistema real.

#### De seguridad
- Protección básica de la red inalámbrica mediante **WPA2-PSK**.
- Aislamiento inicial en una red local privada.

#### De escalabilidad
- El sistema debe poder crecer desde un nodo autónomo hasta varios nodos distribuidos.
- La estructura de tópicos y capas debe permitir incorporar más sensores, nodos y consumidores de datos.

---

## 5. Criterios de diseño de ingeniería adoptados

Para responder a la rúbrica y al problema planteado, se definieron los siguientes criterios de diseño:

1. **Pertinencia con el caso real:** la conectividad debía responder al problema real de monitoreo ambiental distribuido en Sabana Centro.
2. **Compatibilidad con el prototipo base:** la solución debía integrarse con el ESP32 sin reemplazar la lógica local ya implementada.
3. **Bajo costo:** se priorizó una tecnología soportada nativamente por el ESP32.
4. **Simplicidad de validación:** la arquitectura debía poder representarse y probarse en Packet Tracer.
5. **Escalabilidad:** el diseño debía permitir pasar de un prototipo único a una red de nodos.
6. **Desacoplamiento funcional:** la captura y clasificación local debían mantenerse separadas de la capa de transporte y de la capa de aplicación.
7. **Seguridad básica:** el acceso inalámbrico debía protegerse con autenticación WPA2-PSK.
8. **Preparación para plataforma IoT:** la arquitectura debía contemplar gateway, broker, servidor y consumidor final.

### 5.1 Matriz resumida de decisión de diseño

| Criterio | Decisión tomada | Justificación |
|---|---|---|
| Medio de acceso | Wi-Fi | El ESP32 lo soporta de forma nativa; bajo costo; integración rápida [1] |
| Modelo de mensajería | MQTT | Protocolo ligero, desacoplado y ampliamente usado en telemetría IoT [3] |
| Red local de laboratorio | IPv4 privada | Facilita configuración y validación en simulación |
| Seguridad básica | WPA2-PSK | Protección mínima razonable para prototipo académico |
| Arquitectura | nodos + gateway + servidor/broker + dashboard | Representa de forma clara las partes vitales de un ecosistema IoT |
| Lógica en el borde | procesamiento local en ESP32 | Reduce dependencia de red y preserva la esencia del proyecto base |

---

## 6. Diseño general de la solución de conectividad

### 6.1 Enfoque de red

Se seleccionó una arquitectura basada en **Wi-Fi** para la conexión de los nodos, debido a que:

- el ESP32 soporta conectividad Wi-Fi de forma nativa [1];
- permite una implementación de bajo costo y rápida integración;
- facilita la validación en entorno de laboratorio mediante Cisco Packet Tracer;
- es adecuada para un prototipo académico con enfoque de expansión futura.

La propuesta conceptual integra los siguientes componentes:

- **Nodos sensores**: cada nodo representa un dispositivo de captura ambiental basado en ESP32;
- **Gateway**: router inalámbrico que concentra el tráfico de los nodos;
- **Servidor / plataforma IoT**: punto central donde se reciben, organizan y exponen los datos;
- **Broker MQTT**: componente lógico de mensajería para telemetría;
- **Conectividad a Internet**: enlace futuro desde el gateway hacia una plataforma o broker accesible remotamente;
- **Usuario final / dashboard**: interfaz de visualización y consulta de la información.

### 6.2 Ecosistema IoT propuesto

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

### 6.3 Diagrama lógico del ecosistema

A nivel lógico, la arquitectura propuesta es la siguiente:

```text
Nodo 1 (ESP32) ----
                    \
Nodo 2 (ESP32) ------> Gateway / Router ---> Broker MQTT / Plataforma ---> Usuario final / Dashboard
                    /
Nodo 3 (ESP32) ----
```

### 6.4 Topología de red propuesta

Desde la perspectiva de conectividad, la topología es tipo **estrella**, donde:

- cada nodo ESP32 se asocia al punto de acceso inalámbrico;
- el gateway concentra el tráfico de la WLAN;
- el servidor central recibe el tráfico IP de los nodos;
- sobre esa red IP se monta de forma conceptual el intercambio MQTT.

Esta topología es coherente con un despliegue de laboratorio y con una etapa temprana de validación del ecosistema IoT.

---

## 7. Arquitectura de hardware y software

### 7.1 Diagrama de bloques de arquitectura integrada

El componente de conectividad se integra al proyecto base de la siguiente manera:

```text
[Sensores ambientales]
        |
        v
[ESP32: adquisición + preprocesamiento + clasificación local]
        |
        | Wi-Fi / IPv4 / MQTT
        v
[Gateway / Punto de acceso]
        |
        v
[Broker MQTT / Servidor / Plataforma IoT]
        |
        +----> [Dashboard web]
        +----> [Usuario final / técnico]
```

### 7.2 Correspondencia entre arquitectura física y lógica

| Capa | Elemento real | Función |
|---|---|---|
| Percepción | Sensores + ESP32 | Medición y procesamiento local |
| Conectividad | Wi-Fi + IPv4 | Transporte de datos en red local |
| Integración | Gateway + servidor/broker | Concentración, recepción y organización de datos |
| Aplicación | Dashboard / navegador / cliente | Visualización y consulta |

### 7.3 Relación con la arquitectura del primer proyecto

La arquitectura interna del prototipo físico previamente documentado sigue siendo válida y complementaria para esta entrega, en particular en lo referente a:

- diagrama de bloques del sistema embebido;
- módulos de adquisición, preprocesamiento, clasificación y alertas;
- diagramas UML del comportamiento interno del ESP32;
- documentación modular del hardware y software;
- restricciones técnicas del nodo local.

En esta wiki se toma esa base y se añade explícitamente la **capa de conectividad IoT**, de modo que el nuevo diseño no reemplaza el funcionamiento interno del nodo sino que lo extiende hacia una arquitectura distribuida.

---

## 8. Protocolos investigados y selección tecnológica

### 8.1 Protocolos relevantes para el sistema

Durante el análisis del componente de conectividad se consideraron los siguientes protocolos y niveles:

- **Wi-Fi (IEEE 802.11)**: acceso inalámbrico de cada nodo al gateway.
- **IPv4**: direccionamiento y comunicación entre dispositivos dentro de la red local.
- **ICMP**: validación de conectividad mediante pruebas de ping.
- **HTTP**: verificación de acceso a servicios de aplicación en el servidor durante la simulación.
- **MQTT**: protocolo de mensajería ligero para telemetría IoT [3].

Adicionalmente, en el prototipo real siguen existiendo buses locales como I2C, UART y ADC para la interacción entre el ESP32 y los sensores, pero esos protocolos pertenecen a la capa interna del dispositivo y no al componente de conectividad de esta entrega.

### 8.2 Justificación del uso de MQTT

Según la especificación oficial, MQTT define una arquitectura cliente-servidor sobre una conexión de transporte ordenada y bidireccional. En aplicaciones IoT, esto suele implementarse mediante el modelo **publisher / broker / subscriber**, ampliamente usado para telemetría ambiental [3].

MQTT es apropiado en este proyecto por las siguientes razones:

- reduce la complejidad de intercambio de datos entre múltiples nodos y una plataforma central;
- desacopla los nodos emisores del usuario o dashboard receptor;
- permite escalar de un único prototipo a una red de varios nodos;
- es un protocolo ampliamente adoptado en aplicaciones de monitoreo remoto [3];
- se ajusta a dispositivos embebidos con recursos limitados como ESP32 [1], [2].

### 8.3 Implementación conceptual de MQTT en el sistema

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

### 8.4 Consideraciones de implementación futura de MQTT

Aunque Packet Tracer no se utilizó para ejecutar una sesión MQTT productiva completa, el diseño contempla explícitamente:

- conexión del nodo al broker mediante cliente MQTT;
- publicación periódica o por evento;
- separación de tópicos por nodo y variable;
- posibilidad de suscripción por dashboard, técnico o servicio analítico;
- compatibilidad futura con almacenamiento histórico o integración cloud.

---

## 9. Desarrollo modular del nodo con conectividad

La rúbrica exige claridad en la documentación de los módulos de software. A continuación se resume cómo se articula la conectividad con los módulos ya existentes del ESP32.

### 9.1 Módulos de software involucrados

| Módulo | Responsabilidad | Entradas | Salidas |
|---|---|---|---|
| M1 — Adquisición | Leer sensores ambientales | MQ-135, BME280, sensor PM | Variables crudas |
| M2 — Preprocesamiento | Filtrar, normalizar y estabilizar lecturas | Variables crudas | Variables limpias |
| M3 — Clasificación | Determinar estado ambiental | Variables limpias | Estado clasificado |
| M4 — UI local | Mostrar datos y estado | Variables y estado | LCD / visualización local |
| M5 — Alarmas | Activar alerta local | Estado clasificado | buzzer / LED |
| M6 — Conectividad Wi-Fi | Asociar el ESP32 a la red | SSID, clave | enlace de red activo |
| M7 — Cliente MQTT | Conectarse al broker y publicar telemetría | variables y estado | mensajes MQTT |
| M8 — Trazabilidad / depuración | Registrar eventos y fallos | eventos internos | salida serial o logs |

### 9.2 Flujo funcional entre módulos

```text
Sensores -> Adquisición -> Preprocesamiento -> Clasificación -> {UI local, Alarmas, Cliente MQTT}
                                                 |
                                                 +-> Trazabilidad / depuración
```

### 9.3 Documentación mínima del código de conectividad

A nivel conceptual, la lógica de conectividad del firmware real se divide en dos bloques:

#### a) Conexión a Wi-Fi
Responsabilidad:
- autenticarse frente al punto de acceso;
- esperar hasta obtener enlace y dirección IP;
- permitir reintentos en caso de desconexión.

Ejemplo conceptual mínimo:

```cpp
WiFi.begin("SabanaAir", "IofT2026");

while (WiFi.status() != WL_CONNECTED) {
  delay(500);
}
```

#### b) Publicación MQTT
Responsabilidad:
- conectarse a un broker MQTT;
- publicar periódicamente el estado y variables del nodo;
- mantener desacoplo entre productor y consumidor.

Ejemplo conceptual mínimo:

```cpp
client.connect("nodo1");
client.publish("sabana/aire/nodo1/estado", "Precaucion");
```

Estos fragmentos no representan el firmware completo, pero sí muestran la lógica mínima del módulo de conectividad que debe integrarse con los módulos internos del proyecto base.

---

## 10. Modelado UML aplicado al componente de conectividad

Con base en la arquitectura del primer proyecto y en la extensión IoT de esta entrega, se incorporan los siguientes diagramas UML a nivel conceptual.

### 10.1 Diagrama de casos de uso del sistema conectado

**Actores identificados:**
- **Nodo ESP32**
- **Gateway / red local**
- **Servidor / broker MQTT**
- **Usuario final**
- **Técnico de monitoreo**

**Casos de uso principales:**
- medir variables ambientales;
- clasificar estado localmente;
- conectarse a la red Wi-Fi;
- publicar telemetría al broker;
- consultar estado desde dashboard;
- monitorear múltiples nodos;
- realizar pruebas de conectividad y mantenimiento.

### 10.2 Diagrama de componentes conceptual

```text
[Sensores] --> [ESP32]
[ESP32] --> [Módulo Wi-Fi]
[ESP32] --> [Cliente MQTT]
[Módulo Wi-Fi] --> [Gateway]
[Cliente MQTT] --> [Broker MQTT / Servidor]
[Broker MQTT / Servidor] --> [Dashboard]
[Broker MQTT / Servidor] --> [Usuario/Técnico]
```

### 10.3 Diagrama de secuencia del flujo de telemetría

```text
Sensor -> ESP32: entregar mediciones
ESP32 -> ESP32: filtrar y clasificar
ESP32 -> Gateway: asociarse por Wi-Fi
ESP32 -> Broker MQTT: publicar estado/variables
Broker MQTT -> Dashboard: entregar mensaje suscrito
Dashboard -> Usuario: visualizar estado ambiental
```

Estos diagramas conceptuales complementan los diagramas UML ya desarrollados para el comportamiento interno del nodo en el proyecto base y permiten representar también la interacción del sistema con el ecosistema IoT completo.

---

## 11. Validación en Cisco Packet Tracer

### 11.1 Alcance de la simulación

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

Aun así, sí permite validar que la **infraestructura de red propuesta** es coherente y funcional como base para la futura implementación del módulo MQTT sobre ESP32.

### 11.2 Topología implementada

Se implementó una topología con:

- 3 nodos inalámbricos simulados;
- 1 router inalámbrico como gateway;
- 1 servidor central.


![Topología de la red simulada](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/topologia.png?raw=true)


### 11.3 Parámetros de configuración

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

### 11.4 Pruebas realizadas

#### 11.4.1 Asociación de nodos a la red inalámbrica

Se configuraron tres tablets para conectarse al SSID `SabanaAir` con autenticación WPA2-PSK. Cada una recibió una dirección IP mediante DHCP, evidenciando que los nodos lograron integrarse correctamente a la red local.

#### 11.4.2 Prueba de conectividad ICMP

Se ejecutaron pruebas de ping desde los nodos hacia el servidor (`192.168.10.2`), obteniendo respuesta exitosa sin pérdida de paquetes. Esto confirmó la conectividad IP entre los nodos y el servidor a través del gateway.

![Prueba de ping exitosa](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/ping.png?raw=true)

#### 11.4.3 Prueba de acceso a servicio HTTP

Se accedió desde los nodos al servidor mediante navegador web, usando la dirección `http://192.168.10.2`. La carga correcta de la página validó la conectividad a nivel de aplicación.

![Acceso HTTP desde un nodo al servidor](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/Conexcion_tablet_servidor.png?raw=true) 

### 11.5 Simulación del flujo de paquetes

Para complementar la validación, se utilizó el modo **Simulation** de Cisco Packet Tracer, el cual permite visualizar la propagación de paquetes en la red y entender el comportamiento interno del intercambio de datos.

En esta práctica, el modo de simulación se utilizó para observar el intercambio entre nodos, router y servidor durante las pruebas de conectividad. Se identificó que algunos eventos visuales del simulador muestran descartes o marcas de paquete fallido al retorno del tráfico, pero esto no se interpretó como una falla real debido a que:

- el ping presentó 0 % de pérdida;
- el servidor respondió correctamente;
- el acceso HTTP fue exitoso;
- los nodos mantuvieron conectividad estable.

En consecuencia, esos eventos se interpretan como parte de la representación simplificada del simulador y no como una falla funcional de la arquitectura.

[![Ver simulación del flujo de paquetes](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/imagenes/topologia.png?raw=true)](https://drive.google.com/file/d/1dcKcvRoDjxlwjxayUZa3txI98DyMgN0J/view?usp=sharing)

### 11.6 Matriz de validación frente a requisitos

| Requisito | Evidencia en Packet Tracer | Resultado |
|---|---|---|
| RC-01: múltiples nodos en red inalámbrica | tres tablets asociadas al SSID `SabanaAir` | Cumplido |
| RC-02: direccionamiento IP válido | asignación por DHCP a cada nodo | Cumplido |
| RC-03: comunicación con gateway y servidor | ping exitoso al servidor `192.168.10.2` | Cumplido |
| RC-04: soporte futuro para telemetría MQTT | arquitectura incluye broker MQTT y servidor central; red IP funcional como soporte de transporte | Cumplido a nivel de diseño, no ejecutado literalmente en PT |
| RC-05: acceso a servicio de aplicación | prueba HTTP exitosa al servidor | Cumplido |
| RC-06: compatibilidad con ESP32 | la topología representa nodos que en la implementación real serían ESP32 con Wi-Fi | Cumplido conceptualmente |
| RNC-01: bajo costo | uso de Wi-Fi nativo del ESP32 y arquitectura simple | Cumplido |
| RNC-03: escalabilidad | topología estrella replicable a más nodos | Cumplido |
| RNC-05: seguridad básica | protección WPA2-PSK en la WLAN | Cumplido |

### 11.7 Resultado de la validación

La validación en Cisco Packet Tracer demostró que la arquitectura propuesta soporta:

- múltiples nodos conectados de manera inalámbrica;
- comunicación de los nodos con un gateway;
- interacción con un servidor central;
- visualización del flujo de paquetes y del acceso a servicios.

Con esto se cumple la parte de la actividad relacionada con la **validación del componente de conectividad**, dejando explícito que MQTT fue incorporado y justificado en el diseño, mientras que la simulación valida la infraestructura IP/Wi-Fi que haría posible su implementación futura en el sistema real.

---

## 12. Cómo se integra esta conectividad con el sistema real en ESP32

### 12.1 Aclaración fundamental

La simulación en Packet Tracer no es una ejecución directa del firmware del ESP32. El valor de la simulación es que permite validar la **arquitectura de red** que luego debe ser implementada en el sistema real.

En el proyecto real, cada nodo estaría compuesto por:

- ESP32;
- sensores de calidad del aire y variables ambientales;
- lógica local de procesamiento;
- visualización local y alertas.

A ese nodo se le agregaría conectividad Wi-Fi y publicación MQTT.

### 12.2 Correspondencia entre simulación y sistema real

| Elemento en Packet Tracer | Elemento real en el proyecto |
|---|---|
| Tablet PC0, PC1, PC2 | Nodos de monitoreo con ESP32 |
| WRT300N | Gateway / punto de acceso |
| Server0 | Broker MQTT, plataforma o servidor de datos |
| Navegador web | Dashboard o cliente de visualización |

### 12.3 Flujo esperado de implementación en el ESP32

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

### 12.4 Extensión hacia una plataforma IoT en Internet

La arquitectura completa no se detiene en la red local. Una versión extendida del sistema puede conectar el gateway local con una plataforma IoT accesible por Internet. Esto permitiría:

- almacenar históricos;
- consultar múltiples zonas desde un dashboard;
- escalar el número de nodos;
- generar análisis comparativos por ubicación;
- integrar reglas de alerta remota o analítica posterior.

Por esta razón, aunque la validación se haya realizado en una red local simulada, el diseño contempla una capa superior de plataforma y usuario final, tal como exigió la aclaración docente.

---

## 13. Trabajo en equipo, roles y coordinación

### 13.1 Roles asignados

- **Daniel Felipe Pallares Klein**: organización de la documentación, revisión de la arquitectura de conectividad, consolidación de la wiki.
- **Juan Sebastián Ulloa Mejía**: construcción y validación de la topología en Cisco Packet Tracer, pruebas de conectividad y recolección de evidencias visuales.

### 13.2 Coordinación del equipo

El equipo realizó sesiones de revisión para:

- alinear la simulación con las aclaraciones del profesor;
- ajustar la propuesta para representar una red de nodos y un ecosistema IoT completo;
- verificar que la documentación respondiera a la rúbrica y al enunciado.

### 13.3 Evidencia de contribución al rol asignado

La distribución de trabajo permitió que cada integrante contribuyera directamente a un componente esencial de la entrega:

- la **documentación técnica y la argumentación de diseño**;
- la **implementación y validación de la topología de red**;
- la **integración entre la evidencia de simulación y la narrativa de ingeniería**.

Como mejora futura, se recomienda adjuntar formalmente un **acta de reunión** y una breve **coevaluación** del equipo, para fortalecer aún más la evidencia del trabajo colaborativo frente a la rúbrica.

---

## 14. Conclusiones

Esta entrega permitió transformar un prototipo local basado en ESP32 en una propuesta de conectividad IoT más completa, estructurada y escalable. A partir de la aclaración docente y de la rúbrica, la solución fue reformulada como una **red de nodos de calidad del aire**, conectados mediante una infraestructura inalámbrica con gateway, servidor, broker MQTT y usuario final.

La propuesta satisface los elementos centrales exigidos por la actividad porque:

- define un tipo de red coherente con las restricciones del proyecto;
- justifica el uso de protocolos relevantes, especialmente MQTT;
- documenta criterios de diseño, restricciones y requerimientos;
- integra diagrama lógico, topología de red, arquitectura hardware/software y UML conceptual;
- valida en Packet Tracer la infraestructura de conectividad mediante pruebas de asociación, direccionamiento, ping y acceso a servicios.

Aunque la publicación MQTT no fue ejecutada literalmente dentro de Packet Tracer, sí fue incorporada de forma explícita en el diseño y en la estrategia de implementación futura sobre ESP32. En consecuencia, la simulación valida la base de red sobre la cual el componente MQTT puede implementarse posteriormente en el sistema real.

---

## 15. Referencias

[1] V. Barral Vales et al., “Fine Time Measurement for the Internet of Things: A Practical Approach Using ESP32,” *IEEE Internet of Things Journal*, vol. 9, no. 19, pp. 18305–18316, 2022. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/09733026.pdf)

[2] E. Gupta et al., “ESP32-Based Dual-Connectivity Data Logger for Continuous Environmental Monitoring for AI Applications,” 2025. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/67915d7c-514c-47a9-ab4a-4aaa68f28fcb.pdf)

[3] R. K. Kodali y B. Sarjerao, “MQTT based Air Quality Monitoring,” 2017. [En línea]. Disponible en: [Ver documento](https://github.com/danielpaya/SabanaAir_segundo_corte/blob/main/papers/MQTT-based-air-quality-monitoring.pdf)
