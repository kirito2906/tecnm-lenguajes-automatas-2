# Bitácora de Requerimientos y Auditoría IA — Sesión 35

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Héctor Ivan Varguez Andrade  
**Matrícula:** 24531321  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al realizar el código manualmente, la principal dificultad fue identificar cómo se asignan los argumentos dependiendo de su tipo. Tuve que manejar dos contadores independientes, uno para los enteros y otro para los flotantes. También tuve cuidado de no acceder a posiciones fuera de los arreglos cuando se superan los seis registros enteros o los ocho registros flotantes.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Asignación de argumentos enteros y flotantes a registros System V AMD64, respetando los límites de cada banco y contando los argumentos que pasan a la pila. |
| **Output (O)** | Código modular en C, respetando las firmas del contrato y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 35 de Lenguajes y Autómatas II.
Necesito implementar la asignación de argumentos a registros
según la convención System V AMD64 ABI en lenguaje C.

Rol:
Actúa como un ingeniero de software especializado en sistemas,
compiladores y convenciones de llamadas.

Especificación:
Implementa las siguientes funciones:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

Los argumentos enteros deben utilizar los registros:
%rdi, %rsi, %rdx, %rcx, %r8 y %r9.

Los argumentos flotantes deben utilizar:
%xmm0 hasta %xmm7.

Los contadores de registros enteros y flotantes deben ser
independientes.

Cuando se exceda la cantidad de registros disponibles,
la función debe devolver "pila".

La función en_pila debe calcular cuántos argumentos
exceden los registros disponibles de cada tipo.

Respeta exactamente las firmas de api_sesion35.h.
Utiliza C estándar y evita advertencias con:
-Wall -Wextra -Werror.

No incluyas la función main().

Output:
Entrega el código completo, modular y comentado,
además de una explicación breve de su complejidad.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {
    static const char *registros_enteros[6] = {
        "%rdi", "%rsi", "%rdx",
        "%rcx", "%r8", "%r9"
    };

    static const char *registros_flotantes[8] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };

    if (indice < 0) {
        return "pila";
    }

    switch (tipo) {
        case 'e':
            if (indice < 6) {
                return registros_enteros[indice];
            }
            break;

        case 'f':
            if (indice < 8) {
                return registros_flotantes[indice];
            }
            break;

        default:
            break;
    }

    return "pila";
}

int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;

    int pila_enteros = enteros > 6 ? enteros - 6 : 0;
    int pila_flotantes = flotantes > 8 ? flotantes - 8 : 0;

    return pila_enteros + pila_flotantes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros.

### Salida del harness

```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código de la IA, identifiqué que la función en_pila supone que los valores recibidos son válidos, es decir, que el total de argumentos no es negativo y que la cantidad de flotantes no supera el total. El harness no incluye esos casos inválidos, por lo que comprobé que la implementación cumpliera correctamente con los casos establecidos en el contrato. También revisé que los índices negativos y los tipos no reconocidos fueran enviados a pila. Con esto pude comprobar los límites y el funcionamiento de las dos funciones.

---

**Complejidad:** Ambas funciones tienen complejidad temporal O(1), porque realizan operaciones y comparaciones constantes. El espacio adicional también es O(1), porque utilizan arreglos estáticos y variables locales.

**Firma digital:** kirito2906
