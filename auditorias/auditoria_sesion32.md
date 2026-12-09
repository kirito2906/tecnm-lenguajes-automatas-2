# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Iván Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue validar el nombre del temporal porque tenía que revisar que empezara con t y que todo lo demás fueran dígitos recorriendo la cadena carácter por carácter y al mismo tiempo ir armando el número N para calcular el desplazamiento con -8 * (n + 1) también tuve que cuidar que el nombre no fuera solo la letra t y que el apuntador no fuera NULL y en el pool de registros tuve que revisar que el índice estuviera entre 0 y 3 para no salirme del arreglo y regresar ninguno en ese caso

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: estoy trabajando en C99 con GCC sin bibliotecas no estándar y compilo con -Wall -Wextra -Werror dentro de un harness que ya trae su propio main Rol: actúa como ingeniero de software de sistemas y compiladores Especificación: implementa slot_temporal(const char *temporal) que reciba el nombre de un temporal como t0 o t7 y devuelva su desplazamiento en la pila con la fórmula -8 * (N + 1) o cero si el nombre no es una t seguida de dígitos e implementa registro_de_trabajo(int indice) que devuelva %rax %rbx %r10 y %r11 para los índices 0 al 3 en ese orden y ninguno para cualquier otro índice respetando exactamente las firmas de la cabecera api_sesion32 Output: entrega solo código modular en C sin main y un análisis de complejidad
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion32.h"
#include <stdlib.h>
#include <string.h>

int slot_temporal(const char *temporal) {
    char *fin;
    long n;

    if (temporal == NULL) return 0;
    if (temporal[0] != 't') return 0;
    if (temporal[1] < '0' || temporal[1] > '9') return 0;

    n = strtol(temporal + 1, &fin, 10);
    if (fin == temporal + 1 || *fin != '\0') return 0;

    return (int)(-8 * (n + 1));
}

const char *registro_de_trabajo(int indice) {
    switch (indice) {
        case 0: return "%rax";
        case 1: return "%rbx";
        case 2: return "%r10";
        case 3: return "%r11";
        default: return "ninguno";
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA usó strtol para leer el número y strtol acepta signos y espacios al inicio entonces con nombres como t-1 o t +3 no devolvía cero cuando el contrato dice que un nombre válido es una t seguida solo de dígitos lo detecté leyendo el código y probando slot_temporal("t-1") por separado porque el harness no cubre ese caso lo solucioné agregando una línea que revisa que el carácter después de la t sea un dígito antes de llamar a strtol igual que hace mi versión del Artesano que revisa cada carácter

---
**Firma digital:** kirito2906
