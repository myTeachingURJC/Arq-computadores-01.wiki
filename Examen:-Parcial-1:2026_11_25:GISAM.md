![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2026-11-25. GISAM

* **Tiempo**: 30 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S5-S8
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 ptos)](#test-5-ptos)  
  * [Problema (5 ptos)](#problema-5-ptos-rendimiento)  
* [Evaluación](#evaluaci%C3%B3n)  
* [Solución al problema](#soluci%C3%B3n-al-problema)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Tiene dos partes: **Test** y un **problema**

### Test (5 ptos)

* Realizado a través de Aula virtual
* 10 preguntas tipo test
* Las respuesats incorrectas restan un 25% del valor de la pregunta
* Solución disponible en Aula virtual

### Problema (5 ptos): Ordenacion/alineamiento/direccionamiento

Tenemos un computador de 32 bits que dispone de 32 registros de propósito general (x0 a x31). La anchura de memoria es de 32 bits. La ordenación que usa es big endian. Para acceder a los datos de la memoria utiliza un **direccionamiento indirecto**. Puede acceder tanto a datos alineados como no alineados. Estas son algunas de las instrucciones disponibles:

* `li rd, valor`: Carga del valor inmediato en el registro rd
* `addi rd, rs, valor`: Suma el valor del registro rs más valor y lo almacena en el registro rd
* `lb rd, (rs1)`: Leer un byte de memoria y guardarlo en rd
* `lh rd, (rs1)`: Leer una media palabra de memoria y guardarla en rd
* `lw rd, (rs1)`: Leer una palabra de memoria y guardarla en rd
* `sb rs1, (rs2)`: Almacenar en memoria el byte que hay en rs1
* `sh rs1, (rs2)`: Almacenar en memoria la media palabra que hay en rs1
* `sw rs1, (rs2)`: Almacenar en memoria la palabra que hay en rs1

Este es un volcado de la memoria, correspondiente a las direcciones que comienzan en 0xFEC0 y 0xFED0. Los valores están en HEXADECIMAL.

| Dirección | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0xFEC0** | `2A` | `2B` | `2C` | `2D` | `A2` | `A2` | `A3` | `A4` | `AA` | `BB` | `CC` | `DD` | `A0` | `1F` | `1E` | `1A` |
| **0xFED0** | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` | `00` |

**Se pide:**

**a)** (1 punto) Indicar el valor de los registros x5 y x6 al ejecutarse estas instrucciones secuencialmente:

```asm
li x1, 0xFEC6
lb x5, (x1)
li x2, 0xFEC2
lh x6, (x2)
```

**b)** (1 punto) Indicar el valor de los registro x7 y x8 al ejecutarse estas instrucciones secuencialmente

```asm
li x3, 0xFECB
lw x7, (x3)
li x4, 0xFEC8
lw x8, (x4)
```



**c)** (2 puntos) Cuando se termina de ejecutar secuencialmente todas las instrucciones, indica el volcado de memoria final desde la dirección 0xFED0 a la 0xFEDF


```asm
li x1, 0xFED0
li x11, 0x22
sb x11, (x1)

li x2, 0xFED2
li x12, 0x2023
sh x12, (x2)

li x3, 0xFED4
li x13, 0xCAFEBACA
sw x13, (x3)

li x4, 0xFEDB
li x14, 0x1A2B3C4D
sw x14, (x4)
```


**d)** (1 punto). Indica el número de accesos al segmento de datos que realizan las instrucciones de store del apartado c


## Evaluación

Los apartartados se evalúan de manera independiente. Se divide en dos partes: La justificación (0.5) y el resultado final (0.5)

### Justificación (0.5)

La solución tiene que estar justificada de forma **directa**, **precisa** y **concisa**. 
* **Directa**: Usa el camino más corto para llegar a la solución
* **Precisa**: Usa el lenguaje técnico aprendido en la asignatura. Usa la nomenclatura dada y Define claramente la que añadas para cada término de las ecuaciones usadas, sin ambiguedad
* **Concisa**: Tienes que ir al grano. Aporta sólo el texto y los datos estrictamente necesarios para entender la justificación

La justificación indica de dónde ha salido el resultado final. Debes mencionar los datos de partida y qué ecuaciones o cálculos realizas para llegar a la solución

Estos son algunos de los errores que restan puntos
* Redundancia. Enunciado repetido (-0.2). No debes volver a escribir el enunciado ni el apartado. Con indicar el número de apartado que se resuelve es suficiente
* Rodeo. Hay una forma más directa para obtener la solución (-0.2). Siempre debes elegir el camino más directo para llegar a la solución 
* Nomenclatura no definida (-0.2). Utilizas un término no definido (ni tampoco es el habitual en la asignatura)
* Redundancia en unidades (-0.2). Hay conceptos que ya incluyen la unidad, como por ejemplo CPI (no hay que repetirla)
* No indicas explícitamente el nombre de lo que estás calculando (-0.2). Si estas calculando por ejemplo el tiempo de cpu, menciónalo explícitamente
* Notación ambigua (-0.2). Usas un término para denotar un concepto, cuando normalmente se usa de otra manera (Por ejemplo usar T para indicar el tiempo de cpu, cuando T se suele usar para referirse al periodo del reloj)
* Lenguaje poco preciso (-0.2)
* Lenguaje poco directo (-0.2)
* Justificación no concisa (-0.2)

### Resultado numérico (0.5)

El resultado obtenido sólo será evaluado si hay una justificación. En caso de no haberla, la puntuación es de 0. Estos son algunos de los errores que restan puntos:

* No hay justificación (-0.5)
* Resultado incorrecto (-0.5)
* No utilizas los prefijos G, M, K, m, µ, n, p (-0.2)
* Solución no aproximada (-0.2). Usa los decimales justos para abordar el problema, aproximando el resultado final
* No indicas explícitamente que lo calculado es una aproximación (-0.2). Has hecho una aproximación sin mencionarlo
* Dato incorrecto (-0.2)
  

## Solución al problema

Como la ordenación es big-endian, el primer byte que se lee o escribe (que está en la dirección menor) siempre es el de mayor peso

**a)**

`x5 = 0xA3`. Lectura del byte de la dirección 0xFEC6. No aplica ordenación ni alineación

`x6 = 0x2C2D`. Lectura de una media palabra de 0xFEC2. Big-endian

**b)**  

`x7 = 0xDDA01F1E`. Lectura de una media palabra de 0xFECB. Big-endian

`x8 = 0xAABBCCDD`. Lectura de una media palabra de 0xFEC8. Big-endian

**c)** 

Este es el volcado de memoria:

| Dirección | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0xFED0** | `22` | `00` | `20` | `23` | `00` | `00` | `00` | `00` | `CA` | `FE` | `BA` | `1A` | `2B` | `3C` | `4D` | `00` |

NOTA: En la dirección 0xFECB primero se escribre 'CA' pero luego se sobreescribe con '1A', por lo que en el volcado final aparece '1A'

* Escritura del byte 0x22 en 0xFED0. No aplica ordenación ni alineamiento
* Escritura de la media palabra 0x2023 en 0xFED2. Ordenación big-endian
* Escritura de la palabra 0xCAFEBACA en 0xFED8. Ordenación big-endian
* Escritura de la palabra 0x1A2B3C4D en 0xFEDB. Ordenación big-endian
* El resto de posiciones contienen su valor original: 0x00


**d)**  
* sb x11, (x1)  --> Un acceso a memoria. Escritura simple de un byte. No aplica el alineamiento
* sh x12, (x2) --> Un acceso a memoria. Escritura de una media palabra, sin cruzar la frontera entre dos palabras
* sw x13, (x3) --> Dos accesos. Escritura de una palabra en una dirección no alineada. Cruza la frontera entre dos palabras
* sw x14, (x4) --> Un acceso. Escritura de una palabra en una dirección alineada


# Autores
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
