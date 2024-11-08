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

# 3. Documentación Códigos

# 4. Resultados de Pruebas

# 5. Conclusiones y Mejoras Futuras

# 6. Referencias