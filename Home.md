Welcome to the Workshop-5---Two-levels-controller---IoT-Ecosystem wiki!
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

## Codigo Slave ESP32 I2C

## Codigo Conexion ThingSpeak
Python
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

# 4. Resultados de Pruebas

# 5. Conclusiones y Mejoras Futuras

# 6. Referencias