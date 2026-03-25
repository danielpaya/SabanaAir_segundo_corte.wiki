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