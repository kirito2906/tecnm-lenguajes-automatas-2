# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Iván Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue leer el cuádruplo con sscanf porque había que saltarse el número de la temporal con %*d y dejar un espacio antes del %c para que no tomara el espacio como si fuera el operador también tuve que revisar que sscanf regresara 3 campos leídos para detectar un cuádruplo mal formado y devolver cero además de validar que el apuntador no fuera NULL antes de usarlo

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: estoy trabajando en C99 con GCC sin bibliotecas no estándar y compilo con -Wall -Wextra -Werror dentro de un harness que ya trae su propio main Rol: actúa como ingeniero de software de sistemas y compiladores Especificación: implementa mnemonico(char op) que devuelva addq para + subq para - imulq para * y nop para cualquier otro operador e implementa ejecutar_tac(const char *tac) que lea un cuádruplo con la forma tN = A op B con literales decimales con signo y devuelva el resultado de la operación o cero si el cuádruplo está mal formado respetando exactamente las firmas de la cabecera api_sesion31 Output: entrega solo código modular en C sin main y un análisis de complejidad
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdlib.h>
#include <string.h>

const char *mnemonico(char op) {
    if (op == '+') return "addq";
    if (op == '-') return "subq";
    if (op == '*') return "imulq";
    return "nop";
}

long ejecutar_tac(const char *tac) {
    const char *p = strchr(tac, '=');
    char *fin;
    long a, b;
    char op;

    if (p == NULL) return 0;
    p++;

    a = strtol(p, &fin, 10);
    if (fin == p) return 0;

    while (*fin == ' ') fin++;
    op = *fin;
    if (op == '\0') return 0;
    fin++;

    p = fin;
    b = strtol(p, &fin, 10);
    if (fin == p) return 0;

    if (op == '+') return a + b;
    if (op == '-') return a - b;
    if (op == '*') return a * b;
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA no validó que el apuntador tac fuera NULL y al llamar a strchr con NULL el programa se cae con segmentation fault lo detecté leyendo el código y probando ejecutar_tac(NULL) por separado porque el harness no cubre ese caso lo solucioné agregando al inicio un if que revisa si tac es NULL y regresa cero igual que en mi versión del Artesano

---
**Firma digital:** kirito2906
