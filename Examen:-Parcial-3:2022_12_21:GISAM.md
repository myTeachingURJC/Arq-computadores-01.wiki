![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2022-12-21. GISAM

* **Tiempo**: 55 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S9-S10
  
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

Dado el siguiente circuito:

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-12-21-Parcial3-GISAM/Problema-dibujo-01.png)

Se pide:

**a)** (1 pto) Describe brevemente los elementos de este circuito, y de qué tipo son (combinacionales/secuenciales)

**b)** (1 pto) Suponiendo que la señal `ena` está a `1` todo el tiempo, y que inicialmente el registro tiene el valor 0, Indica la salida de este registro en los siguientes 3 ciclos de reloj (tras 3 flancos de subida del reloj)

**c)** (1 ptos) Calcula su frecuencia máxima

**d)** (1 pto) Ahora añadimos una memoria ROM. Su salida se almacena en el registro 2. Calcula la frecuencia máxima de este nuevo circuito

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2022-12-21-Parcial3-GISAM/Problema-dibujo-02.png)

**e)** (1 pto) La memoria ROM contiene la siguiente información en hexadecimal (Comenzando en la dirección 0):

```
10000413
00040283
0012f293
00100313
fe628ae3
```

Inicialmente los dos registros están a 0. La señal **ena** permance a 0 todo el tiempo. Indica el valor que tendrá el registro 2 al llegar el primer y segundo flancos de reloj (ciclos 1 y 2)

## Solución al problema

**a)** El circuito está formado por **dos elementos**: Un **registro de 8 bits** con **entrada de escritura** (es un circuito secuencial) y un **sumador de dos números de 8 bits** (es combinacional). Uno de los operandos de este sumador está cableado al **número 4**, por lo que siempre suma 4. El circuito completo está formado por una parte secuencial y una combinacional, **realimentadas** a través de la señal `next`

**b)** Cuando ena está a 1, la señal write el registro está también a 1, por lo que realiza  capturas en todos los ciclos de reloj. Inicialmente parte del valor 0. El valor siguiente será 4. Durante el ciclo 0 (antes de llegar el primer flanco de subida) el registro está a cero. Tras el primer flanco (primer ciclo), el registro vale 4. En el siguiente ciclo 8 y en el tercero 12 (0x0C en hexadecimal): 0, 4, 8 y 12

**c)** Desde que llega un flanco de subiba hasta que tenemos datos estables a la entrada del registro transcurren 5ns + 5ns = 10ns. Su frecuencia máxima será por tanto de 1 / 10ns = 100Mhz

**d)** Hay que garantizar que ambos registros capturen valores estables. El primer registro (el original) tiene información estable transcurridos 10ns (igual que antes). Pero el registro 2 tiene información estable en su entrada transcurridos 5ns + 15ns = 20ns. Este es el caso peor. Por tanto, la frecuencia máxima será 1 / 20ns = 50Mhz 

**e)** Como **ena** está a 0, el primer registros siempre estará a 0, en todos los siguientes ciclos de reloj. Por tanto, a la salida de la memoria se tendrá el valor 0x10000413 en todos los ciclos. El registro 2 por tanto capturará siempre el valor 0x10000413, tanto en el primer flanco como en el segundo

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