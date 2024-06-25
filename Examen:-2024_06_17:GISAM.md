![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen convocatoria Extraordinaria: 2024-06-17. GISAM

* **Tiempo**: 2h 
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (internet)
* **Objetivo**:
  * Resolver el problema de examen de la convocatoria ordinadira de GISAM, con fecha 2024/Junio/17
  
## Contenido

* [Enunciado](#enunciado)  
  * [Pregunta 1: (2.5 puntos): Rendimiento](#problema-1-25-ptos-rendimiento)  
  * [Pregunta 2: (2.5 puntos): Repertorio de instrucciones](#problema-2-25-ptos-ordenacionalineaientodireccionamiento)  
  * [Pregunta 3: (2.5 puntos): Circuitos lógicos](#pregunta-3-25-puntos-circuitos-l%C3%B3gicos)  
  * [Pregunta 4: (2.5 puntos): NanoRisc-V](#problema-4-25-ptos-computador-nanoriscv)  
* [Solución al examen](#soluci%C3%B3n-al-examen)  
  * [Pregunta 1: Rendimiento](#problema-1-25-ptos-rendimiento-1)  
  * [Pregunta 2: Repertorio de instrucciones](#problema-2-25-ptos-ordenacionalineaientodireccionamiento-1)  
  * [Pregunta 3: Circuitos lógicos](#pregunta-3-25-puntos-circuitos-l%C3%B3gicos-1)  
  * [Pregunta 4: NanoRISC-V](#problema-4-25-ptos-computador-nanoriscv-1)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual

### Problema 1 (2.5 ptos): Rendimiento

Nuestro jefe de proyecto nos pide que seleccionemos entre dos procesadores, **P1** y **P2**, para determinar **cuál es el más apropiado** para el proyecto. Disponemos de un **programa de prueba** que realiza ciertos cálculos. Este programa debe tardar como máximo **20 ms** en ejecutarse en el procesador elegido, o de lo contrario no nos servirá. El **60%** de las instrucciones son de multiplicación, y el **40%** restante son de los demás tipos

Los fabricantes de los procesadores P1 y P2 nos proporcionan la siguiente información, relativa a los ciclos que tarda cada tipo de instrucción, y la frecuencia máxima de funcionamiento

| Procesador   |  Multiplicacion | Resto de Instrucciones | Freq    |
|--------------|-----------------|----------------------- |---------|
|P1            |    5 ciclos     |     1 ciclo            | 200 Mhz |
|P2            |    2 ciclos     |     1 ciclo            | 160 Mhz |

Sabemos que el programa de prueba tiene un total de **2 millones de instrucciones**

Se pide:

a) (0.5 ptos) Calcular el CPI del procesador P1 al ejecutar el programa de prueba

b) (0.5 ptos) Calcular el tiempo que tarda P1 en ejecutar el programa de prueba

c) (0.5 ptos) Calcular el CPI del procesador P2 al ejecutar el programa de prueba

d) (0.5 ptos) Calcular el tiempo que tarda P1 en ejecutar el programa de prueba

e) (0.5 ptos) ¿Qué procesador elegirías para el proyecto?

Debes **justificar** TODAS las respuestas


### Problema 2 (2.5 ptos): Ordenacion/alineaiento/direccionamiento

Tenemos un computador de 32-bits que dispone de 8 registros de propósito general (t0-t7). La anchura de la memoria es de 32-bits.  La ordenación que usa es **Little-endian**. Para acceder a los datos de la memoria utiliza un direccionamiento **directo**. Puede acceder tanto a datos alineados como no alineados. Estas son algunas de las instrucciones disponibles:

* `lb rd, dir`: Leer el byte que hay en la dirección dir y guardarlo en el registro rd
* `lh rd, dir`: Leer la media palabra que hay en la dirección dir y guardarla en el registro rd
* `lw rd, dir`: Leer la palabra que hay en la dirección dir y guardarla en el registro rd

Este es el contenido de la memoria, a partir de la dirección 0xA0000000. Todos los valores están en hexadecimal

| Dirección      | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|----------------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0xA0000000     |00 |11 | 22|33 |44 |55 |66 | 77| 88| 99| AA| BB|CC |DD |EE | FF|
| 0xA0000010     |40 |50 | 60|70 |80 |90 |A0 | B0| C0| D0| E0| F0|10 |20 |30 | 40| 


Resuelve los siguientes apartados, calculando el resultado y justificando cómo lo has obtenido

**a)** (0.5 ptos) Indica el valor de los registros t1 y t2 al ejecutar estas instrucciones

```asm
lb t1, 0xA000000A
lb t2, 0xA000001A
```

**b)** (0.5 ptos) Indica el valor de los registros t3 y t4 al ejecutar estas instrucciones

```asm
lh t3, 0xA00000000
lh t4, 0xA00000010
```

**c)** (0.5 ptos) Indica el valor de los registros t5 y t6 al ejecutar estas instrucciones

```asm
lw t5, 0xA00000000
lw t6, 0xA0000000E
```

**d)** (0.5 ptos) Indica el número de accesos a memoria de esta instrucción para leer el dato

```asm
lb t1, 0xA000000A
```

**e)** (0.5 ptos) Indica el número de accesos a memoria de esta instrucción para leer el dato

```asm
lw t6, 0xA0000000E
```

### Pregunta 3 (2.5 Puntos): Circuitos lógicos

Tenemos el siguiente circuito digital

![](https://github.com/myTeachingURJC/Arq-computadores-01/blob/main/wiki/Examenes/2024-06-17-Extra-ASA2/Problema-03-dibujo.png)

Responde a las siguientes preguntas:

**a)** (0.5 ptos) Indica cuál es la parte combinacional de este circuito y qué retardo tiene

**b)** (0.5 ptos) Indica cuál es la parte secuencial de este circuito y qué retardo tiene

**c)** (0.5 ptos) Indica el retardo total del circuito completo

**d)** (0.5 ptos) Calcula la frecuencia máxima de funcionamiento de este circuito

**e)** (0.5 ptos) Si inicialmente el registro tiene un valor de 0, y la señal `cnt` tiene un valor de 1 (ciclo 0), indica el valor de la señal `out` durante los 3 siguientes ciclos de reloj (ciclos 1, 2 y 3)



### Problema 4 (2.5 ptos): Computador nanoRiscV

Tenemos un **computador nano-RISCV** como el mostrado en la siguiente figura

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-05-06-Parcial3-Robotica/Problema-dibujo.png)

El retardo de lectura de la memoria ROM es de **20ns**. La memoria RAM tiene un retardo de lectura de 30ns y de 20ns para la escritura.

También se conocen los retardos de las siguientes fases, que son iguales para todas las instrucciones:

* **Decodificación**: 5 ns
* **Ejecución**: 5 ns
* **Write-back**: 0ns

Las fases de Fetch y acceso a memoria están determinadas por los retardos de las memorias utilizadas

El resto de retardos se consideran despreciables (0 ns)


**Se pide**:

**a)** (0.6 ptos) Calcula cuál es el retardo de la fase de Fetch  
**b)** (0.6 ptos) Calcula el tiempo que tardan las instrucciones de tipo R  
**c)** (0.6 ptos) Calcula el tiempo que tarda la instrucción ld  
**d)** (0.7 ptos) Calcula la frecuencia máxima de funcionamiento de este computador  


## Solución al examen

### Problema 1 (2.5 ptos): Rendimiento

**a)** Para obtener el CPI del P1 al ejecutar el programa basta con calcular la media de los ciclos. Sabemos que el 60% de las instrucciones tardan 5 ciclos y que el 40% restante 1 ciclo, en media tardarán:

    CPI1 = 0.6 * 5 + 0.4 * 1 = 3.4

**b)** El tiempo que tarda P1 en ejecutar el programa es su tiempo de CPU. Lo calculamos utilizando la ecuación clásica del rendimiento:

Tcpu1 = (I * CPI1) / F1, siendo I = 2 millones de instrucciones y F1 = 200Mhz
Tcpu1 = (2*10^6 * 3.4) / (200 * 10^6) = 0.034 s = 34 ms

No nos lo piden en este apartado, pero ya vemos que el P1 NO cumple con lo necesario para el proyecto: tarda más de 20 ms en ejecutar el programa. NO nos sirve

**c)** Repetimos los cálculos para P2:

  CPI2 = 0.6 * 2 + 0.4 * 1 = 1.6

**d)** Recalculamos el tiempo de CPU para P2

  Tcpu2 = (I * CPI2) / F2, siendo I = 2 millones de instrucciones y F1 = 160Mhz
  Tcpu2 = (2*10^6 * 1.6) / (160 * 10^6) = 0.02 s = 20 ms
 

**e)** Hay que elegir el **procesador P2**, que es el que cumple con los requisitos pedidos: ejecutar el programa de pruebas en como máximo 20ms. P2 lo hace (aunque por los pelos). El procesador P1 tarda más de 20 ms, por lo que NO nos vale (¡P2, te elijo a tí!)



### Problema 2 (2.5 ptos): Ordenacion/alineaiento/direccionamiento

**a)**

En ambas instrucciones se lee un byte, por lo que no afecta el tipo de ordenación. Los valores de los registros son:

* t1 = 0xAA (Byte en la posición 0xA000000A)
* t2 = 0xE0 (Byte en la posicion 0xA000001A)

**b)** 

En estas instrucciones se leen medias palabras (2 bytes), por lo que la ordenación sí afecta. Como es Little endian, el byte situado en la dirección menor será el de menor peso

* t3 = 0x1100 (Media palabra a partir de la dirección 0xA0000000, con ordenación little endian)
* t4 = 0x5040 (Media palabra a partir de la dirección 0xA0000010, con ordenación little endian)

**c)**

En estas instrucciones se leen palabras (4 bytes), por lo que la ordenación sí afecta. Como es Little endian, el byte situado en la dirección menor será el de menor peso

* t5 = 0x33221100 (Palabra a partir de la dirección 0xA0000000, con ordenación little endian)
* t6 = 0x5040FFEE (Palabra a partir de la dirección 0xA000000E, con ordenación little endian)

**d)**  

Como se trata de la lectura de 1 byte, el concepto de alineación no afecta. Sólo se necesita 1 acceso para leer este byte

**e)**

La instrucción lee una palabra (4 bytes). Pero como la dirección NO está alineada, hay que realizar 2 accesos a memoria. Uno para leer la palabra situada en la dirección alineada anterior (0xA00000C), y otro para leer la palabra en la dirección alineada posterior (0xA0000010)


### Pregunta 3 (2.5 Puntos): Circuitos lógicos

**a)** Este cicuito está formado por dos elementos: un registro de 8 bits (secuencial) y un sumador de 2 operandos de 8 bits (combinacional). La parte combinacional es este circuito sumador, que tiene un retardo de 2 ns

**b)** La parte secuencial del circuito es el registro de 8 bits, que tiene un retardo de 6 ns

**c)** Se trata de la conexión en cascada de un circuito secuencial con otro combinacional, por tanto el retardo total es la suma de ambos retardos: 6 ns + 2 ns = 8 ns

**d)** La frecuencia máxima de este circuito es la inversa del retardo mínimo del circuito, calculado en el apartado anterior. Fmax = 1 / Tmin = 1 / 8 ns = 125 Mhz

**e)** En el ciclo 0, la señal cnt vale 1, y el valor el registro es de 0 (situación inicial).  El valor en el siguiente ciclo (ciclo 1) será el valor del contador en el ciclo 0 (0) al que se le suma 4. Como cnt está a '1', este valor se captura en el siguiente ciclo. Esto se repite en el resto de ciclos obteniéndose una de cuenta de 4 en 4: 0, 4, 8, 12...

Por tanto, en los ciclos 1,2 y 3, el valor de out será de 4, 8 y 12 respectivamente

### Problema 4 (2.5 ptos): Computador nanoRiscV

 **a)** En la fase de Fetch es donde se cargan las instrucciones de la memoria ROM. Su retardo está determinado por el retardo de **lectura de la memoria ROM** que es de **20ns**. El resto de retardos es cero, por tanto:

Retardo Fetch = 20 ns


**b)** En el caso de las instrucciones de **tipo R**, que en el nano-RISC son *add*, *sub*, *and* y *or*, NO hay fase de acceso a memoria. Los retardos de estas instrucciones están datos por:

retardo_R = R_fetch + R_decodificación + R_ejecución + R_memoria + R_writeback = 20ns + 5ns + 5ns + 0ns + 0ns = **30ns**

**c)** La instrucción *ld* además de los retardos anteriores (que en este ejemplo son iguales para todas las instrucciones) tenemos el retardo debido a la lectura de los datos de la memoria RAM, que es de 30ns. Por tanto, el retardo de ls es de 20ns + 5ns + 5ns + 30ns + 0ns = **60ns**

**d)** Para calcular la frecuencia máxima necesitamos conocer el caso peor (la instrucción más lenta). La instrucción de *beq* y de *sd*, en este problema, tienen los mismos retrasos que las instrucciones R

La escritura en la memoria RAM tarda 20ns, pero se realiza en paralelo con las fases de fetch y decodifación por lo que no forma parte del retardo del ciclo actual

Por ello, la instrucción que más tarda es **ld**, y por ello, la frecuencia máxima está dada por **fmax** = 1 / 60ns = **16.7 MHZ** (aprox).


# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)