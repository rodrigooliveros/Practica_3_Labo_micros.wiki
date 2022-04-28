# Practica 3: Sensor de proximidad
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador que se desarrollara con el compilador XC8, este sistema nos permitirá instrumentar un sensor de proximidad midiendo el ancho de un pulso de su señal de salida y mostrando el resultado en un display de cristal liquido (LCD). En este caso utilizaremos:
* Protoboard
* ATmega 328p
* Display de cristal liquido 16x4 (LCD)
* Sensor de proximidad ultrasónico HC-SR04

### Objetivo
El objetivo de esta practica es hacer uso de los puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son cruciales.

### Desarrollo
1. La práctica funcionara de la siguiente manera:

a. Se instrumentara el sensor ultrasónico de manera que puedan convertir los datos que proporciona en datos que representen distancia.

b. Los datos obtenidos del sensor y convertidos en distancia se mostraran en el LCD

c. La resolución requerida es del orden de 0.5 cm.

2. De acuerdo a las especificaciones del sensor, tanto los pulsos que debe recibir, como los que
devuelve como resultado, deben tener tiempos mínimos o incluso tiempos específicos. Esto resolverá haciendo uso de timers o delays para poder tener control preciso de estos tiempos.

3. Debido a la resolución que se requiere, es probable que necesitemos medir los tiempos que toma para entrar
a la interrupción, pues hay varios llamados a funciones para llegar al ISR correspondiente del periférico que generó la interrupción.

4. Cuando el sensor proporciona un resultado lo da en forma de pulso. Para detectar cuando inicia y cuando termina dicho pulso. Haremos uso de interrupciones.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones en físico
![20220428_121713](https://user-images.githubusercontent.com/99905630/165812801-709dd146-b24b-46ff-8607-1a02b49708b8.jpg)

![20220428_121720](https://user-images.githubusercontent.com/99905630/165812815-0915ab9d-a395-4359-835c-7cb689317ad0.jpg)

### Preguntas y resultados
1. ¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste?

Utilizamos los pines C1 y C2 del atmega328p para mandar una señal de Trigger y un Echo, la señal de Trigger la enviamos por el pinC1 y esta enviaba un pulso al sensor cada 10us ya que es la frecuencia a la que trabaja el sensor, y para recibir la señal del Echo utilizamos el pinC2 que es el que obtenemos la señal de la medición de la distancia.

2. Menciona algún otro problema presentado y la forma de solucionarlo

Uno de los problemas que se nos presento fue que al cargar el programa no nos mostraba ni el letrero del Tec de Monterrey por el tiempo que debería, ni la medida del sensor ultrasónico, para resolver este problema cambiamos los pines con los que mandamos el trigger y el echo que son las señales del sensor. Cambiamos los pines para que ahora la señal del trigger se de en el pinC1 y la del echo en el pinC2, y para resolver el problema del display lo que hicimos fue basarnos en el código de ejemplo que vimos en clase para poder utilizar de forma correcta el LCD ya que lo dejamos conectado de tal forma que los pines coincidieran con los del ejemplo que vimos en clase.

### Video

https://youtube.com/shorts/noLKw3X3nbY?feature=share 


