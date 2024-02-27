![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2024-02-26. Robótica

* **Tiempo**: 45 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S1-S3
  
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

### Problema (5 ptos): Rendimiento

Una empresa de robótica nos ha contratado para mejorar el rendimiento de una aplicación para su robot, que se ejecuta en un computador con procesador RISCV que funciona a la frecuencia de 1Ghz.

Por especificaciones de la empresa, el computador no se puede cambiar. Por tanto, habrá que mejorar el rendimiento cambiando el compilador. Para ello vamos a evaluar los compiladores A y B

El fabricante del procesador nos proporciona información sobre los CPIs de las instrucciones, que se dividen en 3 grupos: Instrucciones de tipo 1, 2 y 3

| Instrucción  | CPI |
|--------------|-----|
| Tipo 1       | 1.2 |
| Tipo 2       | 2   |
| Tipo 3       | 1   |

La aplicación del robot se compila con ambos compiladoras A y B. En esta tabla se resume el resultado de los programas ejecutables generados con cada compilador, desglosados en sus tipos de instrucciones

| Compilador |  Instrucciones totales |  Tipo 1  |  Tipo 2  |  Tipo 3 |
|------------|------------------------|----------|----------|---------|
| A          |  5000                  |  1500    | 1500     | 2000    |
| B          |  6000                  |  1200    | 1800     | 3000    |

Se pide:

**a)** (1 pto). ¿Cuantos ciclos tarda en ejecutarse la aplicación cuando se usa el compilador A?  
**b)** (1 pto). ¿Cuanto tiempo tarda la aplicación cuando se usa el compilador A?  
**c)** (1 pto). ¿Cuantos ciclos tarda en ejecutarse la aplicación cuando se usa el compilador B?  
**d)** (1 pto). ¿Cuanto tiempo tarda la aplicación cuando se usa el compilador B?  
**e)** (1 pto). Calcula el rendimiento relativo. ¿Qué compilador elegirías?  

**NOTA**: Justifica todas las respuestas, indicando las ecuaciones y razonamiento usados

## Solución al problema

**a)** (1 pto). ¿Cuantos ciclos tarda en ejecutarse la aplicación cuando se usa el compilador A?

Cada grupo de instrucción de un tipo dado tardará en total: I * CPI ciclos. Sumando todos los ciclos obtenemos el total:

```bash
Ciclos totales = ciclos instrucciones tipo 1 + ciclos instrucciones tipo 2 + ciclos instrucciones tipo 3 =  
I1 * CPI1 + I2 * CPI2 + I3 * CPI3 = 1500 * 1.2 + 1500 * 2 + 2000 * 1 = 6800 Ciclos
```

La aplicación tarda **6800 ciclos** cuando se usa el compilador A

**b)** (1 pto). ¿Cuanto tiempo tarda la aplicación cuando se usa el compilador A?

La frecuencia del procesador es F = 1Ghz

El tiempo será: Tcpu = Ciclos / F = 6800 / 1Ghz = 6800 ns = 6.8µs

La aplicación tarda **6.8µs** en ejecutarse cuando se usa el compilador A

**c)** (1 pto). ¿Cuantos ciclos tarda en ejecutarse la aplicación cuando se usa el compilador B?

El cálculo es el mismo que para el apartado 1:

```bash
Ciclos totales = 1200 * 1.2 + 1800 * 2 + 3000 * 1 = 8040 Ciclos
```

La aplicación tarda **8040 ciclos** cuando se usa el compilador B

**d)** (1 pto). ¿Cuanto tiempo tarda la aplicación cuando se usa el compilador B?

Tcpu = Ciclos / F = 8040 / 1 Ghz = 8040 ns = 8.04µs

**e)** (1 pto). Calcula el rendimiento relativo. ¿Qué compilador elegirías?

```bash
Rendimiento relativo n = Rendimiento A / Rendimiento B = 8.04µs / 6.8µs =  1.18 (aprox)
```

El compilador A genera un código que es **1.18 veces más rápido** que el generado por el compilador B. Por tanto, **elegiría el Compilador A**




-----

**a)**  Al compilar el programa de pruebas para el procesador P1, se obtiene un programa en código máquina de I1=2000 instrucciones. El número total de ciclos que tarda en ejecutarse será igual a los ciclos que tardan en ejecutarse las instrucciones de tipo A más los ciclos que tardan las de tipo B

* Ciclos en ejecutar las instrucciones de tipo A:  CiclosA = 0.2 * I1 * 2 = 0.4 * 2000 = 800 ciclos
* ciclos en ejecutar las instrucciones de tipo B:  CiclosB = 0.8 * I1 * 1 = 0.8 * 2000 = 1600 ciclos
* **Ciclos totales** = CiclosA + CiclosB = 800 + 1600 = **2400 ciclos**

**b)** Como conocemos la frecuencia del procesador y los ciclos, aplicamos directamente la fórmula para calcular el tiempo de CPU:

* Tcpu1 = ciclos / F = 2400 / 1Ghz = 2400 ns = **2.4 µs**

**c)** Al compilar el programa de pruebas para el procesador P2, tenemos un programa en código máquina de I2=1500 instrucciones. El número de ciclos lo calculamos usando las mismas ecuaciones que el apartado a

* CiclosA = 0.3 * I2 * 2.5 = 1125 ciclos
* CiclosB = 0.7 * I2 * 1.5 = 1575 ciclos
* **Ciclos totales** = CiclosA + CiclosB = 1125 + 1575 = **2700 ciclos**

**d)** Aplicando directamente la fórmula, calculamos el tiempo de CPU:

* Tcpu2 = ciclos / F = 2700 / 1.8Ghz = 1500 ns = **1.5 µs**

**e)** Como tenemos el tiempo de cpu, el que tarda menos tiempo será el que ofrezca mejor rendimiento. Por tanto, elegimos el procesador P2. Para calcular cuánto mejor es, usamos el rendimiento relativo:

* n = R2 / R1 = Tcpu1 / Tcpu2 = 2.4 / 1.5 = 1.6 (aprox).  El procesador **P2** es **1.6** veces más rápido que P1 (Su rendimento es 1.6 veces mejor que P1)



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