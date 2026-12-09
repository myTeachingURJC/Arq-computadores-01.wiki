![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/Examenes/2021-01-21-Examen-ASA2/Portada/Portada.png)

# Examen Parcial 3: Propuesta 12

* **Tiempo**: 50 minutos
* **Tipo de examen**: Presencial. Realizado a través de Aula Virtual. Acceso a la wiki (Internet)
* **Temario**: S9, S10, S11 y S12

## Contenido

- [Examen Parcial 3: Propuesta 12](#examen-parcial-3-propuesta-12)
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

![nanoRISC-V monociclo](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S06/tablero-moniclo.png)

Debido a un fallo de diseño, la **unidad de formato** (cuyo retardo normalmente despreciamos) tiene un retardo de **25 ps**. Los retardos de los componentes son:

* **Registro PC**: 40 ps
* **Memoria de instrucciones** (lectura): 300 ps
* **Unidad de formato**: 25 ps
* **Banco de registros** (lectura): 100 ps
* **Sumador**: 160 ps
* **ALU**: 180 ps
* **Memoria de datos** (lectura): 340 ps

El resto de retardos se consideran despreciables (0 ps).

**a)** Calcula el retardo de las fases de Fetch y Decodificación.

**b)** Calcula el retardo de la instrucción `sd x4, 0x100(x0)`.

**c)** Calcula el retardo de la instrucción `ld x4, 0x100(x0)`.

**d)** Calcula el retardo de la instrucción `beq x4, x5, 24`.

**e)** Calcula la frecuencia máxima de funcionamiento de este procesador.

**f)** Se ejecuta la secuencia de instrucciones siguiente. Explica **cuándo se guardará el dato en la memoria de datos** con la instrucción `sd` y calcula el **retardo máximo de escritura** de la memoria de datos para que la secuencia funcione correctamente (que `ld` lea el valor guardado por `sd`):

```asm
sd x4, 0x100(x0)
ld x4, 0x100(x0)
```

## Solución al problema

**a)**

La fase de **fetch** transcurre desde el flanco de reloj (cuando se actualiza el PC) hasta que tenemos el código máquina de la instrucción a la salida de la memoria de instrucciones:

* **Retardo de Fetch**: 40 (PC) + 300 (memoria de instrucciones) = **340 ps**

En la fase de **decodificación** hay que considerar el retardo de la **unidad de formato** (que separa los campos rs1, rs2, rd e imm de la instrucción) y, a continuación, el del banco de registros (el resto de elementos: unidad de control, extensor de signo, multiplexores... son despreciables):

* **Retardo de Decode**: 25 (formato) + 100 (banco de registros) = **125 ps**

**b)**

La instrucción `sd x4, 0x100(x0)` tarda los siguientes tiempos en las fases:

* **Fetch**: 340 ps
* **Decodificación**: 125 ps
* **Ejecución**: 180 ps (ALU realizando una **suma** para calcular la dirección de memoria)
* **Acceso a memoria**: 0 ps (la escritura en la memoria de datos se realiza al llegar el flanco de reloj, al comienzo del siguiente ciclo)
* **Write-back**: 0 ps (el PC+4 se calcula en paralelo con la decodificación y ejecución (160 ps < 305 ps), por lo que ya está disponible)

**Retardo de sd**: 340 + 125 + 180 + 0 + 0 = **645 ps**

**c)**

La instrucción `ld x4, 0x100(x0)` tarda los siguientes tiempos en las fases:

* **Fetch**: 340 ps
* **Decodificación**: 125 ps
* **Ejecución**: 180 ps (ALU realizando una **suma** para calcular la dirección de memoria)
* **Acceso a memoria**: 340 ps (lectura de la memoria de datos)
* **Write-back**: 0 ps (el PC+4 se calcula en paralelo con la decodificación, ejecución y acceso a memoria (160 ps < 645 ps), por lo que ya está disponible)

**Retardo de ld**: 340 + 125 + 180 + 340 + 0 = **985 ps**

**d)**

La instrucción `beq x4, x5, 24` tarda los siguientes tiempos en las fases:

* **Fetch**: 340 ps
* **Decodificación**: 125 ps
* **Ejecución**: 180 ps (ALU realizando una **resta** para comparar los registros)
* **Acceso a memoria**: 0 ps (no accede a la memoria de datos)
* **Write-back**: 160 ps (hay que esperar al resultado de la ALU (señal zero) para decidir si el siguiente PC es PC+4 o PC+imm, por lo que se suma el retardo del sumador)

**Retardo de beq**: 340 + 125 + 180 + 0 + 160 = **805 ps**

**e)**

La frecuencia máxima la determina el **caso peor**: la instrucción más lenta (camino crítico), ya que en el procesador monociclo todas las instrucciones se ejecutan en un único ciclo de reloj.

| Instrucción | Retardo |
| :--- | :---: |
| `sd x4, 0x100(x0)` | 645 ps |
| `ld x4, 0x100(x0)` | 985 ps |
| `beq x4, x5, 24` | 805 ps |

La más lenta es **ld** con 985 ps:

$$F_{max} = \frac{1}{985\ ps} \approx 1.015\ GHz$$

**f)**

En el nanoRISC-V la memoria de datos es **síncrona en la escritura**: la instrucción `sd` activa MemWrite y presenta Addr y Dout durante su ciclo, pero el dato **no se guarda hasta que llega el flanco de subida del reloj que termina ese ciclo**, es decir, el que **comienza el ciclo de la instrucción `ld` siguiente**. Por eso `sd` no suma retardo de acceso a memoria en su propio ciclo: la escritura se solapa con el siguiente.

Desde ese flanco, la escritura tarda $T_{wr}$. La instrucción `ld` (misma dirección `0x100`) empieza a leer la memoria de datos cuando termina sus fases de fetch, decodificación y ejecución (cuando la ALU calcula Addr):

$$T_{wr,max} = IF + ID + EX = 340 + 125 + 180 = 645\ ps$$

El retardo de decodificación incluye los 25 ps de la unidad de formato. Si la escritura tarda más de **645 ps**, `ld` leería el valor antiguo; con 645 ps o menos funciona correctamente.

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
