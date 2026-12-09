# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Iván Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender cómo queda alineada la pila porque al entrar a la función el push de %rbp la deja en múltiplo de 16 y cada registro callee-saved que se empuja suma 8 bytes por eso tuve que sumar las locales más 8 por cada registro redondear ese total hacia arriba al siguiente múltiplo de 16 y luego restarle los bytes que ya se habían empujado para obtener la N de subq también tuve que rechazar con -1 los valores negativos y usar long en la cuenta para que no se desbordara el int y en epilogo solo había que regresar la secuencia leave; ret tal cual sin texto adicional

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: estoy trabajando en C99 con GCC sin bibliotecas no estándar y compilo con -Wall -Wextra -Werror dentro de un harness que ya trae su propio main Rol: actúa como ingeniero de software de sistemas y compiladores Especificación: implementa marco_alineado(int locales int callee_saved) que devuelva la N mínima de subq $N sobre %rsp que cubra las locales y deje la pila alineada a 16 bytes sabiendo que el prólogo ya empujó %rbp y los registros callee-saved y devuelva -1 si algún valor es negativo e implementa epilogo() que devuelva exactamente la secuencia leave; ret respetando las firmas de la cabecera api_sesion34 con la convención de llamada ABI System V Output: entrega solo código modular en C sin main y un análisis de complejidad
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"
#include <limits.h>

int marco_alineado(int locales, int callee_saved) {
    long empujados;
    long total;
    long n;

    if (locales < 0 || callee_saved < 0) return -1;

    empujados = 8L * callee_saved;
    total = (long)locales + empujados;
    total = ((total + 15) / 16) * 16;
    n = total - empujados;

    if (n > INT_MAX) return -1;
    return (int)n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA hizo toda la cuenta con variables int y no consideró el desbordamiento de enteros con signo entonces con valores muy grandes como marco_alineado(2147483647 0) la suma de total más 15 se pasaba de INT_MAX y eso es comportamiento indefinido en C así que podía regresar un número negativo o basura en lugar de -1 el harness no lo detecta porque no prueba valores tan grandes lo detecté leyendo el código y llamando la función aparte con ese valor lo solucioné cambiando empujados y total a long y agregando una revisión de que el resultado no pase de INT_MAX antes de regresarlo igual que mi versión del Artesano

---
**Firma digital:** kirito2906
