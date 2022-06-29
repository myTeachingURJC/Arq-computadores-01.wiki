![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen convocatoria Extraordinaria: 2022-06-29. GISAM

* **Tiempo**: 2h 
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual
* **Objetivo**:
  *  Resolver el problema de examen de la convocatoria ordinadira de GISAM, con fecha 2022/Junio/29
  
## Contenido

* [Enunciado](#enunciado)  
  * [Pregunta 1: (2.5 puntos): Rendimiento](#pregunta-1-25-puntos-rendimiento)  
  * [Pregunta 2: (2.5 puntos): Repertorio de instrucciones](#pregunta-2-25-puntos-repertorio-de-instrucciones)  
  * [Pregunta 3: (2.5 puntos): Circuitos lógicos](#pregunta-3-25-puntos-circuitos-l%C3%B3gicos)  
  * [Pregunta 4: (2.5 puntos): NanoRisc-V](#pregunta-4-25-puntos-nanorisc-v)  
* [Solución comentada](#soluci%C3%B3n-comentada) 
  * [Pregunta 1: Rendimiento](#pregunta-1-rendimiento)  
  * [Pregunta 2: Repertorio de instrucciones](#pregunta-2-repertorio-de-instrucciones)  
  * [Pregunta 3: Circuitos lógicos](#pregunta-3-circuitos-l%C3%B3gicos)  
  * [Pregunta 4: NanoRISC-V](#pregunta-4-nanorisc-v)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual

### Pregunta 1 (2.5 puntos): Rendimiento 

Tenemos 3 computadores diferentes, A, B y C, y queremos comparar su rendimiento. Para ello escribimos un **programa de prueba** en un **lenguaje de alto nivel**, que traducimos al ensamblador de cada procesador mediante sus correspondientes compiladores

En la documentación técnica de cada computador encontramos esta información:

| Computador | Frecuencia (GHZ) | CPI |
|------------|------------------|-----|
| A          |  1               | 1   |
| B          |  1.5             | 1.2 |
| C          |  2               | 1.3 |

Al compilar el programa de pruebas para cada computador, se obtienen programas ejecutables (en código máquina) con el siguiente número de instrucciones:

| Compilador | Numero de instrucciones |
|------------|-------------------------|
| A          |   600                   |
| B          |   700                   |
| C          |   800                   |

Responde a las siguientes preguntas:

* a) Calcula el número de ciclos de reloj totales que tarda cada computador en ejecutar el programa de pruebas (0.5)
* b) Si sólo tuviésemos en cuenta el número de ciclos totales, ¿Qué computador tendría elegirías? (0.5)
* c) Calcula el tiempo de CPU total que tarda cada computador en ejecutar el programa de pruebas (0.5)
* d) A partir de los datos obtenidos en los apartados anteriores, indica qué computador es el más rápido, y cuánto más rápido es uno sobre el otro (0.5)
* e) Suponiendo que no podemos modificar ni el CPI y ni la frecuencia de cada computador, ¿Cómo podríamos mejorar los resultados del computador C? (0.5)

## Pregunta 2 (2.5 Puntos): Repertorio de instrucciones

Un computador tiene una **arquitectura registro-memoria**, con **16 registros** de propósito general de **64 bits**, denotados por x0 - x15. Las direcciones de memoria son de 64 bits y las variables almacenadas en memoria son palabras de 64 bits también. El fabricante nos proporciona el formato de las instrucciones store, add (suma) y sub (resta) 

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-01-10-Examen-ASA2/P2.png)

La operación de suma realiza la operación: Reg = Reg + dato, y la de resta: Reg = Reg - dato. El ensamblador acepta esta sintáxis para las instrucciones:

* add reg, dir
* sub reg, dir
* store reg, dir

En memoria están almacenadas tres variales, que denotaremos por w, y, z. Se quiere hacer la operación f = w + y - z , dejando el resultado en la variable de memoria f. Supón que los registros del computador B están inicialmente a 0

* a) Escribe un fragmento de programa en el ensamblador de este computador que realice esta operación (0.5)
* b) Calcula el número de accesos totales a memoria que se realizan, indicando cuáles son de lectura y cuáles de escritura (0.5)
* c) Calcula el tráfico total en bytes que se intercambian el procesador y la memoria principal (1)
* d) Supón que las variables w,y,z y f están situadas consecutivamente en la memoria, a partir de la dirección **0x000000102A00E00**, escribe el código máquina del programa del apartado a) (Escribe las instrucciones en hexadecimal) (0.5)

## Pregunta 3 (2.5 Puntos): Circuitos lógicos

Dado el siguiente circuito

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-01-10-Examen-ASA2/P3.png)

* a) Explica brevemente la estructura y componentes de este circuito (0.5)
* b) Calcula el retardo de la parte combinacional (0.5)
* c) Calcula la frecuencia máxima de funcionamiento a la que podría funcionar (0.5)
* d) Si inicialmente todas las señales están a 0, indica el valor del registro transcurridos 3 ciclos de reloj. La señal Sel está todo el tiempo a 0 y el valor inicial del registro es 0 (0.5)
* e) ¿Qué ocurre cuando Sel se pone a 1 durante varios ciclos de reloj? (0.5)


## Pregunta 4 (2.5 Puntos): NanoRisc-V

Se ha construido el procesador NanoRISC-V monociclo cuyo esquema se muestra en la figura. El ingeniero Hardware nos ha proporcionado los siguientes datos sobre los componentes usados:

| Componente                | Retardo |
|---------------------------|---------|
|  Memoria de instrucciones | 170ps   |
|  Sumador                  | 20ps    |
|  ALU                      | 50ps    |
|  Memoria de datos         | 200ps   |
|  Banco de registros       | 80ps    | 
|  Multiplexores            | 10ps    |

Para el resto de componentes supondremos que su retardo es despreciable por lo que asumiremos un valor de 0

* a) Calcular el retardo de cada una de las fases: Fetch, Decodificación, Ejecución, Acceso a memoria y WriteBack para las instrucciones addi, ld, sd y beq (1 pto)

| Instrucción | Fetch | Decod | Ejecución | Memoria | WriteBack |
|-------------|-------|-------|-----------|---------|-----------|
| addi        |       |       |           |         |           |
| ld          |       |       |           |         |           |
| sd          |       |       |           |         |           |
| beq         |       |       |           |         |           |

* b) Indicar cuál es la instrucción crítica y calcular la frecuencia máxima de funcionamiento (0.5)

* c) Queremos mejorar el rendimiento utiliando segmentación. ¿Cual será la nueva frecuencia maxima del procesador? (0.5)

* d) Si tenemos un programa de prueba formado únicamente por una instrucción, ¿Cuánto ciclos de reloj tardará el procesador segmentado en ejecutarla? (0.5)

### Figura del Risc-V Monociclo

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-01-10-Examen-ASA2/P4-monociclo.png)


## Solución comentada

En estas soluciones se ha puesto lo que se supone que un **estudiante con conocimientos suficientes** debería escribir para tener la respuesta correcta: el **resultado** y la **justificación** de ese resultado. Además, se han incluido **comentarios adicionales**, que no serían parte de la solución, para aclarar conceptos y ayudar en la asimilación del conocimiento cuando se estén preparando los exámenes. También se incluyen algunos de los **razonamientos** y **decisiones** que tiene que tomar el estudiante y que deben ocurrir en su cabeza 

### Pregunta 1: Rendimiento 

* a) Calcula el número de ciclos de reloj totales que tarda cada computador en ejecutar el programa de pruebas (0.5)

Hay que multiplicar los CPI de cada computador con el número de intrucciones que tiene su programa ejecutable:

| Computador |  CPI | Instrucciones |Ciclos de reloj totales |
|------------|------|---------------|------------------------|
|  A         | 1    |  600          | 600                    |
|  B         | 1.2  |  700          | 840                    |
|  C         | 1.3  |  800          | 1040                   |


* b) Si sólo tuviésemos en cuenta el número de ciclos totales, ¿Qué computador tendría elegirías? (0.5)

Si sólo disponemos de ese dato, el computador que mejores valores presenta es el A, ya que es el que tarda menos ciclos de reloj. Por supuesto esta medida es engañosa. Necesitamos más información para determinar de verdad cuál es el que tiene mejor rendimiento

* c) Calcula el tiempo de CPU total que tarda cada computador en ejecutar el programa de pruebas (0.5)

Hay que multiplicar los ciclos totales que tarda el programa por el periodo de reloj de cada computador

Tcpu = Ciclos / Freq

| Computador | Ciclos | Freq (GHZ) |  Ciclos/Freq (ns) |
|------------|--------|------------|-------------------|
|  A         | 600    |  1         |  600              |
|  B         | 840    |  1.5       |  560              |
|  C         | 1040   |  2         |  520              |

* d) A partir de los datos obtenidos en los apartados anteriores, indica qué computador es el más rápido, y cuánto más rápido es uno sobre el otro (0.5)

El computador más rapido es el C, ya que es el que menos tiempo tarda en ejecutar el programa de pruebas (520ns). Para saber cuánto más rápido es con respecto a los otros computadores utilizamos el rendimiento relativo:

n1 = RendC/RendA = TcpuA / TcpuC = 600 / 520 = 1.15 (aprox)
n2 = RendC/RendB = TcpuB / TcpuC = 560 / 520 = 1.08 (aprox)

El computador C es aproximadamente 1.15 veces más rápido que el A, y 1.08 veces más rápido que el B

* e) Suponiendo que no podemos modificar ni el CPI y ni la frecuencia de cada comptuador, ¿Cómo podríamos mejorar los resultados del computador C? (0.5)

Podemos mejorar su rendimiento tocando la partes software: el compilador. Si optimizamos el compilador para que produzca menos instrucciones en su salida, bajará el número de ciclos totales y por tanto el tiempo de ejecución

### Pregunta 2: Repertorio de instrucciones

**COMENTARIOS**: Como siempre, hay que leer el enunciado detenidamente, y dedicar unos minutos a pensar sobre él, antes de empezar a contestar las preguntas. Como este computador tiene una arquitectura **registro-memoria**, dispondrá de instrucciones en las que alguno de los operandos se encuentren en memoria. Y efectivamente, viendo las instrucciones `add`, `sub` y `store` que nos definen, el segundo operando en todas ellas hace referencia a memoria

* a) Escribe un fragmento de programa en el ensamblador de este computador que realice esta operación (0.5)

Para realizar la operación pedida: `f = w + y - z` podemos elegir el registro que queramos, por ejemplo el x1:

```asm
add x1, w   #-- x1 = 0 + w
add x1, y   #-- x1 = x1 + y
sub x1, z   #-- x1 = x1 - z
store x1, f #-- Almacenar x1 en f
```

* b) Calcula el número de accesos totales a memoria que se realizan, indicando cuáles son de lectura y cuáles de escritura (0.5)

Las instrucciones están en memoria, por lo que para ejecutar cada una de ellas hay que leerla primero de memoria. Por tanto habrá 4 accesos de lectura para leer las instrucciones.

Al ejecutar las instrucciones add y sub, hay un acceso a memoria, para leer la variable indicada. En la instrucción estore hay 1 acceso de escritura

  * Número de accesos de lectura = 4 + 3 = 7
  * Número de accesos de escritura = 1
  * Total número de accesos a memoria: 8


* c) Calcula el tráfico total en bytes que se intercambian el procesador y la memoria principal (1)

A partir del formato de las instrucciones, vemos que tienen un tamaño de 72 bits (9 bytes). El tráfico generado para la lectura de las instrucciones es de 4 * 9 = 36 bytes.  Las variables de memoria son de 64 bits (8 bytes). En todas las instrucciones se lee o escribe una variable, por lo que se transfieren 4 * 8 = 32 bytes

Por tanto, el tráfico total es de: 36 + 32 = **68 bytes**


d) Supón que las variables w,y,z y f están situadas consecutivamente en la memoria, a partir de la dirección **0x0000000102A00E00**, escribe el código máquina del programa del apartado a) (Escribe las instrucciones en hexadecimal) (0.5)

Instrucción: add x1, w:  Opcode: 0x1, x1=0x1, w=0x000000102A00E00. Siguiendo el formato de la instrucción, se codifica así: 0x000000102A00E0011

Repetiendo para todas las instrucciones tenemos que el **código máquina** es:

```
0x0000000102A00E0011
0x0000000102A00E0811
0x0000000102A00E1012
0x0000000102A00E1813
```

### Pregunta 3: Circuitos lógicos

* a) Explica brevemente la estructura y componentes de este circuito (0.5)

El circuito está formado por la conexión en anillo de un registro de 16 bits (parte secuencial) con otro circuito combinacional, que a su vez está dividido en un sumador de 16 bits y un multiplexor (ambos combinacionales)

* b) Calcula el retardo de la parte combinacional (0.5)

El retardo de la parte combinacional lo determina el camino que va desde la salida del registro hasta llegar otra vez a su entrada: 2ns (sumador) + 2ns (mux) = 4ns

* c) Calcula la frecuencia máxima de funcionamiento a la que podría funcionar (0.5)

Para el cálculo de la frecuencia máxima tenemos que calcular el tiempo mínimo que transcurre desde que hay un dato estable en la entrada del registro hasta que llega un nuevo dato estable. Este tiempo es de: 4ns + 12ns = 16ns. Por tanto, la frecuencia máxima de funcionamiento es de: 1 / 16ns = 62.5Mhz


* d) Si inicialmente todas las señales están a 0, indica el valor del registro transcurridos 3 ciclos de reloj. La señal Sel está todo el tiempo a 0 y el valor inicial del registro es 0 (0.5)

Como la señal sel está a 0, lo que llega a la entrada del registro es su propio valor incrementado en dos unidades (configuración típica en anillo). Por tanto, en el primer ciclo se captura un 2, en el segundo un 4 y en el tercero habrá un 6

* e) ¿Qué ocurre cuando Sel se pone a 1 durante varios ciclos de reloj? (0.5)

  Cuando sel se pone a 1, lo que llega a la entrada del registro es un 8, por lo que el registro se carga con ese valor inicial. Mientras sel valga 1, el registro valdrá 8. Al ponerse sel a 0 de nuevo la cuenta continúa (pero esta vez empezando en 8)

### Pregunta 4: NanoRisc-V

* a) Calcular el retardo de cada una de las fases: Fetch, Decodificación, Ejecución, Acceso a memoria y WriteBack para las instrucciones addi, ld, sd y beq (1 pto)

El retardo de la fase Fetch lo determina la memoria de instrucciones. Fetch: 170ps. Es el mismo para todas las instrucciones

El retardo de la fase de decodificación está dado por el acceso al banco de registros (80ps) y el multiplexor del operando 2 de la alu (10ps): Total: 90ps

El retardo de la fase de ejecución está dado exclusivamente por la Alu: 50ps

El retardo de la fase de acceso a memoria lo determina la memoria de datos: 200ps

El writeback es de 0 para sd. La instrucción de addi realiza una escritura en el banco de registros, y hay que tener en cuenta el retardo del multiplexor de la entrada de datos (10ps). Lo mismo ocurre con load, que también escribe en el banco de registros (10ps). Para la instrucción beq hay que tener en cuenta el retardo del multiplexor y el del sumador (10ps + 20ps = 30ps)

  * Instrucción **addi**:
    * Fetch: 170 ps, Decod: 90 ps, Ejec: 50ps,  WB: 10ps Total: **320 ps**
  * Instrucción **ld**:
    * Fetch: 170ps, Decod: 90 ps, Ejec: 50ps, Mem: 200ps. WB: 10ps Total: **520 ps**
  * Instrucción **sd**:
    * Fetch: 170ps, Decod: 90 ps, Ejec: 50ps, WB: 0. Total: **310 ps**
  * Instrucción **beq**:
    * Fetch: 170ps, Decod: 90 ps, Ejec: 50ps, WB: 30 ps. Total: **340 ps**


* b) Indicar cuál es la instrucción crítica y calcular la frecuencia máxima de funcionamiento (0.5)

La instrucción crítica es la que tarda más tiempo en ejecutarse. Es la de load, con un retardo de 520ps. Por tanto, será la instrucción que determina la frecuencia máxima de funcionamiento del procesador: 1 / 520ps = 1.92Ghz (aprox.)

* c) Queremos mejorar el rendimiento utiliando segmentación. ¿Cual será la nueva frecuencia maxima del procesador? (0.5)

Para segmentarlo hay que utilizar como frecuencia la de la etapa más crítica, que es la de acceso a memoria (200ps). Por tanto, la nueva frecuencia será 1 / 200ns = **5Ghz**

* d) Si tenemos un programa de prueba formado únicamente por una instrucción, ¿Cuánto ciclos de reloj tardará el procesador segmentado en ejecutarla? (0.5)

  La versión segmentada está formada por 5 etapas, y cada etapa se ejecuta en un ciclo de reloj. En total la instruccion tarda 5 ciclos de reloj

### Figura del Risc-V Monociclo

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-01-10-Examen-ASA2/P4-monociclo.png)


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