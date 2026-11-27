![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 3:

* **Tiempo**: 50 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S9, S10, S11 y S12

## Contenido

- [Examen Parcial 3: Propuesta 11](#examen-parcial-3-propuesta-11)
  - [Contenido](#contenido)
  - [Enunciado](#enunciado)
    - [Test (5 ptos)](#test-5-ptos)
    - [Problema (5 ptos): Computador nanoRISC-V](#problema-5-ptos-computador-nanorisc-v)
  - [Solución al problema](#solución-al-problema)
- [Autores](#autores)
- [Licencia](#licencia)
- [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Tiene dos partes: **Test** y un **problema**

### Test (5 ptos)

* Realizado a través de Aula virtual
* 10 preguntas tipo test
* Las respuestas incorrectas restan un 33% del valor de la pregunta
* Solución disponible en Aula virtual

### Problema (5 ptos): Computador nanoRISC-V

Tenemos un computador **nanoRISC-V monociclo** como el estudiado en clase:

<img width="1121" height="672" alt="img7" src="https://github.com/user-attachments/assets/c8a570bd-39c0-4fd6-8580-f71af2e2759d" />

Debido a un fallo de fabricación, el bus de salida **Result** de la **ALU** (la salida _zero_ y _addr_ no se ve afectada) añade un retardo de **12 ps**. Los retardos del resto de componentes son:

* **Registro PC**: 40 ps
* **Memoria de instrucciones** (lectura): 320 ps
* **Banco de registros** (lectura): 110 ps
* **Sumador**: 170 ps
* **ALU**: 190 ps
* **Memoria de datos** (lectura): 360 ps

El resto de retardos se consideran despreciables (0 ps).

**a)** Calcula el retardo de las fases de Fetch y Decodificación.

**b)** Calcula el retardo de la instrucción `add x5, x6, x7`.

**c)** Calcula el retardo de la instrucción `ld x8, 0x40(x2)`.

**d)** Calcula el retardo de la instrucción `sd x8, 0x48(x2)`.

**e)** Calcula el retardo de la instrucción `beq x5, x8, 16`.

**f)** ¿Cuál es la frecuencia máxima de funcionamiento de este procesador? ¿Cuál sería si se reparase el fallo?

**Incluye los cálculos intermedios del retardo de cada fase.**

## Solución al problema

**a)**

La fase de **fetch** transcurre desde el flanco de reloj (cuando se actualiza el PC) hasta que tenemos el código máquina de la instrucción a la salida de la memoria de instrucciones:

* **Retardo de Fetch**: 40 (PC) + 320 (memoria de instrucciones) = **360 ps**

En la fase de **decodificación** sólo hay que considerar el retardo del banco de registros (el resto de elementos: unidad de control, extensor de signo, multiplexores... son despreciables):

* **Retardo de Decode**: **110 ps**

**b)**

La instrucción `add x5, x6, x7` tarda los siguientes tiempos en las fases:

* **Fetch**: 360 ps
* **Decodificación**: 110 ps
* **Ejecución**: 202 ps (ALU realizando una **suma** + 12 ps del fallo en el bus Result)
* **Acceso a memoria**: 0 ps (no accede a la memoria de datos)
* **Write-back**: 0 ps (el PC+4 se calcula en paralelo con la decodificación y ejecución (170 ps < 312 ps), por lo que ya está disponible)

**Retardo de add**: 360 + 110 + 202 + 0 + 0 = **672 ps**

La instrucción add guarda en el registro destino el resultado de la ALU (MemtoReg = 0), por lo que el fallo en el bus Result le afecta.

**c)**

La instrucción `ld x8, 0x40(x2)` tarda los siguientes tiempos en las fases:

* **Fetch**: 360 ps
* **Decodificación**: 110 ps
* **Ejecución**: 190 ps (ALU realizando una **suma** para calcular la dirección de memoria)
* **Acceso a memoria**: 360 ps (lectura de la memoria de datos)
* **Write-back**: 0 ps (el PC+4 se calcula en paralelo con la decodificación, ejecución y acceso a memoria (170 ps < 660 ps), por lo que ya está disponible)

**Retardo de ld**: 360 + 110 + 190 + 360 + 0 = **1020 ps**

En ld la dirección de memoria sale por **Addr**, que no pasa por el bus defectuoso, y el dato cargado llega al banco de registros por **Din** (MemtoReg = 1), no por Result: el fallo **no** le afecta.

**d)**

La instrucción `sd x8, 0x48(x2)` tarda los siguientes tiempos en las fases:

* **Fetch**: 360 ps
* **Decodificación**: 110 ps
* **Ejecución**: 190 ps (ALU realizando una **suma** para calcular la dirección de memoria)
* **Acceso a memoria**: 0 ps (la escritura en la memoria de datos se realiza al llegar el flanco de reloj, al comienzo del siguiente ciclo)
* **Write-back**: 0 ps (el PC+4 se calcula en paralelo con la decodificación y ejecución (170 ps < 300 ps), por lo que ya está disponible)

**Retardo de sd**: 360 + 110 + 190 + 0 + 0 = **660 ps**

En sd la dirección sale por **Addr** y el dato a escribir por **Dout** (desde el banco de registros): el fallo **no** le afecta. La escritura en la memoria de datos se hace con el flanco de reloj del siguiente ciclo, por lo que no suma retardo.

**e)**

La instrucción `beq x5, x8, 16` tarda los siguientes tiempos en las fases:

* **Fetch**: 360 ps
* **Decodificación**: 110 ps
* **Ejecución**: 190 ps (ALU realizando una **resta** para comparar los registros)
* **Acceso a memoria**: 0 ps (no accede a la memoria de datos)
* **Write-back**: 170 ps (hay que esperar al resultado de la ALU (señal zero) para decidir si el siguiente PC es PC+4 o PC+imm, por lo que se suma el retardo del sumador)

**Retardo de beq**: 360 + 110 + 190 + 0 + 170 = **830 ps**

La instrucción beq sólo utiliza la salida **zero** de la ALU, que no pasa por el bus defectuoso.

**f)**

La frecuencia máxima la determina el **caso peor**: la instrucción más lenta (camino crítico), ya que en el procesador monociclo todas las instrucciones se ejecutan en un único ciclo de reloj.

| Instrucción | Retardo |
| :--- | :---: |
| `add x5, x6, x7` | 672 ps |
| `ld x8, 0x40(x2)` | 1020 ps |
| `sd x8, 0x48(x2)` | 660 ps |
| `beq x5, x8, 16` | 830 ps |

La más lenta es **ld** con 1020 ps:

$$F_{max} = \frac{1}{1020\ ps} \approx 980.39\ MHz$$

Si se reparase el fallo, add pasaría de 672 ps a 660 ps, pero la instrucción más lenta sigue siendo ld (el fallo no le afecta), con 1020 ps. La frecuencia máxima **no cambia**: $1 / 1020\ ps \approx 980.39\ MHz$

# Autores

* [Miguel Ángel de Miguel](https://github.com/midemig)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
