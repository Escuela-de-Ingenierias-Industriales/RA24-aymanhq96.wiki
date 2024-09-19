# Cuestiones sobre programación en Simulink del Arduino Mega 2560

## 1. Configuración del MATLAB para instalar Simulink.

En primer lugar tenemos que descargarnos MATLAB en la página oficial y en la instalación
tenemos que incluir el paquete "SIMULINK".

## 2. Configuración del Simulink para trabajar con Arduino Mega 2560.

### PRIMERO 
Hay que instalar el Add-on de Arduino para Simulink ---> "Get hardware support packages"---> "install from internet"--->Buscamos Arduino y escogemos los paquetes del simulink--->Click en install
### SEGUNDO 
Tendremos que configurar el Simulink para trabajar con el Arduino Mega---->Seleccionamos "Tools/Run on Target Hardware/Prepare to run..."--->"Hardware board" y seleccionamos "Arduino Mega"


## 3. Programación basada en bloques.

El Simulink nos permite la programación basada en diagrama de bloques, no es necesario saber programar en C.

## 4. Librerias (COMMON) de Arduino en Simulink
En Simulink las librerias estan por bloques y las mas utilizadas son los bloques de entrada y salida digital, bloques de entrada y salida analógica, bloques de temporización, bloques de comunicación en serie, bloques de comunicación I2C, bloques de comunicación SPI, bloque de Servo Write (para controlar un servomotor conectado a un pin digital), bloque Encoder Read entre otros más que vemos en la captura de pantalla del Simulink:

![image](https://github.com/user-attachments/assets/1973e436-7faf-4e7a-bbdd-cc297ef02e60)


## 5. Configuración de pines.
Se puede usar los distintos pines segun para qué tipo de aplicación, por ejemplo si queremos hacer que un LED parpadee, podemos usar un pin digital (Digital Output), creamos el programa por diagramas en simulink, usamos un generador de pulsos, configuramos el target hardware, Arduino Mega 2560, y cargamos el programa en el Arduino y procedera a ejecutarse, una vez cargado se puede desconectar del ordenador y conectarlo directamente a una fuente de alimentación, el programa se quedará grabado en el Arduino.

## 6. Diferentes modos de ejecución en Simulink
Una de las posibilidades que nos ofrece Simulink y Arduino es la ejecución en tiempo real, en el caso descrito anteriormente, podemos ver de manera grafica la generación del pulso mientras se ejecuta en paralelo en el Arduino y si por ejemplo ponemos un switch podriamos alternar entre el generador de pulsos o un generador de señal constante y podriamos activar ese switch a través del mismo Simulink y éste mandar la orden al Arduino, es una comodidad bastante útil en caso de que queramos ver el comportamiento de nuestro diseño.

## 7. Obtener codigo en C a partir de los modelos gráficos de Simulink
En el punto 3 hemos comentado que la programación del Arduino en Simulink se puede realizar de manera gráfica, lo cual nos ahorra tiempo y solamente nos deberemos preocupar en el algoritmo y control y no en la sintaxis del código en C. Pero...¿Y si no queremos volver a hacerlo todo gráficamente desde 0?, Simulink genera automáticamente el código en C y lo podemos guardar en la nube, Github etc y asi poder duplicar nuestro modelo de la forma más rapida en otro Arduino.

## 8. Uso de servomotores con simulink y Arduino: 
Podemos usar servomotores ya que disponemos de una librería completa y funcional.

## 9. Lecturas de sensores analógicos (temperatura, humedad...).
Podemos leer obtener información de sensores analógicos como sensores de temperatura o humedad y crear una estación meteorológica y registrar todos esos datos, incluso cargarlos en la nube

## 10. Comunicación Serie-USB entre Simulink y Arduino.
La comunicación entre el Simulink y Arduino Mega 2560 es sencilla, Serie-USB.

## Referencias
[1] MathWorks, "Getting Started with Arduino Hardware," *MathWorks Documentation*. [En línea]. Disponible: https://es.mathworks.com/help/simulink/supportpkg/arduino_ref/getting-started-with-arduino-hardware.html. [Consultado: Sep. 19, 2024].

[2] LPZ Electronics, "Programación de Arduino con Simulink," YouTube, Mar. 28, 2021. [En línea]. Disponible: https://www.youtube.com/watch?v=cdxRRQYfM18&t=43s. [Consultado: Sep. 19, 2024].

[3] Jesús Espadas, "Tutorial Arduino y Simulink – Primeros pasos," YouTube, Feb. 22, 2020. [En línea]. Disponible: https://www.youtube.com/watch?v=i9SbvmnGuJ8. [Consultado: Sep. 19, 2024].

[4] MathWorks, "Communicating with Arduino Hardware," *MathWorks Documentation*. [En línea]. Disponible: https://es.mathworks.com/help/simulink/supportpkg/arduino_ref/communicating-with-arduino-hardware.html?s_tid=srchtitle_site_search_3_arduino%20mega%. [Consultado: Sep. 19, 2024].

