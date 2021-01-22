![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen convocatoria ordinaria: 2021-01-21. GISAM

* **Tiempo**: 2h 
* **Tipo de examen**: Remoto. Realizado a través de Aula Virtual
* **Objetivo**:
  *  Resolver el problema de examen de la convocatoria ordinadira de GISAM, con fecha 2021/Enero/21
  
## Contenido

* [Enunciado](#enunciado)  
  * [Pregunta 1: (2.5 puntos): Rendimiento](https://github.com/myTeachingURJC/Arq-computadores-01/wiki/Examen:-2021_01_21:GISAM#pregunta-1-25-puntos-rendimiento)  
* [Solución comentada](#soluci%C3%B3n-comentada) 
  * TODO
* [Solución](#soluci%C3%B3n)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual

### Pregunta 1 (2.5 puntos): Rendimiento 

Se tienen dos implementaciones, 1 y 2, del **mismo juego de instrucciones**. El repertorio tiene **cuatro clases** de instrucciones: de **tipo A**, de **tipo B**, de **tipo C** y de **tipo D**. La frecuencia de reloj y el CPI de cada implementación se muestran en la siguiente tabla:

 |    | Fr     |   CPI A |  CPI B |  CPI C  |  CPI D |
 |----|--------|---------|--------|---------|--------|
 |  1 |  4 GHz |   1     |   1    |   3     |   3    |
 |  2 |  2 GHz |   1     |   2    |   2     |   2    |
 
	
Para **comparar** ambas arquitecturas se utiliza un **programa de pruebas** en un lenguaje de alto nivel, que al compilarlo genera un total de 500 instrucciones, repartidas de la siguiente forma:

    10% clase A
    30% clase B
    40% clase C
    20% clase D

Responde a las siguientes preguntas:

* a) Calcula el número de ciclos de reloj total que tarda cada arquitectura en ejecutar el programa de pruebas (0.5)
* b) Calcula el CPI de cada arquitectura (0.5)
* c) Calcula el tiempo de CPU total que tarda cada carquitectura en ejecutar el programa de pruebas (0.5)
* d) A partir de los datos obtenidos en los apartados anteriores, indica qué arquitectura es la más rápida, y cuánto más rápida es una sobre la otra (0.5)
* e) Si el mismo programa de prueba se implementa en otro lenguaje de alto nivel diferente del original, y se usa un compilador también distinto, justifica si los tiempos de CPU serían exactamente los mismos o habría cambios (0.5)

## Solución comentada

Además de las soluciones del problema, lo que se esperaría que un estudiante con suficientes conocimientos contestaría, se han añadido **comentarios adicionales** para explicar y reforzar la teoría. Esto es muy útil para repasar y asentar los conocimientos cuando se está preparando un examen

### Pregunta 1: Rendimiento 

* a) Calcula el número de ciclos de reloj total que tarda cada arquitectura en ejecutar el programa de pruebas (0.5)

  Hay que multiplicar el Número de instrucciones de cada tipo por su CPI y sumarlo. I es el número total de instrucciones del programa de prueba: 500

  * **Arquitectura 1**: (I * 0.1 * 1) + (I * 0.3 * 1) + (I * 0.4 * 3) + (I * 0.2 * 3) =  **1100 ciclos**

  * **Arquitectura 2**: (I * 0.1 * 1) + (I * 0.3 * 2) + (I * 0.4 * 2) + (I * 0.2 * 2) = **950 ciclos**

* b) Calcula el CPI de cada arquitectura (0.5)

El CPI lo calculamos dividiendo el número de ciclos totales empleados en la ejecución del programa de prueba, dividido entre el número total de instrucciones que tiene

 * **Arquitectura 1**: CPI1 = ciclos1 / I = 1100 / 500 =  **2.2**
 * **Arquitectura 2**: CPI2 = ciclos2 / I = 950 / 500 = **1.9**

* c) Calcula el tiempo de CPU total que tarda cada carquitectura en ejecutar el programa de pruebas (0.5)

El tiempo de CPU es número de ciclos totales multiplicado por el periodo de cada ciclo

 * **Arquitectura 1**: Tcpu1 = Ciclos1 * T1 = 1100 * 1 / Frec = 1100 * 1 / 4GHz = 1100 / 4 ns = **275** ns

 * **Arquitectura 2**: tcpu2 = ciclos2 * T2 = 950 * 1 / Frec = 950 * 1 / 2GHz = 950 / 2 = **475** ns


* d) A partir de los datos obtenidos en los apartados anteriores, indica qué arquitectura es la más rápida, y cuánto más rápida es una sobre la otra (0.5)

Para comparar arquitecgturas usamos el rendimiento relativo:

n = Rend1 / Rend2 = Tcpu2 / Tcpu1 = 475 / 275 = **1.73**

La **arquitectura 1 es 1.73 veces más rápida** que la 2


* e) Si el mismo programa de prueba se implementa en otro lenguaje de alto nivel diferente del original, y se usa un compilador también distinto, justifica si los tiempos de CPU serían exactamente los mismos o habría cambios (0.5)

Tanto el lenguaje empleado como el compilador determinarán qué tipo de instrucciones se usan y cuántas hay en el programa de prueba. Al utilizar otro lenguaje y otro compilador, el número de instrucciones usado de cada tipo variará y por tanto los tiempos de cpu también variarán (Por ejemplo, el compilador podría generar más instrucciones de tipo D que tipo A)

###

TODO

## Solución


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