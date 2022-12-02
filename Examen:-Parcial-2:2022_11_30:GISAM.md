![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2022-11-30. GISAM

* **Tiempo**: 50 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S5-S8
  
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

### Problema (5 ptos): Ordenacion/alineaiento/direccionamiento

Tenemos un computador de **32-bits** que dispone de **16 registros de propósito general** (x0-x15). La anchura de la memoria es de 32-bits.  La ordenación que usa es **Big-endian**. Para acceder a los datos de la memoria utiliza un direccionamiento **indirecto**. Puede acceder tanto a datos alineados como no alineados. Estas son algunas de las instrucciones disponibles:

* `li rd, valor`: Carga del valor inmediato en el registro rd
* `addi rd, rs1, valor`: Almacer en rd la suma rs1 + valor
* `sb rs1, (rs2)`: Almacenar en memoria el byte que hay en rs1, en la dirección indicada en rs2
* `sh rs1, (rs2)`: Almacenar en memoria la media palabra que hay en rs1, en la dirección indicada en rs2
* `sw rs1, (rs2)`: Almacenar en memoria la palabra que hay en rs1, en la dirección indicada en rs2

Resuelve los siguientes apartados, calculando el resultado y justificando cómo lo has obtenido

**a)** (2.5 ptos) Suponiendo que inicialmente los registros contienen los siguientes valores: `x1=0`,`x2=0x0022`, `x3=0x3344`, `x4=0xBACA`, `x5=0xCACABADACABAFECA`, indica el contenido de los 16 bytes de memoria situados desde la direción 0x2002FFF0, al ejecutarse las siguientes instrucciones. Inicialmente la memoria de datos contiene 0x00 en todas sus posiciones

```asm
li x1, 0x2002FFF0
sb x2, (x1)
addi x1,x1,1
sb x2, (x1)
addi x1,x1,6
sh x3, (x1)
addi x1,x1,2
sw x4, (x1)
li x1, 0x2002FFFF
sw x1,(x1)
```

Indica el resultado en forma de tabla, rellenando TODOs los valores

| Dirección      | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|----------------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x2002FFF0     | ? | ? | ? | ? | ? | ? | ? | ? |  ?|?  | ? | ? | ? | ? | ? | ? |

**b)** (2.5 ptos) Indica cuántos accesos a memoria se realizan con cada instrucción de almacenamiento (store) del programa anterior

## Solución al problema

Esta es la situación inicial: La memoria contiene 0x00 en todas sus posiciones:

| Dirección      | 0  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B  | C  | D | E | F |
|----------------|----|---|---|---|---|---|---|---|---|---|---|----|----|---|---|---|
| 0x2002FFF0     | 00 |00 | 00| 00| 00| 00| 00| 00| 00| 00| 00| 00 | 00 | 00| 00| 00|





----

**a)**  Cuando se usa el compilador C1, el número de instrucciones es I1 = 10^6. Calculamos primero el número de ciclos que tarda en ejecutar este programa, sabiendo los CPIs de cada tipo de instrucciones:

* **Ciclos1** = `I1*0.1*1 + I1*0.6*3 + I1*0.3*2 = I1[0.1 + 1.8 + 0.6] = I1*2.5` = **2.5 Millones de ciclos**

Ahora calculamos el tiempo que tarda en ejecutar el programa de pruebas:

* **Tcpu_1** = `2.5*10^6 / 2*10^9` = **1.25ms**

**b)** Usando el compilador C2, el nuevo programa de pruebas en código máquina tiene I2 = 1.2*10^6 Instrucciones. Calculamos los ciclos que tarda en ejecutarse ahora:

* **Ciclos2** = `I2*0.2*1 + I2*0.5*3 + I2*0.3*2 = I2[0.2 + 1.5 + 0.6] = I2*2.3` = **2.76 Millones de ciclos**

* **Tcpu_2** = `2.76*10^6 / 2*10^9` = *1.38ms*

**c)** Utilizamos el rendimiento relativo para comparar el rendimiento del procesador con ambos compiladores:

n = R1 / R2 = Tcpu_2 / Tcpu_1 = 1.38ms / 1.25ms = 1.1 (aprox)

El rendimiento del procesador con el compilador C1 es **1.1 veces** mejor que con el compilador C2
 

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