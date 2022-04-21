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
1. La práctica deberá funcionar de la siguiente manera:
a. Se deberá instrumentar el sensor ultrasónico de manera que puedan convertir los datos que proporciona
en datos que representen distancia.
b. Los datos obtenidos del sensor y convertidos en distancia se deberán mostrar en el LCD
c. La resolución requerida es del orden de 0.5 cm.

2. Lea cuidadosamente las especificaciones técnicas y de implementación del datasheet del sensor ultras
único. Dicha hoja de datos puede ser descargada (en caso de usar un sensor similar con matricula distinta,
asegúrate de usar el datasheet correcto): https://docs.google.com/document/d/1Y-yZnNhMYy7rwhAgyL pfa39RsBx2qR4vP8saG73rE/
edit

3. Note que, de acuerdo a las especicaciones, tanto los pulsos que debe recibir el sensor como los que
devuelve como resultado, deben tener tiempos mínimos o incluso tiempos específicos. Puede hacer uso de
timers o delays para poder tener control preciso de estos tiempos.

4. Debido a la resolución requerida, es probable que incluso necesite medir los tiempos que toma para entrar
a la interrupción, pues recuerda que hay varios llamados a funciones para llegar al ISR correspondiente
del periférico que generó la interrupción.

5. Cuando el sensor proporciona un resultado lo da en forma de pulso. Defina una forma de detectar
cuando inicia y cuando termina dicho pulso. Puede hacer uso de interrupciones.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones de la practica

## Esquemático de conexiones en físico

### Preguntas y resultados
1. ¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste?

2. Menciona algún otro problema presentado y la forma de solucionarlo

### Video



