![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S01/Portada/portada.png)

# Sesión de Teoría 2: Computadores y Rendimiento (Parte I)

* **Tiempo**: 2h  
* **Objetivos de la sesión**:
  * Comprender el contexto de los computadores y sus abstracciones
  * Concepto de Rendimiento
  * Cálculo del rendimiento relativo para comparar computadores
  * Entender los factores que impactan en el rendimiento

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Las 8 grandes ideas en la Arquitectura de los computadores](#las-8-grandes-ideas-en-la-arquitectura-de-los-computadores)  
  * [Diseñar teniendo en cuenta la ley de Moore](#dise%C3%B1ar-teniendo-en-cuenta-la-ley-de-moore)  
  * [Usar Abstracciones para Simplificar el Diseño](#usar-abstracciones-para-simplificar-el-dise%C3%B1o)  
  * [Acelerar el caso más frecuente](#acelerar-el-caso-m%C3%A1s-frecuente)  
  * [Rendimiento mediante paralelismo](#rendimiento-mediante-paralelislo)  
  * [Rendimiento mediante segmentación](#rendimiento-mediante-segmentaci%C3%B3n)  
  * [Rendimiento mediante predicción](#rendimiento-mediante-predicci%C3%B3n)  
  * [Jerarquía de memorias](#jerarqu%C3%ADa-de-memorias)  
  * [Fiabilidad mediante redundancia](#fiabilidad-mediante-redundancia)  
* [Mirando debajo de tu programa](#mirando-debajo-de-tu-programa)
  * [Sistema operativo](#sistema-operativo)  
  * [Compiladores](#compiladores)  
  * [Del lenguaje de alto nivel al código máquina](#del-lenguaje-de-alto-nivel-al-c%C3%B3digo-m%C3%A1quina)  
  * [Ventajas de los lenguajes de alto nivel](#ventajas-de-los-lenguajes-de-alto-nivel)  
* [Rendimiento](#rendimiento)
  * [Definiendo el rendimiento](#definiendo-el-rendimiento)  
    * [Ejercicio de ejemplo](#ejercicio-de-ejemplo)
  * [El reloj del sistema](#el-reloj-del-sistema)  
    * [Ejercicios de ejemplo](#ejercicios-de-ejemplo)  
  * [Rendimiento de instrucción](#rendimiento-de-instrucci%C3%B3n)  
    * [Ejemplo](#ejemplo)  
  * [Fórmula clásica del rendimiento de la CPU](#f%C3%B3rmula-cl%C3%A1sica-del-rendimiento-de-la-cpu)  
    * [Ejemplo](#ejemplo-1)
  * [Entendiendo el rendimiento de un programa](#entendiendo-el-rendimiento-de-un-programa)
    * [Ejemplo](#ejemplo-2)
* [Lecturas del libro de referencia](#lecturas-del-libro-de-referencia)
* [Ejercicios](#ejercicios)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Introducción

Un aspecto muy importante de los procesadores es su **rendimiento**. No sólo queremos que funcionen bien, sino que funcionen a la **máxima velocidad posible**. Estudiaremos cuáles son los **aspectos** que influyen en el rendimiento de un procesador y cómo **comparar** diferentes computadores para determinar cuál es **mejor**

## Las 8 Grandes Ideas en la Arquitectura de los Computadores

Esta es la **recopilación** de las **8 mejores ideas** de los **últimos 60 años** del **diseño de computadores**. Se han obtenido de manera **empírica**, fruto de la experiencia del campo. Son ideas **muy potentes**, ya que han transcendido al computador en el que se utilizaron por primera vez. Son ideas que se han **imitado** y han **sobrevivido**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/bombilla.png)

Estas ideas estarán presentes durante todo el curso 

### Diseñar Teniendo en cuenta la Ley de Moore
 
Hay algo que permanece constante en el diseño los computadores: la **rápida evolución**. La [Ley de Moore](https://es.wikipedia.org/wiki/Ley_de_Moore) es una **regla empírica** que afirma que los recursos de los circuitos integrados se duplican cada 18 - 24 meses. Esto significa que al cabo de **2 años**, los chips tendrán el **doble de transitores** (o serán el doble de potentes)

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Ley_de_Moore.png)

Así, en los proyectos grandes, que duran varios años, desde la especificación inicial hasta que el prototipo del nuevo ordenador está terminado, los recursos de los chips se habrán duplicado o cuadriplicado. Los ingenieros deben anticiparse a eso, y tenerlo en cuenta. ¿Dónde estará la tecnología dentro de dos años?

### Usar Abstracciones para simplificar el diseño

Para hacer que los **diseños complejos** sean abordables se usan **abstracciones**. Con ellas se establecen diferentes **niveles de representación**. Los detalles de **bajo nivel** se **ocultan** y se ofrece un **modelo simplificado** en los **niveles superiores**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/picasso-1.jpg)

Un ejemplo muy sencillo de abstracción es el **bit**. El bit es la **unidad mínima de información**, que representamos como 0 ó 1. Tal y como se implementan con la tecnología actual, los bits son **voltajes** en el nivel inferior, y se consigue conmutar un bit usando **transistores**. Un estado aparece cuando el transistor **conduce** y el otro cuando **no conduce**. Pero en el nivel superior trabajamos con los bits, y **nos da igual** si son debidos a transisotres que conducen, a válvulas de vacío, a relés que se conectan/desconectan, etc. En el **nivel superior** se hace **abstracción** de todos estos detalles y nos quedamos con lo mínimo: un bit a 0 ó 1

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/bits.png) 

### Acelerar el caso más frecuente

**Acelerar** el  caso **más frecuente** tiende a **mejorar el rendimiento** más que si aceleramos casos raros o poco frecuentes. Normalmente, además, el caso frecuente suele ser más simple que el raro y por tanto más fácil de mejorar.  Es muy importante hacer **mediciones** para detectar el caso más frecuente, y poder así centrarse en su mejora

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/common-case.png)

### Rendimiento mediante Paralelislo

El rendimiento se incrementa realizando **operaciones en paralelo**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/grifos.png)


### Rendimiento mediante segmentación

Un caso particular de **paralelismo** muy importante en la arquitectura de computadores es la **segmentación**. Imagínate una cadena de personas que se pasan cubos de agua para apagar un fuego. En un extremo una persona los llena y los pasa. En el otro extremo otra persona echa el agua al fuego y devuelve el cubo vacío. La cantidad de agua que se echa (rendimiento) es mucho mayor que si los individuos de la cadena llevasen cada uno un cubo desde la fuente hasta el fuego

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/pipelining.png)

### Rendimiento mediante predicción

En algunos casos se consigue **mayor velocidad media** si se hace una **suposición** y se empieza a trabajar en ella que si simplemente se espera hasta tener la certeza. Es es válido siempre y cuando el **mecanismos para recuperarse** de una **predicción incorrecta** no sea demasiado caro

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/prediccion.png)

### Jerarquía de memorias

Como programadores queremos que la memoria sea **rápida**, **grande** y **barata**. Los arquitectos han conseguido tener estas tres características (que son excluyentes) mediante la **jerarquía de memorias**. En la cima de la jerarquía están los dispositivos de almacenamiento más rápidos, más pequeños y más caros. En la base los más lentos, grandes y baratos.

Gracia a la **caché**, los programadores tenemos la ilusión de que la **memoria principal** es casi tan **rápida** como la que está en la **cima** de la jerarquía y casi tan **grande** y **barata** como la que está en su **base**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/jerarquia.png)

### Fiabilidad mediante redundancia

Las computadoras no sólo tiene que ser rápidas, sino que **¡tienen que ser fiables!**. Puesto que cualquier sistema físico puede fallar, podemos aumentar la fiabilidad añadiendo **omponentes redundantes**. Si uno falla, actúa el otro

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/redundancia.png)


## Mirando debajo de tu programa

Una **aplicación típica**, como un navegador, procesador de texto o una hoja de cálculo tiene **millones de líneas de código** y depende de unas **bibliotecas** donde están implementadas funciones fundamentales que dan soporte a esa aplicación

Sin embargo, el **hardware** de un ordenador (el procesador), sólo puede ejecutar unas **instrucciones extremadamente simples**: sumar registros, asignar valores, almacenar un registro en memoria... Pasar de una **aplición compleja** a las **instrucciones primitivas** del procesador involucra varias **capas de software** que interpretan o traducen las operaciones de alto nivel a las instrucciones sencillas del ornador. Es un gran ejemplo del potencial de la **abstracción**


![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/hw-sw-hierarchical.png)

Las **capas de software** se organizan de una forma **jerárquica**, con las aplicaciones en el **anillo exterior** y el **software del sistema** situado entre el Hardware y el **software de aplicación**

Hay **dos tipos fundamentales** del software del sistema: **Sistema operativo** y el **compilador**

### Sistema Operativo

Es el **interfaz** entre el programa de usuario y el hardware. Entre sus funciones más importantes destacan:

* **Gestión** de las operaciones de **entrada y salida** (E/S)  
* **Asignación** de almacenamiento y memoria
* **Reparto** seguro de los recursos del sistema entre **múltiples aplicaciones** que se ejecutan de forma simultánea

Ejemplos de sistemas operativos: GNU/Linux, iOS, Windows, Android 

### Compiladores

Los compiladores **traducen** un programa escrito en un lenguaje de alto nivel, como C, C++, Java, Python, Javascript en **instrucciones que el hardware puede ejecutar**. Dada la sofisticación de los lenguajes actuales y la simplicidad de las instrucciones del hardware, esta traducción es **compleja**. Aquí veremos una **panorámica general** y en el tema 2 profundizaremos más

###  Del lenguaje de alto nivel al código máquina

El procesador **ejecuta instrucciones** que están almacenadas en la memoria en **binario**. Por ejemplo, para el Risc-V, esta instrucción de 32 bits realiza la **suma de dos números** situados en dos registros:

```
00000000101101010000001010110011
```

Para representar números binarios de muchos bits utilizamos una notación más compacta: El **sistema hexadecimal**. Cada **dígito hexadecimal** se corresponde con **4 bits**. Así, el número binario anterior de 32 bits lo podemos representar en hexadecimal mediante **8 dígitos** hexadecimales:

```
00B502B3
```

Originalmente, los programadores de los primeros computadores usaban directamente el **código máquina** en binario. Esto era **muy tedioso** y daba lugar a muchos errores por lo que se inventaron **nuevas notaciones** para hacerlo más fácil: se **asignaron nombres** a cada una de los números del **código máquina**, naciendo así el **lenguaje ensamblador**. Así, la instrucción anterior, se representa en "humano" de esta forma:

```
add x5, x10, x11
``` 

Los programadores escribían sus programas en **lenguaje ensamblador** en una **hoja de papel**, lo simulaban "mentalmente" y lo convertían **manualmente** a código máquina. Para hacer esa tarea más sencilla, se creó un programa para **automatizar** esta conversión de **lenguaje ensamblador** a **código máquina**: el **programa ensamblador**

Esto supuso un **gran avance**, aunque el lenguaje ensamblador seguía estando muy lejos de la notación humana usada por los científicos para simular fluidos por ejemplo o de los contables para hacer sus balances. Al programar en ensamblador, se está **obligando** a los humanos a **pensar como los computadores**. Y este proceso **no es trivial** y requiere esfuerzo

Por ello, otro **gran avance** fue la aparición de los **lenguajes de alto nivel** y de unos programas que **traducen** estos lenguajes cercanos a los humanos a lenguaje ensamblador: los **compiladores**


![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/High-level-machine-code.png)

En esta **figura** vemos un ejemplo concreto. Un programador ha escrito la función **expresion()** en **lenguaje Python** para realizar el siguiente **cálculo** a partir de las 4 variables pasadas como parámetros: (a + b) - c + d +50. La función realiza el cálculo y devuelve el resultado

```python
def expresion(a, b, c, d):
  return (a + b) -c + d + 50
```

Esta información se encuentra almacenada en un fichero, que llamamos **fichero fuente**. El compilador **traduce del lenguaje Python** al **lenguaje ensamblador**. El resultado sería un código como este, que en este ejemplo se está usando el Risc-V de 32 bits (que ya conocemos de las prácticas del laboratorio):


```asm
expresion: 
  add x5, x10, x11
  sub x6, x13, x12
  addi x6, x6, 50
  add x10, x5, x6
  jalr x0, x1, 0
```

Y finalmente el **programa ensamblador** lo convierte a **código máquina** para que el procesador lo pueda **ejecutar**

```
00000000101101010000001010110011
01000000110001101000001100110011
00000011001000110000001100010011
00000000011000101000010100110011
00000000000000001000000001100111
```

Es este código máquina el que se almacena en la **memoria principal**

## Ventajas de los lenguajes de alto nivel

Los lenguajes de alto nivel nos ofrecen muchas ventajas:

* **Pensamiento más cercano al natural**: Permiten que el programador piense de una forma más natural, más cercana al pensamiento humano. Y ya NO estamos obligados a pensar como los computadores. Se usan palabras humanas (en inglés) y notación algebraica. Los programas se parecen más a textos humanos que a crípticas tablas con símbolos

* **Adaptación de los lenguajes a aplicaciones específicas**: Esta separación en alto nivel y código del procesador permite crear nuevos lenguajes cuya notación se adapte a una aplicación específica. Por ejemplo, el lenguaje Fortran se diseñó para hacer cálculos científicos, mientras que el Cobol está adaptado para el procesamiento de datos en la empresa. Al final todos se traducen a código máquina para que los ejecute el procesador gracias al compilador

* **Mejora de la productividad**: Lleva **menos tiempo** desarrollar programas escritos en lenguajes de alto nivel que requieren menos líneas para expresar una idea. Es todo más **conciso**

* **Portabilidad**: Los programas escritos en lenguajes de alto nivel son independientes del ordenador en el que se escribieron. Los compiladores lo traducen a la máquina concreta para que se ejecuten

Debido a todas estas ventajas, prácticamente ya no se programa en lenguaje ensamblador, salvo para **aprender** el funcionamiento de los procesadores, **diseñar** procesadores, programar **compiladores** o crear funciones muy específicas en **sistemas críticos** 

## Rendimiento

**Evaluar** el **rendimiento de los computadores** es todo un reto. Lo necesitamos **calcular** para poder **seleccionar** qué computador utilizar en cada aplicación, y tener un **critero objetivo** para **compararlos**. Como ingeniero/a tendrás que decidir qué equipos comprar. Todos los venderores te dirán que sus equipos son los mejores: ese es su trabajo. Sin embargo, tu necesitarás tener un **critero objetivo** para **decidir** cuál es la mejor opción, técnicamente hablando. Necesitamos entender perfectamente **cómo medir el rendidmiento**

### Definiendo el rendimiento

El **rendimiento depende del contexto** en el que se utilice el computador. Si estamos ejecutando un programa en dos ordenadores de escritorio diferentes (o en dos teléfonos móviles), diríamos que el que **acabe antes el programa** es el más rápido, y por tanto que su **rendimiento es mejor**: Más rápido = mejor rendimiento

Sin embargo, si estás en el contexto de un **centro de datos**, donde hay muchos servidores ejecutando tareas enviadas por los usuarios, dirías que el computador más rápido es el que es capaz de **completar el mayor número de tareas** en un día

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/rendimiento.png)

Así, tenemos **dos métricas** para **evaluar el rendimiento**, según el contexto de utilización del computador:

* **Tiempo de respuesta**: También denominado **tiempo de ejecución** o **tiempo de CPU**: Tiempo que tarda en realizarse una tarea. Desde que se arranca hasta que se termina. Usado para los **dispositivos móviles personales** (PMD): móviles, tables, ordenadores de escritorio

* **Throughput**: También denominado **ancho de banda**. Número de tareas completadas por unidad de tiempo. Se utiliza más en los **servidores**

En estos primeros temas, nos centraremos en evaluar el rendimiento a partir del **tiempo de respueta** (tiempo de ejecución, o tiempo de CPU). 

El **rendimiento de un ordenador X**, será mayor que el de un ordenador Y, si tarda **menos tiempo** en ejecutar un programa. Es decir, si su **tiempo de CPU** es menor (por tanto es más rápido)

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-01.png)

* **Ejemplo 1**: Tenemos dos ordenadores A y B que ejecutan el mismo programa. El ordenador A tarda 1 segundo en ejecutarlo, mientras que el ordenador B tarda 2 segundos. ¿Qué ordenador tiene mejor rendimiento?

Puesto que el **ordenador A tarda menos tiempo**, quiere decir que es **más rápido** que el B. No hace falta hacer cálculos para saber que A es mejor que B (en ese caso). Pero vamos a hacerlo usando números, para practicar. **Aplicando la ecuación 1** en ambos ordenadores tenemos:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Ejemplo-01.png)

El rendimiento nunca lo usamos de manera aislada, sino que lo usamos para **comparar computadores** entre sí y saber cuánto es mejor uno que otro. Por ello definimos el **rendimiento relativo** como:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-02.png)

Así, diremos que **el computador X es n veces más rápido que el computador Y** si su **rendimiento relativo es n**. Al calcular el rendimiento relativo, situaremos la **máquina con mejor rendimiento en el numerador** y la **máquina con menor rendimiento en el denominador** para que **n sea mayor o igual a 1** (por convenio)

* **Ejemplo 2**: Calcular el **rendimiento relativo** del ejemplo 1, y decir cuántas veces es más rápida una máquina con respecto a la otra

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Ejemplo-02.png)

Puesto que el **rendimiento es la inversa del tiempo de CPU**, la ecuacion 2 del **rendimiento relativo** se puede escribir también en función del **tiempo de CPU** de las máquinas que se están comparando:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-03.png)

#### Ejercicio de ejemplo

Si el **computador A** ejecuta un programa en **10 segundos** y el **computador B** ejecuta el mismo programa en **15 segundos**, ¿cuanto más rápido es A que B?

* **Solución**: 

Aplicamos directamente la **ecuación 3**, colocando los tiempos que tarda en ejecutarse el programa en cada máquina:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-01.png)


### El reloj del sistema

Todos los **procesadores**, y la mayoría de los **circuitos digitales**, utilizan una **señal digital** de referencia que llamamos **reloj** (o también reloj del sistema)

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/reloj-01.png)

Es una **señal digital periódica**, que alterna entre 1 y 0 (señal cuadrada) a una **frecuencia** determinada. Cada repetición es un **ciclo**, que tiene una **duración** igual al **periodo** de la señal, que es el inverso de la frecuencia. **Dentro del procesador el tiempo se mide en ciclos de reloj**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/reloj-02.png)

 Los **bits** dentro del procesador **se mueven al ritmo** indicado por esta señal. Los **humanos** tenemos un **corazón** que late a unas 70 veces por minuto (Frecuencia cercana a 1Hz). Con cada latido se bombea sangre. Los **procesadores** tiene la **señal de reloj** que **bombea los bits**. Con cada **nuevo ciclo** de reloj (tic) los bits pasan de un elemento a otro dentro del procesador

En esta **animación** se muestra un **corazón bombeando bits** a la frecuencia de 1Hz (Periodo de 1 segundo) hacia un LED. Cuando llega un 1 el LED se enciende, y cuando llega un 0 se apaga. Es un ejemplo visual muy sencillo, pero así es como se mueven los bits dentro del procesador

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/bombeo-animation.gif)

El tiempo dentro del procesador se mide en **ciclos de reloj**. Al ejecutarse un programa, tardará un número determinado de ciclos de reloj. **Multiplicando el número de ciclos por el periodo del reloj** obtenemos el **tiempo de CPU** de ese programa. Como la frecuencia es la inversa del perido, también lo obtenemos **diviendo** el **tiempo de CPU** entre la **frecuencia del reloj**: Ecuación 4

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-04.png)

#### Ejercicios de ejemplo

* **Ejemplo 1**: Un computador funciona a la **frecuencia de 1Ghz**. Se ejecuta programa que tarda **30 ciclos** de reloj. ¿Cuanto tiempo tarda el programa en ejecutarse?)

Aplicando la **fórmula 4** directamente, usando los **30 ciclos** de reloj y la **frecuencia del reloj**, obtenemos que el programa tarda **30ns** en ejecutarse

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-02.png)

* **Ejemplo 2**: El mismo programa anterior se ejecuta en un **computador similar** pero que tiene una **frecuencia de reloj 1.2 Ghz**. El programa sigue tardando 30 ciclos de reloj. ¿Cuanto tiempo tarda en ejecutarse ahora?

Volviendo a aplicar la **fórmula 4** directamente, tenemos que ahora tarda **25ns**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-03.png)

* **Ejemplo 3**: Un programa tarda **10 segundos** en ejecutarse en un **computador A**, que tiene un **reloj de 2GHz**. Estamos ayudando en el diseño de un nuevo **comptuador B**, y queremos que sea capaz de ejecutar el programa en **6 segundos**. El diseñador nos dice que sí se puede subir la frecuencia de reloj, pero que este incremento hará que el computador B requiera **1.2 veces** más ciclos que el A. **Calcula la frecuencia del reloj de B**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-04.png)

### Rendimiento de instrucción

Normalmente **no conocemos** el número todal de **ciclos de reloj** que tarda un programa en ejecutarse. Lo que sí sabemos son las **instrucciones del programa**. Y cada instrucción tarda un número de ciclos de reloj, determinado por la implementación del procesador

El **número total de ciclos** que tarda un programa en ejecutarse se puede calcular multiplicando el **número de instrucciones** por el **número medio de ciclos por instrucción** (CPI). Unas instrucciones requieren más ciclos que otras, por eso se usa su valor medio. **Fórmula 5**:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-05.png)

El **CPI** nos permite **comparar dos CPU** con el **mismo juego de instrucciones** (Misma ISA), pero diferentes implementaciones, ya que el **número de instrucciones** del programa será el mismo

#### Ejemplo

Tenemos **dos implementaciones** del mismo juego de instrucciones. El **ordenador A** tiene un periodo de reloj de **250 ps** y un **CPI de 2.0** para un determinado programa. El **ordenador B** tiene un periodo de reloj de **500 ps** y un **CPI de 1.2** para ese mismo programa. **¿Qué ordenador ejecuta más rápido ese programa y por cuanto?**

**Solución**: El programa es el mismo para los dos ordenadores. No conocemos su número de instrucciones. Lamémoslo **I**. Aplicando la **fórmula 5** obtenemos el número total de ciclos de reloj, en función de I. Y luego aplicamos la **fórmula 4** para calculos los **tiempos de CPU** de cada ordenador y determina cuál es más rápido

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-05.png)

El **ordenador A** ejecuta el programa en **menos tiempo** que el B. Para saber cuánto **más de rápido** es usamos la **fórmula 3** del **rendimiento relativo**:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-06.png)

El **ordenador A** es **1.2 veces más rápido** que el ordenador B

### Fórmula clásica del rendimiento de la CPU  

La fórmula para calcular el **rendimiento** en función del **número de instrucciones**, el **CPI** y el **periodo** (o frecuencia) del reloj es:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Formula-06.png)

Esta **fórmula** es especialmente **importante** porque muestras **los tres factores** clave que afectan al **rendimiento**: El **número de instrucciones**, el número de **ciclos por instruccion** y el **reloj del sistema**

#### Ejemplo

* Un diseñador de compiladores tiene que **decidir** entre **dos secuencias de código** para un computador. El diseñador hardware le ha suministrado los datos sobre el **CPI** de cada uno de los **tipos de instrucciones** de ese computador, clasificados en tres grupos: A, B y C

|     |  A |  B | C |
|-----|----|----|---|
| CPI | 1  | 2  | 3 |
   
Hay dos **secuencias de código**, cada uno con su **número de instrucciones** de cada tipo

| Secuencia de código | Tipo A | Tipo B | Tipo C |
|-----------------|--------|--------|--------|
| 1               |   2    |   1    |   2    |
| 2               |   4    |   1    |   1    |

> a) ¿Qué secuencia de código tiene **más instrucciones**?  
> b) ¿Qué secuencia de código se ejecuta **más rápido**?  
> c) ¿Cual es el **CPI** de cada secuencia? 

* **Solución**:
> a) Hacemos un **recuento de instrucciones**. La **secuencia de código 1** tiene en total 2 + 1 + 2 = **5 instrucciones**. La **secuencia de código 2** tiene 4 + 1 + 1 = **6 instrucciones**

| Secuencia de código | Número de instrucciones |
|--------------------|-------------------------|
|  1                 |  5                      |
|  2                 |  6                      |

> b) Para saber qué secuencia de código es más rápido calculamos el **número de ciclos totales** de cada secuencia de código. Para cada **tipo de instrucción** multiplicamos la **cantidad** por su **CPI**, y lo sumamos todo

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-07.png)

**La secuencia 2** es la más rápida, **¡¡ a pesar de tener más instrucciones !!**

> c) El **CPI de cada secuencia** lo calculamos a partir de la **ecuación 5**, dividiendo el **número total de ciclos** entre el **número de instrucciones**

  ![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-08.png)

La **secuencia de código 2** es más rápida porque tiene un **CPI menor**

### Entendiendo el rendimiento de un programa

El **rendimiento** de un programa depende de estos **4 factores**:

* **Algoritmo**: Determina el **número de líneas** del programa fuente, escrito en un **lenguaje de alto nivel**.  Y por tanto determina el **número de instrucciones**. Unos algoritmos requieren más instrucciones, y otros menos. El algoritmos posiblemente también afecta al **CPI** favoreciendo instrucciones más rápidos o más lentas. Por ejemplo, las divisiones son en general más lentas. Y el algoritmo puede utilizar muchas diviciones. Otro algoritmo utilizará menos

* **Lenguaje de programación**: Un mismo algoritmo se puede implementar en diferentes lenguajes de programación. Según el lenguaje elegido, el **número de instrucciones** que se generarán será diferente. También afecta al **CPI**

* **Compilador**: El **mismo algoritmo** implementado en el **mismo lenguaje** de programación da lugar a diferente **número de instrucciones** del procesador según el compilador utilizado. También el compilador es el que elige a qué instrucciones convertir el código fuente, por lo que afecta también al **CPI**

* **ISA**: El juego de instrucciones afecta a los tres aspectos del rendimiento: **número de instrucciones**, **CPI** y **frecuencia de reloj**

#### Ejemplo

* Una aplicación escrita en JAVA se ejecuta en **15 segundos** en un procesador de un ordenador de escritorio. Se desarrolla **un nuevo compilador** que rebaja el número de instrucciones a un **60%** del anterior, pero el **CPI** se incrementa un factor de **1.1**. ¿Cuanto tarda la aplicación en ejecutarse usando el nuevo compilador?

Los **tiempos de CPU** asociados a los dos compiladores los calculamos con la **ecuación 6**. A partir del TCPU1 del primer compilador despejamos y otenemos una expresión en función del número de instrucciones I1 y el CPI1. El **periodo de Reloj** es **el mismo** en ambas ecuaciones, ya que **el ordenador es el mismo**

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S02/Solucion-09.png)

Por tanto, con el **nuevo compilador** la aplicación tarda **9.9 segundos** en ejecutarse, frente a los **15 segundos** que tardaba con el compilador original

## Lecturas del libro de referencia

Os propongo que leais estas páginas del libro de referencia: "Computer Organization and Design. Hardware/Software interface. Risc-V"

* **Apartado 1.2**: Eight Great Ideas in Computer Architecture (Pag 11-12)  
* **Apartado 1.3**: Below your program (Pag 13-16)  
* **Apartado 1.6**: Performance (Pag 28-40)

## Ejercicios

Ejercicios para practicar los conceptos. Hazlos. Busca qué ecuaciones necesitas. Practica. Una vez hechos comprueba tus resultado con las [soluciones](https://github.com/myTeachingURJC/Arq-computadores-01/wiki/Tema-1:-Soluciones-a-los-ejercicios)

### Ejercicio 1

Se tiene un **procesador P1** que funciona a una **frecuencia de 3 GHz** y tiene un **CPI de 1.5**. ¿Cual es su **rendimiento** medido en **instrucciones por segundo**?

### Ejercicio 2

Se tiene un **procesador P2** que funciona a una **frecuencia de 2.5GHz** y tiene un **CPI de 1.0**. ¿Cual es su **rendimiento** medido en **instrucciones por segundo**?

### Ejercicio 3

Se tiene un **procesador P3** que funciona a una **frecuencia de 4Ghz** y tiene un **CPI de 2.2**:

a) Calcular su **rendimiento** en instrucciones por segundo  
b) Comparar los procesadores P1, P2 y P3 de los apartados anteriores. ¿Cual tiene mejor rendimiento?


### Ejercicio 4

Dado el **procesador P3** del ejercicio 3: **frecuencia de 4Ghz** y un **CPI de 2.2**. Si tarda en ejecutar un cierto programa **10 segundos**:

a) ¿Cuantos ciclos de reloj ha tardado en ejecutar el programa?   
b) ¿Cuantas instrucciones ha ejecutado en total?   

### Ejercicio 5

Seguimos con el procesador **P3** de los ejercicios 3 y 4. Queremos que la ejecución del programa indicado en el ejercicio 4 se **reduzca** en un **30%**, pero esto genera un **incremento del 20%** en el **CPI**. ¿Cual debe ser la nueva **frecuencia de reloj** para conseguir esta reducción del **tiempo de ejecución**?

# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos

 * Gráfica de la Ley de Moore. De Seofilo - http://seofilo.com/que-es-la-ley-de-moore/, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=74321614

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)