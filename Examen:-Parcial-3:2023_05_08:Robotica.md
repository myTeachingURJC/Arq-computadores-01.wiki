![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2023-05-08. Robótica

* **Tiempo**: 50 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S9, S10 y S11
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 ptos)](#test-5-ptos)  
  * [Problema (5 ptos)](#problema-5-ptos-rendimiento)  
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

### Problema (5 ptos): Computador nanoRiscV

Tenemos un **computador nano-RISCV** como el mostrado en la siguiente figura

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/832b43677324d7b47546ac56e795fc46779afbbc/wiki/Examenes/2023-05-08-Parcial3-Robotica/Problema-dibujo.png)

El retardo de lectura de la memoria ROM es de **20ns**. La memoria RAM tiene un retardo de lectura de 30ns y de 20ns para la escritura.

También se conocen los retardos de las siguientes fases, que son iguales para todas las instrucciones:

* **Decodificación**: 5 ns
* **Ejecución**: 5 ns
* **Write-back**: 0ns

Las fases de Fetch y acceso a memoria están determinadas por los retardos de las memorias utilizadas

El resto de retardos se consideran despreciables (0 ns)


**Se pide**:

**a)** (1.2 ptos) Calcula cuál es el retardo de la fase de Fetch  
**b)** (1.2 ptos) Calcula el tiempo que tardan las instrucciones de tipo R  
**c)** (1.3 ptos) Calcula el tiempo que tarda la instrucción ld  
**d)** (1.3 ptos) Calcula la frecuencia máxima de funcionamiento de este computador  


## Solución al problema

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