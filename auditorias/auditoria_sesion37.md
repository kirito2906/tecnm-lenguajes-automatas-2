# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Ivan Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar el código manualmente tuve que tener cuidado con el tamaño del buffer para evitar desbordamientos de memoria. También tuve que utilizar correctamente `snprintf()` para calcular el espacio necesario antes de escribir el ensamblador. Otro detalle fue respetar la sintaxis de las instrucciones x86-64 y utilizar doble porcentaje (`%%`) para representar correctamente los registros como `%rax` y `%rbp`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Implementar una función que genere código ensamblador x86-64, validando punteros, capacidad del buffer y respetando el formato solicitado. |
| **Output (O)** | Código completo de `emitir_funcion()` para C, sin `main()`, compatible con el harness y con validación de memoria. |

### 2.2 Prompt Estructurado
```text
Necesito implementar una función en lenguaje C para
la Sesión 37 de Lenguajes y Autómatas II.

Actúa como un ingeniero de software especializado
en sistemas y desarrollo de compiladores.

Implementa la siguiente función respetando exactamente
la firma:

int emitir_funcion(const char *nombre, int retorno,
                   char *salida, int cap);

La función debe cumplir los siguientes requisitos:

1. Validar que nombre y salida no sean NULL.
2. Comprobar que cap sea mayor que cero.
3. Generar la sección .text.
4. Incluir .globl seguido del nombre de la función.
5. Escribir la etiqueta de la función.
6. Incluir pushq %rbp.
7. Incluir movq %rsp, %rbp.
8. Cargar el valor de retorno en %rax.
9. Finalizar con leave y ret.
10. Cada instrucción debe estar en una línea.
11. Utilizar snprintf para calcular el espacio necesario.
12. Si el buffer no tiene espacio suficiente, devolver -1.
13. No incluir la función main().

El código debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror

Entrega únicamente el código C completo.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {

    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    int necesario = snprintf(
        NULL,
        0,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre,
        nombre,
        retorno
    );

    if (necesario < 0 || necesario >= cap) {
        return -1;
    }

    int resultado = snprintf(
        salida,
        (size_t)cap,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre,
        nombre,
        retorno
    );

    if (resultado < 0 || resultado != necesario) {
        return -1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Al revisar el código generado por la IA encontré que no contempla el caso de recibir un nombre vacío. Aunque el harness no evalúa esta situación, podría generar una etiqueta de función inválida. También revisé que se comprobara el espacio disponible antes de escribir en el buffer. Esto me permitió identificar que el código generado por IA necesita ser revisado y probado para comprobar que realmente cumple con los requisitos.

---
**Firma digital:** [kirito2906]
