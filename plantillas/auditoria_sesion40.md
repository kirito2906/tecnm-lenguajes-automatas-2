# Bitácora de Requerimientos y Auditoría IA — Sesión 40

**Materia:** Lenguajes y Autómatas II (SCD-1016)\
**Tema:** Hito 4: Demostración Final del Compilador\
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)\
**Estudiante:** Héctor Ivan Varguez Andrade\
**Matrícula:** 24531321\
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Compilador Modular Funcional Completo\
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al hacer mi implementación manual tuve que tener cuidado con que el arreglo de variables solo tiene 16 espacios y que cada nombre cabe en un buffer de 16 caracteres por eso usé snprintf para guardar el nombre sin desbordar la memoria También tuve que distinguir cuando la palabra return es la sentencia de retorno y cuando es el nombre de una variable revisando que no tuviera un igual después y que el siguiente carácter no fuera parte de un identificador Otro detalle fue que las variables no asignadas valen cero y que el return debe terminar el programa de inmediato sin seguir leyendo las demás sentencias además de aceptar el puntero NULL devolviendo cero

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 40 de Lenguajes y Autómatas II
Necesito implementar en lenguaje C la función que ejecuta de principio
a fin un mini lenguaje de asignaciones y return para cerrar el pipeline
del compilador

Rol:
Actúa como un ingeniero de software especializado en sistemas
compiladores y programación en C

Especificación:
Implementa la función ejecutar_programa() respetando exactamente
la firma de api_sesion40.h

long ejecutar_programa(const char *fuente);

La función debe recorrer las sentencias separadas por punto y coma
guardar el valor de cada asignación en un arreglo de variables y
resolver el return Cada expresión usa a lo sumo un operador entre dos
átomos y solo se admiten +, - y * Las variables no asignadas valen cero
y conservan su valor hasta el final Si no hay return o el programa
está vacío el resultado es cero y si recibe NULL también devuelve cero
Usa el tipo Variable que declara la cabecera y los ayudantes de lectura
ya resueltos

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
#include "api_sesion40.h"
#include <ctype.h>
#include <stddef.h>
#include <string.h>

static const char *skip_ws(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') {
        p++;
    }
    return p;
}

static int is_ident_start(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

static int is_ident_char(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

static const char *read_ident(const char *p, char *buf, size_t cap) {
    size_t len = 0;
    while (is_ident_char(*p)) {
        if (len + 1 < cap) {
            buf[len++] = *p;
        }
        p++;
    }
    buf[len] = '\0';
    return p;
}

static long lookup_var(const Variable *vars, int count, const char *name) {
    for (int i = 0; i < count; i++) {
        if (strcmp(vars[i].nombre, name) == 0) {
            return vars[i].valor;
        }
    }
    return 0;
}

static void store_var(Variable *vars, int *count, int cap, const char *name, long val) {
    for (int i = 0; i < *count; i++) {
        if (strcmp(vars[i].nombre, name) == 0) {
            vars[i].valor = val;
            return;
        }
    }
    if (*count < cap) {
        size_t n = strlen(name);
        if (n >= sizeof(vars[*count].nombre)) {
            n = sizeof(vars[*count].nombre) - 1;
        }
        memcpy(vars[*count].nombre, name, n);
        vars[*count].nombre[n] = '\0';
        vars[*count].valor = val;
        (*count)++;
    }
}

static const char *parse_atom(const char *p, const Variable *vars, int count, long *out) {
    p = skip_ws(p);
    long sign = 1;
    if (*p == '+' || *p == '-') {
        if (*p == '-') {
            sign = -1;
        }
        p = skip_ws(p + 1);
    }

    if (*p >= '0' && *p <= '9') {
        long val = 0;
        while (*p >= '0' && *p <= '9') {
            val = val * 10 + (*p - '0');
            p++;
        }
        *out = sign * val;
        return p;
    }

    if (is_ident_start(*p)) {
        char name[16];
        p = read_ident(p, name, sizeof(name));
        *out = sign * lookup_var(vars, count, name);
        return p;
    }

    *out = 0;
    return p;
}

static long eval_expr(const char *p, const Variable *vars, int count, const char **end_ptr) {
    long lhs = 0;
    long rhs = 0;
    p = parse_atom(p, vars, count, &lhs);
    p = skip_ws(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;
        p = parse_atom(p + 1, vars, count, &rhs);
        if (op == '+') {
            lhs += rhs;
        } else if (op == '-') {
            lhs -= rhs;
        } else {
            lhs *= rhs;
        }
    }

    if (end_ptr != NULL) {
        *end_ptr = p;
    }
    return lhs;
}

long ejecutar_programa(const char *fuente) {
    if (fuente == NULL) {
        return 0;
    }

    Variable vars[16];
    int count = 0;
    const char *p = fuente;

    while (*p != '\0') {
        p = skip_ws(p);
        if (*p == '\0') {
            break;
        }
        if (*p == ';') {
            p++;
            continue;
        }

        if (is_ident_start(*p)) {
            char ident[16];
            const char *after_ident = read_ident(p, ident, sizeof(ident));
            const char *after_ws = skip_ws(after_ident);

            if (strcmp(ident, "return") == 0 && !is_ident_char(*after_ident) && *after_ws != '=') {
                const char *expr_end = after_ws;
                return eval_expr(after_ws, vars, count, &expr_end);
            }

            if (*after_ws == '=') {
                const char *expr_end = after_ws + 1;
                long val = eval_expr(after_ws + 1, vars, count, &expr_end);
                store_var(vars, &count, 16, ident, val);
                p = expr_end;
            } else {
                p = after_ident;
            }
        } else {
            p++;
        }

        while (*p != '\0' && *p != ';') {
            p++;
        }
        if (*p == ';') {
            p++;
        }
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

### Salida del harness

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA no avisa cuando el programa tiene más de 16 variables porque store_var ignora la variable nueva sin ningún error y después esa variable vale cero además los nombres se cortan a 15 caracteres por lo que dos variables con el mismo inicio se confunden También omitió el caso de una expresión con más de un operador como x = 1 + 2 + 3 donde solo se evalúa 1 + 2 y lo demás se descarta dando 3 en lugar de 6 sin ningún aviso y tampoco revisa el desbordamiento de un long Lo detecté revisando el código línea por línea y aunque el harness obtuvo 6/6 pruebas superadas estos casos no están incluidos en las pruebas automáticas Para solucionarlo se debe devolver un error cuando se llene el arreglo o aparezca un segundo operador La función ejecutar_programa tiene complejidad O(n) sobre el tamaño del programa porque lo recorre una sola vez y el arreglo de variables tiene máximo 16 entradas

---

**Firma digital:** [kirito2906]
