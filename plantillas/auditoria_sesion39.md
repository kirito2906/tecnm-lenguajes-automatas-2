# Bitácora de Requerimientos y Auditoría IA — Sesión 39

**Materia:** Lenguajes y Autómatas II (SCD-1016)\
**Tema:** Auditoría de Rendimiento y Memoria\
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)\
**Estudiante:** Héctor Ivan Varguez Andrade\
**Matrícula:** 24531321\
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Inspección de tiempos y fugas de memoria\
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al hacer mi implementación manual tuve que tener cuidado con el desbordamiento al multiplicar objetos por tamaño por eso usé long long para calcular los bytes totales y después redondeé hacia arriba sumando el tamaño del bloque menos uno antes de dividir También tuve que recorrer la bitácora token por token saltando los espacios y validar que cada token fuera solo m o f para devolver -1 si venía algo inválido o si había más liberaciones que reservas Otro detalle fue acordarme de incluir las cabeceras necesarias para NULL y strlen porque el harness compila con -Werror y cualquier advertencia cuenta como error

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 39 de Lenguajes y Autómatas II
Necesito implementar dos funciones en lenguaje C para medir el consumo
de bloques de una arena de memoria y detectar fugas en una bitácora
de reservas y liberaciones

Rol:
Actúa como un ingeniero de software especializado en sistemas
compiladores y programación en C

Especificación:
Implementa las funciones bloques_arena() y fugas_en_log()
respetando exactamente las firmas de api_sesion39.h

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

La función bloques_arena debe calcular cuántos bloques de arena hacen
falta para un lote de objetos con su tamaño cada bloque se llena antes
de pedir el siguiente y se reserva el bloque completo aunque sobre espacio
Si no hay objetos no se reserva ningún bloque

La función fugas_en_log debe recorrer una bitácora con tokens separados
por espacios donde m reserva y f libera y devolver cuántas reservas
quedaron vivas Si hay más liberaciones que reservas o un token inválido
la bitácora es inconsistente y se devuelve -1 También debe aceptar
punteros NULL

Output:
Entrega únicamente código C modular compatible con GCC
sin modificar las firmas originales y sin incluir una función main
porque el harness proporciona la suya
Incluye las cabeceras estándar necesarias y evita advertencias
al compilar con -std=c11 -Wall -Wextra -Werror
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion39.h"
#include <stddef.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) {
        return 0;
    }

    long long total_bytes = (long long)objetos * (long long)tamano;
    long long tam_bloque = (long long)bloque;

    return (int)((total_bytes + tam_bloque - 1) / tam_bloque);
}

int fugas_en_log(const char *log) {
    if (!log) {
        return -1;
    }

    int reservas_vivas = 0;
    const char *p = log;

    while (*p != '\0') {
        while (*p == ' ') {
            p++;
        }
        if (*p == '\0') {
            break;
        }

        const char *token_inicio = p;
        while (*p != '\0' && *p != ' ') {
            p++;
        }
        size_t token_len = (size_t)(p - token_inicio);

        if (token_len == 1 && *token_inicio == 'm') {
            reservas_vivas++;
        } else if (token_len == 1 && *token_inicio == 'f') {
            if (reservas_vivas == 0) {
                return -1;
            }
            reservas_vivas--;
        } else {
            return -1;
        }
    }

    return reservas_vivas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA no validó que el resultado de la división de bloques cupiera en un int antes de convertirlo desde long long por lo que un lote muy grande podría dar un número negativo o incorrecto Además devuelve 0 tanto para un lote vacío como para parámetros inválidos como un bloque de tamaño 0 sin distinguir un error de un caso normal Lo detecté revisando el código línea por línea y aunque el harness obtuvo 6/6 pruebas superadas estos casos no están incluidos en las pruebas automáticas Para solucionarlo se debe comprobar que el resultado sea menor o igual al máximo de un int antes de convertirlo La función bloques_arena tiene complejidad O(1) y fugas_en_log tiene complejidad O(n) porque recorre la bitácora una sola vez

---
**Firma digital:** [kirito2906]
