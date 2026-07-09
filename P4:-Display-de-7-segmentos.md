<img width="1058" height="794" alt="Portada_pico" src="https://github.com/user-attachments/assets/2552c27d-7ac9-442f-a6e1-b30631b6a8a1" />

# Sesión 2: Uso de un Display de 7 segmentos.

## 1. Display y conexión.

En esta sesión pondremos en práctica lo aprendido en [L4](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L4:-Practica-2#display-de-7-segmentos), con un display de 7 segmentos real.

Como las salidas de nuestra RPi están en los pines del GP0 al GP7, conectaremos cada uno de los 8 segmentos del display a estos pines.

Cuidado, porque los leds funcionan a un voltaje de unos 2V, mientras que la salida de la RPi son 3.3V, se podría generar demsiada intensidad en la salida y quemar la placa. Por ello, es necesario conectar a cada pin en serie una resistencia de un valor bajo para que todo funcione correctamente.

<img width="543" height="364" alt="D7S_connexion_1" src="https://github.com/user-attachments/assets/4a3f39c2-938a-4059-94e4-6be3edb70f85" />



Sin embargo, para simplificar el diseño, aunque afecte al brillo de los leds, vamos a conectar una única resistencia al áunodo común, como se muestra en la imagen.


<img width="534" height="358" alt="D7S_connexion_2" src="https://github.com/user-attachments/assets/9f281261-1328-429c-ab2a-f7f3086ad8e9" />



El Display tiene 10 pines, para saber cuál corresponde a cada segmento, y cuál al ánodo común, nos guiaremos por esta imagen:


<img width="517" height="765" alt="D7S_pinout" src="https://github.com/user-attachments/assets/a05087a9-c454-48a8-8f44-03669042439b" />


Con esta información, ya podemos conectar el display a la RPi y probarlo!

Nos debería quedar algo así:


![Display](https://github.com/user-attachments/assets/0ae0bcf5-b08a-4674-9268-9566a16553f0)

Fíjate en que hay un cable con una sección roja más ancha. Este cable lleva soldada una resistencia y será el que utilicemas para conectarlo a GND.

> [!WARNING]
> **⚠️ PRECAUCIÓN HARDWARE ⚠️**
> Cuando lo tengas todo conectado, llama al profesor para verificar que todo está bien antes de encender la RPi y empezar los ejercicios.
> Si lo has conectado mal, podrías quemar la placa.

## 2. Ejercicios Propuestos

### Ejercicio 1: Blink test:

Escribe un programa que haga un blink test. En un bucle infinito, se deben encender todos los segmentos del display durante 1 o 2 segundos, y apagar durante el mismo tiempo.


### Ejercicio 2: Cuenta atrás:

Implementa un contador que muestre todos los números del 9 al 0 manteniendo encendido cada dígito 1 o 2 segundos. Cuando llegue a 0, ejecutará en un bucle infinito el blink test.


### Ejercicio 3: Contador con pulsador:

En este ejercicio vamos a unir las entradas y las salidas. Tendremos en la entrada GP8 un botón que decrementará y en la GP9 un botón que incrementará. El display debe empezar mostrando un 0, e incrementar su valor cada vez que se pulse GP9, o decrementarlo cada vez que se pulse GP8. Si se decrementa estando en 0 se debe mostrar un 9, y si se incrementa estando en 9 se debe pasar al 0. Importante, pulsar un botón equivale a presionar y soltar, si mantienes pulsado el botón, no se debe incrementar/decrementar hasta que se suelte. Recuerda que las entradas de la Pico 2 por defecto están a **1**, y presinar equivale a poner a **0** la entrada.


# Autores

* [Miguel Ángel de Miguel](https://github.com/midemig)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Bitácora de Obijuan sobre la Pico2](https://github.com/Obijuan/Learn-raspberry-pico2/wiki)