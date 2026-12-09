# Bitácora de Requerimientos y Auditoría IA — Sesión 36

**Materia:** Lenguajes y Autómatas II (SCD-1016)
**Tema:** Traducción de Comparaciones y Saltos
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)
**Estudiante:** Héctor Ivan Varguez Andrade
**Matrícula:** 24531321
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Instrucciones cmp, jmp y saltos condicionales.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar el código manualmente, tuve que tener cuidado con la sintaxis de C y con la comparación de cadenas utilizando `strcmp()`. También fue necesario identificar correctamente qué salto corresponde a cada operador, dependiendo de si la comparación utiliza signo o no. Otro detalle fue validar cuando el operador es NULL o desconocido para evitar errores y devolver el resultado correspondiente.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O       | Definición Técnica                                |
| :--------------------- | :------------------------------------------------ |
| **Contexto (C)**       | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)**            | Ingeniero de software de sistemas y compiladores  |
| **Especificación (E)** | Mapeo de banderas de estado de CPU                |
| **Output (O)**         | Solo código modular y análisis de complejidad     |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la materia Lenguajes y Autómatas II.
Necesito implementar funciones en lenguaje C para traducir
operadores relacionales a instrucciones de salto en ensamblador
AT&T.

Rol:
Actúa como un ingeniero de software especializado en sistemas,
compiladores y lenguaje C.

Especificación:
Implementa las funciones salto_para() y evaluar_salto()
respetando exactamente las siguientes firmas:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

Los operadores válidos son <, <=, >, >=, == y !=.

Para comparaciones con signo utiliza:
jl, jle, jg y jge.

Para comparaciones sin signo utiliza:
jb, jbe, ja y jae.

Para igualdad utiliza je y para diferencia jne.
Si el operador es desconocido o NULL, salto_para()
debe devolver "nop" y evaluar_salto() debe devolver 0.

Output:
Entrega únicamente código C modular, compatible con GCC,
sin modificar las firmas originales y sin incluir una función
main(). Utiliza las bibliotecas necesarias y evita advertencias
al compilar con -std=c11 -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (operador == NULL) {
        return "nop";
    }

    switch (operador[0]) {
        case '<':
            if (operador[1] == '=') {
                return con_signo ? "jle" : "jbe";
            }
            if (operador[1] == '\0') {
                return con_signo ? "jl" : "jb";
            }
            break;

        case '>':
            if (operador[1] == '=') {
                return con_signo ? "jge" : "jae";
            }
            if (operador[1] == '\0') {
                return con_signo ? "jg" : "ja";
            }
            break;

        case '=':
            if (operador[1] == '=' && operador[2] == '\0') {
                return "je";
            }
            break;

        case '!':
            if (operador[1] == '=' && operador[2] == '\0') {
                return "jne";
            }
            break;

        default:
            break;
    }

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (operador == NULL) {
        return 0;
    }

    if (strcmp(operador, "<") == 0) {
        return a < b;
    } else if (strcmp(operador, "<=") == 0) {
        return a <= b;
    } else if (strcmp(operador, ">") == 0) {
        return a > b;
    } else if (strcmp(operador, ">=") == 0) {
        return a >= b;
    } else if (strcmp(operador, "==") == 0) {
        return a == b;
    } else if (strcmp(operador, "!=") == 0) {
        return a != b;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Traducción de comparaciones y saltos condicionales en ensamblador.

### Salida del harness

```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

- [x] Caso base y límites evaluados por el harness sin Crash.
- [x] No existen accesos fuera de límites ni Memory Leaks (no se realizó una prueba específica de estos aspectos).
- [x] La complejidad teórica coincide con las operaciones implementadas.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código generado por la IA, identifiqué que en la función `salto_para()` no se valida completamente la longitud de los operadores `<=` y `>=`. Por ejemplo, si se recibe una cadena como `<=x`, el código puede devolver un salto válido aunque el operador no sea correcto. Esto sucede porque solamente comprueba el segundo carácter y no verifica que después termine la cadena.
>
> Para detectar este problema revisé las condiciones del código y comparé su comportamiento con la implementación manual del Artesano, que utiliza `strcmp()` para comprobar los operadores completos. La solución consiste en validar también que el tercer carácter sea el terminador `\0` antes de devolver el salto.
>
> Aunque el harness obtuvo 6/6 pruebas superadas, este caso adicional demuestra que todavía se pueden encontrar errores que no están incluidos en las pruebas automáticas.

---

**Firma digital:** [kirito2906]

