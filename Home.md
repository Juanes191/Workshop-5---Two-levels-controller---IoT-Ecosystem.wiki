# Workshop-5---Two-levels-controller---IoT-Ecosystem wiki Por Juan Esteban Villalobos & Juan Sebastian Viracacha!
# 1. Introducción

## Objetivo del Proyecto
El objetivo principal de este proyecto es diseñar e implementar un sistema de monitoreo de temperatura con un controlador de 2 capas utilizando comunicación I2C, integrando el sistema con un ecosistema de Internet de las Cosas (IoT) para permitir el monitoreo remoto y análisis de datos en tiempo real. El sistema será capaz de detectar temperaturas que superen los 30°C, activar un actuador LED como señal de alerta y enviar estos datos a una plataforma de análisis en línea, ThingSpeak, para su visualización y monitoreo continuo. Este proyecto se realizará en colaboración con un equipo de ingeniería de control y automatización dentro de una empresa de tecnología para el hogar inteligente, cuyo objetivo es desarrollar sistemas que optimicen el confort y la seguridad de los usuarios.

## Descripción del Sistema
1. Diseño e Implementación del Controlador de Dos Capas
El sistema está basado en un controlador de dos capas, en el que:

* Capa 1 (Controlador): Esta capa es responsable de recibir los datos del sensor de temperatura, procesarlos y tomar decisiones en función de los valores recibidos. El controlador activará un LED cuando la temperatura supere los 30°C, sirviendo como una señal de alerta visual.
* Capa 2 (Periférico): Esta capa está formada por un dispositivo periférico que mide la temperatura mediante un sensor TMP36 o LM35 y envía la información al controlador cada segundo. El periférico puede ser un microcontrolador como un ESP32 o Arduino, que se comunica con el controlador a través de I2C.

El sistema se basa en I2C para la comunicación entre el controlador y el periférico. Esta comunicación permite que el controlador reciba datos de temperatura en tiempo real (cada 1 segundo) y tome decisiones basadas en esa información, como encender el LED si la temperatura excede los 30°C.

2. Integración IoT con ThingSpeak
El IoT se utiliza para extender la funcionalidad del sistema, permitiendo la supervisión remota y el análisis de los datos de temperatura. El sistema enviará los datos de temperatura en tiempo real a ThingSpeak, una plataforma de análisis y monitoreo IoT, donde se podrán visualizar:

* La temperatura actual.
* Las alertas de temperatura si esta supera los 30°C.
* Un gráfico histórico que permite analizar la evolución de la temperatura a lo largo del tiempo.

Los usuarios podrán acceder a la plataforma ThingSpeak desde cualquier dispositivo con acceso a internet para verificar el estado del sistema y revisar los datos históricos.

# 2. Diagrama de Actividades del Sistema
## Diagrama De Actividades De La Funcionalidad Del Sistema
![Diagrama De Actividades](https://github.com/user-attachments/assets/2364673b-81ea-45a6-81ce-074cb3eca50d)
El diagrama de actividades representa el flujo de trabajo del sistema de monitoreo de temperatura y alertas, destacando las interacciones entre el controlador y el periférico. A continuación se detalla cada parte del diagrama:

1. Inicio:
El sistema se inicia y se configura la comunicación I2C, que es esencial para la comunicación entre el controlador y el dispositivo periférico.

2. Controlador:
Esperar Datos del Periférico: El controlador entra en un estado de espera, listo para recibir datos del sensor de temperatura.
3. Ciclo de Monitoreo:
* Periférico:
  Capturar Temperatura (TMP36/LM35): El sensor periférico mide la temperatura en intervalos de 1 segundo.
  Enviar Datos al Controlador: Una vez capturada, la temperatura se envía al controlador a través de la 
  comunicación I2C.

4. Verificación de Temperatura:
* Recibir Datos de Temperatura: El controlador recibe los datos de temperatura del periférico.
* Verificar Temperatura: Se evalúa si la temperatura recibida excede los 30°C.
  * Si la temperatura es mayor a 30°C:
    Activar LED: Se activa un LED como señal visual de alerta.
    Enviar Alerta a ThingSpeak: Se envía una alerta al panel de control en ThingSpeak para notificar sobre la 
    temperatura elevada.
  * Si la temperatura no supera los 30°C:
    No hacer nada: No se toman acciones adicionales.

5. Actualizar el Panel de Control:
* Independientemente del resultado de la verificación, el controlador actualiza el panel de control en ThingSpeak con la temperatura actual y cualquier alerta relevante.

6. Repetición:
* El proceso se repite mientras el sistema esté activo, garantizando un monitoreo continuo de la temperatura.

* Fin:
Cuando se decide detener el sistema, se ejecuta la acción de detener el sistema, finalizando el proceso en este caso Crt+C para el visual y el circuito en si desconectarlo de la fuente de alimentacion.

# 3. Documentación Códigos

## Codigo Master ESP32 I2C

```cpp
#include <Wire.h>

#define I2C_ADDRESS 0x08 // Dirección I2C del Slave
#define LED_PIN 18       // Pin del LED para la señal de temperatura alta
#define TEMP_THRESHOLD 30 // Umbral de temperatura en °C

void setup() {
  Wire.begin(21, 22); // Inicializar como Master con SDA en D21 y SCL en D22
  pinMode(LED_PIN, OUTPUT); // Configura el pin del LED como salida
  Serial.begin(115200); // Iniciar comunicación serial para monitoreo
}

void loop() {
  Wire.requestFrom(I2C_ADDRESS, 1); // Solicita 1 byte (temperatura) del slave
  
  if (Wire.available()) {
    int temperature = Wire.read(); // Leer la temperatura como entero
    
    // Enviar solo el valor numérico de la t                                                                                                                   emperatura por Serial
    Serial.println(temperature);
    
    // Si la temperatura es mayor al umbral, enciende el LED
    if (temperature > TEMP_THRESHOLD) {
      digitalWrite(LED_PIN, HIGH);
    } else {
      digitalWrite(LED_PIN, LOW);
    }
  }
  
  delay(1000); // Espera un segundo antes de la próxima solicitud
}
```
### Explicacion Funcionamiento
Este código configura un ESP32 como dispositivo "Master" en una comunicación I2C, permitiendo la solicitud de datos de temperatura a un dispositivo "Slave". Se definen constantes como I2C_ADDRESS (0x08), que representa la dirección del Slave, LED_PIN (pin 18), que controla un LED que se enciende si la temperatura supera un umbral, y TEMP_THRESHOLD (30°C), que establece el límite de temperatura. En la función setup(), se inicializa la comunicación I2C, se configura el pin del LED como salida y se inicia la comunicación serial para monitoreo. En el bucle principal (loop()), el Master solicita la temperatura al Slave, verifica si hay datos disponibles, los lee e imprime en el puerto serial. Si la temperatura excede el umbral, el LED se enciende; de lo contrario, se apaga. Se introduce un retraso de un segundo entre solicitudes para evitar la saturación de datos.

## Codigo Slave ESP32 I2C

```cpp
#include <Wire.h>

#define I2C_ADDRESS 0x08 // Dirección I2C del dispositivo Slave
#define TEMP_SENSOR_PIN 2 // Pin de entrada analógica donde está conectado el LM35

void setup() {
  Wire.begin(I2C_ADDRESS); // Iniciar como Slave con la dirección especificada
  Wire.onRequest(requestEvent); // Configura la función que responde a solicitudes del master
  Serial.begin(115200); // Iniciar comunicación serial para monitoreo
}

void loop() {
  delay(1000); // Tomar la lectura cada segundo
}

// Función de manejo de solicitudes del master
void requestEvent() {
  // Leer el sensor de temperatura
  int sensorValue = analogRead(TEMP_SENSOR_PIN);
  float voltage = sensorValue * (3.3 / 4095.0); // Conversión de ADC a voltaje (3.3V para ESP32)
  float temperatureC = voltage * 100.0; // Conversión a °C para LM35 (10 mV/°C)
  
  // Enviar la temperatura como un entero al master
  int tempData = (int)temperatureC; // Convertir a entero para enviar
  Wire.write(tempData);
  
  Serial.print("Temperature Sent: ");
  Serial.println(tempData);
}
```
### Explicacion Funcionamiento
Este código configura otro ESP32 como dispositivo "Slave" en la comunicación I2C, respondiendo a las solicitudes del Master. Se definen la dirección I2C (I2C_ADDRESS, 0x08) y el pin analógico (TEMP_SENSOR_PIN) donde se conecta el sensor de temperatura (como el LM35). En la función setup(), se establece el ESP32 como Slave y se asigna la función requestEvent() para manejar las solicitudes del Master. En el bucle principal, se introduce un retraso de un segundo para limitar la frecuencia de lectura del sensor. La función requestEvent() lee el valor del sensor, lo convierte a voltaje y luego a temperatura en °C. Este valor se envía al Master a través de Wire.write(), y se imprime en el puerto serial para monitoreo, permitiendo verificar la temperatura enviada.

## Codigo Conexion ThingSpeak

```python
import serial
import time
import requests
import re

ser = serial.Serial('COM3', 115200)  # Asegúrate de que 'COM3' corresponda a tu puerto serial
time.sleep(2)

API_KEY = 'DHQALIZA7OCDH79Y'
THINGSPEAK_URL = 'https://api.thingspeak.com/update'


def enviar_a_thingspeak(temperatura):
    payload = {
        'api_key': API_KEY,
        'field1': temperatura
    }
    try:
        response = requests.post(THINGSPEAK_URL, data=payload)
        if response.status_code == 200:
            print("Datos enviados a ThingSpeak correctamente")
        else:
            print("Error al enviar datos a ThingSpeak:", response.status_code)
    except Exception as e:
        print("Error de conexión:", e)


while True:
    if ser.in_waiting > 0:
        mensaje = ser.readline().decode('utf-8', errors='ignore').strip()

        # Mostrar el mensaje recibido para depuración
        print(f"Mensaje recibido: {mensaje}")

        # Buscar un número en el mensaje usando una expresión regular
        match = re.search(r'\b\d+\b', mensaje)
        if match:
            temperatura = float(match.group())  # Extraer el número encontrado
            print(f"Temperatura actual: {temperatura} °C")
            enviar_a_thingspeak(temperatura)
        else:
            print("Mensaje ignorado: No contiene un valor numérico válido")
```
### Explicacion Funcionamiento
Este script en Python permite la conexión y envío de datos de temperatura desde el ESP32 Master a la plataforma ThingSpeak. Se establece una conexión serial en el puerto COM3 a 115200 bps, asegurando que coincida con el puerto del ESP32. Después de un breve retraso para estabilizar la conexión, se define la clave API y la URL de ThingSpeak para autenticar y enviar datos. En la función enviar_a_thingspeak(), se prepara un payload con la temperatura y se realiza una solicitud HTTP POST. Si la solicitud es exitosa, se imprime un mensaje de confirmación; si falla, se muestra el código de error. En el bucle principal, se verifica si hay datos disponibles en el puerto serial, se leen y decodifican. Si se encuentra un número en el mensaje, se convierte a float y se envía a ThingSpeak, permitiendo la visualización remota de la temperatura.

# 4. Resultados

## Ensamblaje
### Imagen Montaje Circuito
![Montaje](https://github.com/user-attachments/assets/61bdc929-6866-4bb4-b211-97b3beaabe16)

Para este sistema de monitoreo y alerta de temperatura, el montaje incluye los siguientes componentes:

* Dos ESP32 DEV KIT: Uno de los ESP32 actúa como dispositivo master y el otro como slave. El slave se encarga de medir la temperatura utilizando el sensor y envía los datos al master mediante comunicación I2C. El master, a su vez, procesa estos datos para enviar alertas a ThingSpeak.
* Sensor de Temperatura LM35: Este sensor analógico mide la temperatura ambiental en grados Celsius. Está conectado al ESP32 slave, que lee la señal analógica y convierte esta señal en un valor de temperatura.
* LED: El LED funciona como un indicador visual de alerta. El master activa el LED cuando la temperatura medida por el sensor supera los 30°C, lo cual indica una condición de alerta.
* Protoboard: Todos los componentes están montados en la protoboard para facilitar el circuito y las conexiones necesarias entre los dispositivos.
* Cables de Conexión: Estos cables se utilizan para conectar cada componente en la protoboard y establecer la comunicación I2C entre el master y el slave.

## ThingSpeak
### Imagen Pestaña General ThingSpeak
![Imagen TSpeak ](https://github.com/user-attachments/assets/4f1e1292-bee2-4b4c-a018-dab3081e4f1e)

En la plataforma ThingSpeak, se ha configurado un Channel para almacenar y visualizar en tiempo real los datos de temperatura enviados por el sistema. El Channel incluye un dashboard que muestra:

* Gráfica de Temperatura vs. Fecha: Los datos de temperatura se grafican en el eje Y, mientras que el tiempo y la fecha en que se registran las mediciones se representan en el eje X. Esto permite un seguimiento histórico y en tiempo real de la temperatura.

Esta configuración en ThingSpeak proporciona una visión clara de cómo varía la temperatura y cuándo se activan los eventos de alerta (temperaturas mayores o iguales a 30°C).

## Funcionamiento
### Imagen Funcionamiento Alerta +30 Grados
![Funcionamiento30GradosMontaje](https://github.com/user-attachments/assets/de6ae324-ba94-441c-8163-489da6518a31)

Esta imagen representa el comportamiento físico del sistema en el montaje, donde el LED se activa en tiempo real al superar el umbral de temperatura, simulando un sistema de alerta.

* Condición de activación: El LED se enciende cuando el ESP32 slave registra una temperatura de 30°C o superior, y envía esta información al ESP32 master mediante comunicación I2C.
* Proceso: El ESP32 master verifica el valor recibido y, al detectar que la temperatura supera el umbral de 30°C, enciende el LED para indicar visualmente que la temperatura ha alcanzado un nivel crítico.
* Propósito del LED: Este LED sirve como indicador de alerta inmediato, permitiendo a cualquier persona cerca del dispositivo ver que se ha superado el límite de temperatura sin necesidad de ver el dashboard en ThingSpeak.

### Imagen Grafica Datos De Temperatura ThingSpeak
![ImagenGraficaTSpeak](https://github.com/user-attachments/assets/bfb8a906-13e9-4a04-9566-e21a156701bd)

Esta imagen muestra cómo el sistema no solo actúa localmente, activando el LED en el montaje, sino también en el entorno de la nube. ThingSpeak almacena y visualiza cada cambio, facilitando el análisis remoto y permitiendo que el usuario observe patrones de temperatura y posibles alertas de sobrecalentamiento desde cualquier dispositivo con acceso a internet.

* Ejes de la gráfica:
    El eje Y muestra los valores de temperatura en grados Celsius.
    El eje X representa la fecha y hora en que cada temperatura fue registrada, lo que permite ver 
    la evolución de la temperatura a lo largo del tiempo.
* Función del Dashboard: ThingSpeak actualiza la gráfica en tiempo real, permitiendo ver tanto los valores normales de temperatura como las condiciones críticas (cuando la temperatura es igual o superior a 30°C).
* Alertas visuales: En la gráfica, se pueden identificar los puntos en los que la temperatura excede el umbral establecido. Estos picos en el gráfico reflejan los momentos en que el LED se encendió en el montaje.

# 5. Conclusiones y Posibles Mejoras
## Conclusiones
En el desarrollo de este proyecto de monitoreo de temperatura con el ESP32, el sistema I2C y la integración con ThingSpeak, enfrentamos diversos retos, pero al final conseguimos implementar correctamente el prototipo.

Uno de los principales problemas que enfrentamos fue la configuración del ESP32 con el IDE de Arduino. Tuvimos dificultades al trabajar con las bibliotecas necesarias para el ESP32, ya que no eran totalmente compatibles desde el inicio. Esto generó errores en la compilación y en la carga del código al dispositivo. Además, tuvimos que realizar varias modificaciones en las configuraciones para poder compilar y cargar el código correctamente.

Otro inconveniente importante fue la detección del ESP32 por parte de la computadora. Al principio, el puerto no se detectaba correctamente, ya que no teníamos instalados los controladores necesarios. Esto retrasó el proceso considerablemente, pero una vez que instalamos los drivers adecuados, la detección fue exitosa.

En cuanto al código Python utilizado para enviar los datos a ThingSpeak, también enfrentamos problemas relacionados con el formato de los mensajes. Inicialmente, el mensaje enviado desde el ESP32 no era aceptado por ThingSpeak debido a un formato incorrecto. Esto nos llevó a realizar modificaciones en el código Python, específicamente en la parte que lee los mensajes del serial. Decidimos implementar una búsqueda de números en los mensajes recibidos, lo que permitió extraer la temperatura correctamente y enviarla a ThingSpeak sin problemas.

Además, experimentamos un inconveniente adicional al usar el panel serial del IDE de Arduino. Cuando teníamos el panel serial abierto y al mismo tiempo ejecutábamos el script de Python, no podíamos acceder al puerto, ya que este estaba en uso. Esto nos llevó a cerrar el panel serial cada vez que necesitábamos ejecutar el script Python, lo cual nos permitió finalmente recibir y procesar los datos correctamente.

A pesar de estos obstáculos, logramos completar el proyecto con éxito. Logramos montar y conectar el circuito correctamente utilizando I2C para la comunicación entre el ESP32 y el sensor de temperatura, registrando las lecturas de temperatura con precisión. Finalmente, logramos integrar el sistema con ThingSpeak, creando un canal donde se mostraron tanto las lecturas en tiempo real como los históricos, lo cual nos permitió tener un dashboard funcional para supervisar el sistema a distancia.
## Posibles Mejoras:
1. Optimización del manejo de excepciones en Python: Si bien implementamos una verificación para el formato del mensaje, el manejo de excepciones en el código Python podría mejorarse. Por ejemplo, si la conexión a ThingSpeak falla debido a problemas de red, el código podría intentar reconectar automáticamente en lugar de simplemente mostrar un error. Esto aseguraría que los datos se envíen incluso en caso de problemas temporales de red.

2. Mejorar la interfaz de usuario en ThingSpeak: Si bien el dashboard de ThingSpeak muestra las lecturas en tiempo real, se podría mejorar la visualización de los datos añadiendo alertas visuales más claras cuando la temperatura supera los 30°C. También se podría integrar un gráfico de tendencias que muestre cómo la temperatura ha cambiado a lo largo del tiempo, mejorando así la experiencia del usuario y facilitando el análisis de los datos históricos.

3. Optimización de la comunicación serial: En lugar de usar el panel serial del IDE de Arduino, que causaba conflictos con el script Python, se podría utilizar otro puerto de comunicación, como el puerto UDP o TCP, para enviar los datos al servidor de ThingSpeak, eliminando la necesidad de un puerto serial. Esto permitiría una mayor flexibilidad en el uso de los puertos y evitaría los conflictos de acceso al puerto.

4. Monitoreo de condiciones adicionales: Se podrían agregar sensores adicionales al sistema para monitorear otras condiciones del ambiente, como la humedad, la calidad del aire o el nivel de luz. Esto ampliaría la funcionalidad del sistema y permitiría una supervisión más completa de las condiciones ambientales en el hogar.

# 6. Referencias
* Lucidchart, "Diagrama de actividades UML: Guía completa para su creación," Lucidchart, [en línea]. Disponible en: https://www.lucidchart.com/pages/es/tutorial-diagrama-de-actividades-uml.

* Freenove, "Freenove Ultimate Starter Kit for ESP32: C Tutorial," GitHub, [en línea]. Disponible en: https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/blob/master/C/C_Tutorial.pdf.

* OpenAI, "Methodology Assistance," ChatGPT, [en línea]. Disponible en: https://chat.openai.com/. 

* Freenove, "How to Use ESP32 with Arduino IDE," YouTube, 2020. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=CvzkFdr93q4&t=213s.

* Freenove, "ESP32 Tutorial for Beginners," YouTube, 2020. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=CD8VJl27n94.