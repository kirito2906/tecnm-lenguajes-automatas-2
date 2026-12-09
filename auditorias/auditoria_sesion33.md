# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Iván Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender que en ranuras_derrame solo se reservan las ranuras de los valores que no caben en los registros por eso resté vivas menos registros y regresé cero cuando todos caben también tuve que cuidar que el número de registros no fuera negativo en victima_desalojo me costó decidir cómo resolver el empate y usé una comparación estrictamente mayor para que gane el índice menor además de revisar que el apuntador no fuera NULL y que n fuera mayor que cero antes de recorrer el arreglo para regresar -1

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: estoy trabajando en C99 con GCC sin bibliotecas no estándar y compilo con -Wall -Wextra -Werror dentro de un harness que ya trae su propio main Rol: actúa como ingeniero de software de sistemas y compiladores Especificación: implementa ranuras_derrame(int vivas int registros) que devuelva cuántas ranuras de pila se necesitan cuando hay más valores vivos que registros y cero si todos caben e implementa victima_desalojo(const int *proximos int n) que devuelva el índice del valor con el próximo uso más lejano resolviendo el empate con el índice menor y devolviendo -1 si el arreglo es NULL o está vacío respetando exactamente las firmas de la cabecera api_sesion33 Output: entrega solo código modular en C sin main y un análisis de complejidad
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"

int ranuras_derrame(int vivas, int registros) {
    int derrame = vivas - registros;
    return derrame > 0 ? derrame : 0;
}

int victima_desalojo(const int *proximos, int n) {
    int i;
    int mejor = 0;

    if (proximos == NULL || n <= 0) return -1;

    for (i = 1; i < n; i++) {
        if (proximos[i] > proximos[mejor]) {
            mejor = i;
        }
    }
    return mejor;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA solo revisaba que n fuera menor o igual a cero y no revisaba si el apuntador proximos era NULL entonces una llamada como victima_desalojo(NULL 3) leía proximos[1] sobre un apuntador nulo y el programa se caía con segmentation fault el harness no lo detecta porque su caso 6 manda NULL junto con n igual a cero lo detecté leyendo el código y probando esa llamada por separado lo solucioné cambiando la condición a proximos == NULL || n <= 0 para regresar -1 igual que mi versión del Artesano

---
**Firma digital:** kirito2906
