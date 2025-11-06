![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/Portada/Portada.png)

# Soluciones a los ejercicios del Tema 1: Abstracciones y Tecnología

## Contenido

* [Sesión 3: Computadores y rendimiento (II)](#sesi%C3%B3n-3-computadores-y-rendimiento-ii)  
  * [Ejercicio 1](#ejercicio-1)  
  * [Ejercicio 2](#ejercicio-2)  
  * [Ejercicio 3](#ejercicio-3)  
  * [Ejercicio 4](#ejercicio-4)  
  * [Ejercicio 5](#ejercicio-5)  
  * [Ejercicio 6](#ejercicio-6)  
* [Sesión 4: Jerarquía de Memorias](#sesi%C3%B3n-4-jerarqu%C3%ADa-de-memorias)  
  * [Ejercicio 1](#ejercicio-1-1)  
  * [Ejercicio 2](#ejercicio-2-1)  
  * [Ejercicio 3](#ejercicio-3-1)  
  * [Ejercicio 4](#ejercicio-4-1)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Sesión 3: Computadores y rendimiento (II)

Soluciones a los ejercicios propuestos en la [sesión 3: Computadores y rendimiento (II)](https://github.com/myTeachingURJC/Arq-computadores-01/wiki/S3:-Computadores-y-Rendimiento-(II))

### Ejercicio 1

A partir de la **ecuación 6** calculamos el tiempo que tarda en ejecutarse una instrucción: Hay que multiplicar el CPI por el perido de Reloj

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-01-1.png)

El **rendimiento** es la inversa del tiempo (**Ecuación 1**):

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-01-2.png)

El procesador P1 ejecuta **¡¡2 billones de instrucciones por segundo!!**


### Ejercicio 2

Se resuelve igual que el ejercicio 1, pero con otros datos

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-02-1.png) 

El procesador P2 ejecuta **¡¡2.5 billones de instrucciones por segundo!!**

### Ejercicio 3

* **Apartado a)**

Se calcula igual que en los ejercicios 1 y 2

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-03-1.png)

El procesador P3 ejecuta **¡¡1.8 billones de instrucciones por segundo!!**

* **Apartado b)**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-03-2.png)
 
El mejor rendimiento es el del procesador P2, que ejecuta **2500 Millones de instrucciones por segundo**, a pesar de tener **la frecuencia de funcionamiento más baja**

### Ejercicio 4

* **Apartado a)** ¿Cuantos ciclos de reloj ha tardado en ejecutar el programa?

El **número de ciclos** los obtenemos directamente aplicando la **ecuación 4**:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-04-1.png)

En total ha tardado **40 Billones de ciclos**

* **Apartado b)** ¿Cuantas instrucciones ha ejecutado en total?

Aplicando la **ecuación 5**:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S02/Ejercicio-04-2.png)

El numero de instrucciones ejecutadas es de aproximadamente **18.2 Billones**

### Ejercicio 5

En la situación original, el **tiempo de CPU** es de **10** (TCPU1 = 10). En la nueva situación, el tiempo de CPU se quiere **reducir** en un 30%, es decir, que el programa tarde **7 segundos** en vez de 10. Entre una situación y otra cambia la **frecuencia del reloj** y el **CPI**. El número de instrucciones es el mismo. Aplicando la **ecuación 6** para calcular el **TCPU2**:

![](https://github.com/myTeachingURJC/Arq-computadores-01/blob/main/wiki/Soluciones/S02/Ejercicio-05-1.png)

Tenemos que la nueva frecuencia es de **6.9 GHz**. El nuevo procesador con esa frecuencia tarda 7 segundos en ejecutar el programa

### Ejercicio 6

El programa de prueba tiene un total de **un millón** de instrucciones. Como hay instrucciones de las 4 clases, lo podemos dibujar de esta forma:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Soluciones/S03/Ej03-6-RISCV-01.png)  

Siendo que N es el número total de instrucciones (1 millón), calculamos fácilmente cuántas instrucciones hay de cada clase: Tipo A (N * 0.1), Tipo B (N * 0.2), Tipo C (N * 0.5) y Tipo D (N * 0.2)

**a)** Para calcular el número de ciclos que tarda el programa en ejecutarse en el procesador P1, hay que multiplicar el número de ciclos que tarda cada tipo de instrucciones (CPI) y sumarlo todo. Así, tendremos que:

```
Ciclos_P1 = N*0.1*1 + N*0.2*2 + N*0.5*3 + N*0.2*3 = N[0.1 + 0.4 + 1.5 + 0.6] = N * 2.6
```

El procesador **P1** tarda **2.6 millones de ciclos** en ejecutar el programa

**b)** Dividiendo el número total de ciclos por la frecuencia del procesador P1 obtenemos el tiempo que tarda:

```
Tcpu_1 = 2.6 * 10^6 / (2.5 * 10^9) =  2.6/2.5 ms = 1.04 ms
```
**c)** En el procesador P2 todas las instrucciones tarda 2 ciclos de reloj, por lo que el número total de ciclos es N * 2.  El procesador **P2** tarda **2 millones de ciclos** en ejecutar el programa

**d)** Dividiendo el tiempo anterior por la frecuencia del procesador P2 obtenemos el tiempo que tarda:

```
Tcpu_2 = 2 * 10^6 / (3 * 10^9) = 2 / 3 ms = 0.667ms
```

**e)** El procesador más rápido es el que tarda menos tiempo en ejecutar el programa. En este caso el P2. Para saber cuánto más rápido es,  calculamos el rendimiento relativo:

```
n = R_2 / R_1 = Tcpu_1 / Tcpu_2 = (2.6 * 3) / (2 * 2.5) = 7.8 / 5 = 1.56
```

El **procesador P2** es **1.56** veces más rápido que el **procesador P1**

**f)** Los CPI (ciclos por instrucción) son una medida estadística. En este problema sabemos el número total de instruciones y la cantidad de ciclos que ha tardado cada procesador, por lo que el CPI lo calculamos directamente diviendo los ciclos totales entre las instrucciones:

* `CPI_1 = Ciclos_totales_1 / Instrucciones = N * 2.6 / N = 2.6`. El procesador P1 tiene un CPI de 2.6 (2.6 ciclos de media por instrucción)
* `CPI_2 = Ciclos_totales_2 / Instrucciones = N * 2  / N = 2`. El procesador P2 tiene un CPI de 2 (una media de 2 ciclos por instrucción)




## Sesión 4: Jerarquía de Memorias

Soluciones a los ejercicios propuestos en la [Sesión 4: Jerarquía de Memorias](https://github.com/myTeachingURJC/Arq-computadores-01/wiki/S04)

### Ejercicio 1

Para calcular el tiempo de acceso a memoria utilizaremos la siguiente expresión:

```
t = t_cache * N_aciertos + (t_cache + t_penalizacion) * N_fallos.
```

Para los accesos a la memoria de instrucciones tenemos una tasa de fallos del 4%, por lo que, de los 100 accesos a la memoria de instrucciones, se darán 96 aciertos y 4 fallos. Para los accesos a la memoria de datos, con 25 accesos y una tasa de fallos del 8%, tenemos 2 fallos y 23 aciertos.

El tiempo de acceso de la memoria de instrucciones es:

```
t = 8 * 96 + (8 + 100) * 4 = 1200ns
```

El tiempo de acceso de la memoria de datos es:

```
t = 8 * 23 + (8 + 115) * 2 = 430ns
```

El tiempo total de acceso a memoria es de:

```
t_total = 1200 + 430 = 1630ns = 1.63 microsegundos
```


### Ejercicio 2

Para resolver el ejercicio utilizaremos la fórmula recursiva del tiempo medio. Empezaremos por calcular el tiempo medio de acceso al último nivel, L2

**a)**

```
t_medio_L2 = t_L2 + T_fallo_L2 * t_penalizacion

t_medio_L2 = 12 + 0.05 * 110 = 17.5ns
```

Con este dato, podemos calcular el tiempo medio total de acceso a la memoria

```
t_medio = t_L1 + T_fallo_L1 * t_medio_L2

t_medio = 1 + 0.1 * 17.5 = 2.75ns
```

**b)**

Si la memoria caché tuviera únicamente el primer nivel, el tiempo medio sería:

```
t_medio = t_L1 + T_fallo_L1 * t_penalizacion

t_medio = 1 + 0.1 * 110 = 12ns
```

Por lo tanto, si merece la pena utilizar los 2 niveles




### Ejercicio 3

Vamos a calcular la tasa de fallos que nos iguala el tiempo medio a no utilizar caché. Por ello calculamos:

```
t_medio = t_cache + T_fallo * t_penalizacion

110 = 8 + t_fallo * 110

t_fallo = (110 - 8) / 110 = 0.927
```

Por lo tanto, mientras tengamos una tasa de fallos menor que 92.7%, nos compensará uilizar la memoria caché

### Ejercicio 4

**a)** Correspondencia Directa

En la correspondencia directa, los cálculos se basan en el **tamaño total de la Memoria Caché (MC)**, que es de 256 direcciones.

* **Dirección MP:** 321
* **Tamaño MC:** 256

**1. Dirección de la MC (Línea):**
Usamos la operación **Módulo** (resto de la división) para encontrar la línea.

* **Fórmula:** `Línea = (Dirección MP) % (Tamaño MC)`
* **Cálculo:** `321 mod 256`
* **Resultado:** **65**

**2. Etiqueta (Tag):**
Usamos la **División Entera** (cociente) para encontrar la etiqueta.

* **Fórmula:** `Etiqueta = (Dirección MP) / (Tamaño MC)` (parte entera)
* **Cálculo:** `321 / 256`
* **Resultado:** **1**

> El dato de la dirección 321 de la MP se guardará en la **línea 65** de la MC con la **etiqueta 1**.


**b)** Correspondencia Asociativa por Conjuntos

En la correspondencia asociativa por conjuntos, los cálculos se basan en el **número de conjuntos**, que es 64. (El dato de "4 bloques" nos dice la asociatividad, pero no se usa para calcular el conjunto o la etiqueta).

* **Dirección MP:** 321
* **Número de Conjuntos:** 64

**1. Dirección de la MC (Conjunto):**
Usamos la operación **Módulo** con el número de conjuntos.

* **Fórmula:** `Conjunto = (Dirección MP) % (Número de Conjuntos)`
* **Cálculo:** `321 mod 64`
* **Resultado:** **1**

**2. Etiqueta (Tag):**
Usamos la **División Entera** con el número de conjuntos.

* **Fórmula:** `Etiqueta = (Dirección MP) / (Número de Conjuntos)` (parte entera)
* **Cálculo:** `321 / 64`
* **Resultado:** **5**

> El dato de la dirección 321 de la MP irá al **conjunto 1** de la MC y se guardará con la **etiqueta 5**. (Podrá ocupar cualquiera de los 4 bloques disponibles en ese conjunto).

# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Miguel Ángel de Miguel](https://github.com/midemig)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

 * La mayoría de los ejercicios son adaptaciones tomadas del libro de referencia: "Computer Organization and Design. RISC-V". Patterson y Hennessy

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)