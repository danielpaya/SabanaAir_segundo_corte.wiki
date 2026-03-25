# Diseño y Validación del Componente de Conectividad IoT para Monitoreo de Calidad del Aire en Sabana Centro

## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  

---

## 1. Introducción

El monitoreo de la calidad del aire es un componente clave en la gestión ambiental y la prevención de riesgos para la salud pública. En regiones como Sabana Centro, la presencia de actividades agropecuarias, industriales y de transporte genera la necesidad de contar con sistemas de medición accesibles y distribuidos.

El proyecto desarrollado consiste en un sistema IoT de bajo costo basado en un microcontrolador ESP32, sensores ambientales y mecanismos de alerta local. El sistema mide variables como material particulado (PM), concentración estimada de amoníaco (NH₃), temperatura, humedad y presión atmosférica, procesando los datos localmente para generar una clasificación del estado del aire.

Para esta actividad, se diseñó y validó el componente de conectividad del sistema, extendiendo el prototipo hacia una arquitectura IoT conectada mediante red inalámbrica y protocolo MQTT.

---

## 2. Proceso identificado y necesidad de conectividad IoT

El proceso identificado corresponde al monitoreo distribuido de calidad del aire mediante nodos sensores autónomos.

En el sistema original, el ESP32:

- adquiere datos de sensores ambientales,
- aplica filtrado y normalización,
- ejecuta un modelo de clasificación multivariable,
- genera alertas locales mediante LCD, LED RGB y buzzer.

Sin embargo, la incorporación de conectividad IoT permite:

- supervisión remota en tiempo real,
- integración de múltiples nodos en una red,
- almacenamiento de datos históricos,
- análisis comparativo entre ubicaciones,
- escalabilidad hacia sistemas de monitoreo regional.

De esta forma, el sistema evoluciona de un dispositivo aislado a un nodo dentro de una red IoT distribuida.

---

## 3. Diseño de la conectividad

### 3.1 Tipo de red

Se seleccionó una arquitectura basada en red Wi-Fi debido a:

- soporte nativo en el ESP32,
- facilidad de implementación en entornos urbanos y académicos,
- compatibilidad con redes IP,
- bajo costo de despliegue.

La topología propuesta incluye:

- nodo IoT (ESP32),
- red inalámbrica (Wi-Fi),
- router/gateway,
- servidor central,
- cliente de monitoreo.

---

### 3.2 Ecosistema IoT

El sistema se estructura en las siguientes capas:

#### Capa de percepción
- Sensores SEN0177 (PM)
- Sensor MQ-135 (NH₃)
- Sensor BME280 (temperatura, humedad, presión)

#### Capa de procesamiento (Edge)
- ESP32
- Filtrado de señales
- Clasificación multivariable

#### Capa de conectividad
- Red Wi-Fi
- Protocolo IP
- Protocolo MQTT

#### Capa de plataforma
- Broker MQTT (conceptual)
- Servidor de monitoreo

#### Capa de aplicación
- Usuario final
- Técnico de calibración

---

## 4. Protocolos de comunicación

Se analizaron los siguientes protocolos relevantes:

### 4.1 Wi-Fi

Wi-Fi permite la conexión del nodo IoT a la red local, proporcionando conectividad IP y acceso a servicios de red.

### 4.2 MQTT

MQTT (Message Queuing Telemetry Transport) es un protocolo ligero basado en el modelo publish/subscribe, diseñado para aplicaciones IoT con recursos limitados [1].

Sus principales ventajas incluyen:

- bajo consumo de ancho de banda,
- bajo overhead,
- desacoplamiento entre emisores y receptores,
- escalabilidad en redes de sensores,
- eficiencia en transmisión de telemetría.

En este sistema, el ESP32 actuaría como publisher, enviando datos al broker MQTT, mientras que los clientes se suscriben a los tópicos correspondientes.

---

## 5. Implementación conceptual de MQTT

Se definieron los siguientes tópicos:

- sabana/aire/nodo1/pm25  
- sabana/aire/nodo1/nh3  
- sabana/aire/nodo1/temperatura  
- sabana/aire/nodo1/estado  

Alternativamente, se propone un modelo basado en JSON:

```json
{
  "pm25": 18,
  "nh3": 7.3,
  "temp": 23.6,
  "estado": "Precaucion"
}
```

Este esquema permite transmitir múltiples variables en un solo mensaje.

---

## 6. Validación en Cisco Packet Tracer
### 6.1 Objetivo

Validar la conectividad entre el nodo IoT, la red inalámbrica y el servidor.

### 6.2 Topología simulada

La simulación incluyó:

Wireless Router (WRT300N)
Server (servidor central)
Tablet (nodo IoT simulado)

### 6.3 Configuración
SSID: SabanaAir
Seguridad: WPA2-PSK
Contraseña: IofT2026
Red: 192.168.10.0/24
Gateway: 192.168.10.1
Servidor: 192.168.10.2

### 6.4 Pruebas realizadas
Conectividad Wi-Fi

La tablet se conectó exitosamente a la red inalámbrica.

Asignación de IP

Se verificó asignación de IP mediante DHCP.

Ping

Se comprobó conectividad mediante:

ping 192.168.10.2

Resultado: comunicación exitosa.

Acceso a servicios

Se accedió al servidor mediante navegador web:

http://192.168.10.2

Resultado: acceso exitoso al servicio HTTP.

### 6.5 Limitaciones

La versión de Cisco Packet Tracer utilizada no incluye un broker MQTT nativo.

Por esta razón:

MQTT se implementa a nivel conceptual,
la validación se centra en la conectividad de red,
se simula el flujo de datos mediante servicios disponibles.

---

## 7. Resultados

La simulación demuestra que:

el nodo IoT puede conectarse a la red Wi-Fi,
obtiene direccionamiento IP correctamente,
puede comunicarse con el servidor,
puede acceder a servicios de aplicación.

Esto valida la arquitectura de conectividad propuesta.

---

## 8. Conclusiones

El diseño de conectividad IoT propuesto es funcional y escalable. La integración de Wi-Fi y MQTT permite extender el prototipo hacia una red distribuida de monitoreo ambiental.

Aunque la simulación no replica completamente el hardware real ni ejecuta el código del ESP32, sí valida la viabilidad de la arquitectura de comunicación.

El sistema puede evolucionar hacia una implementación real con transmisión de datos en tiempo real mediante MQTT.

---

## 9. Referencias

[1] A. Banks and R. Gupta, "MQTT Version 3.1.1," OASIS Standard, 2014.

[2] N. Naik, "Choice of effective messaging protocols for IoT systems: MQTT, CoAP, AMQP and HTTP," in IEEE International Systems Engineering Symposium, 2017.

[3] IEEE, "IEEE Standard for Information Technology—Telecommunications and information exchange between systems Local and metropolitan area networks," IEEE 802.11, 2016.

[4] Cisco Networking Academy, "Packet Tracer Documentation," Cisco Systems, 2023.

[5] D. Minoli, Building the Internet of Things with IPv6 and MIPv6, Wiley, 2013.