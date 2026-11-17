# DECODE-DLE

| Campo | Valor |
|---|---|
| Reto | DECODE-DLE |
| Puntos | 25 |
| Categoría | Crypto (lógica / combinación) |
| Autor | @G2Gh0st |
| Flag | `deadface{716}` |

## Resumen

Es un puzzle de combinación de 3 dígitos con cinco pistas tipo Mastermind. Cada pista indica cuántos números son correctos y si están en la posición correcta. Se resuelve por eliminación y comparación de pistas.

## Pistas

| Pista | Números | Resultado |
|---|---|---|
| 1 | 2 5 0 | Ninguno es correcto |
| 2 | 7 3 5 | Uno correcto, en su posición |
| 3 | 8 6 3 | Uno correcto, en otra posición |
| 4 | 1 6 8 | Dos correctos, en otra posición |
| 5 | 6 8 7 | Dos correctos, en otra posición |

## Solución

1. **Eliminar** 2, 5 y 0 (pista 1).
2. **Descartar el 8.** Las pistas 4 y 5 comparten 6 y 8. Si el 8 fuera correcto, no tendría una posición válida: la pista 5 lo prohíbe en las posiciones 1 y 2, y la pista 4 en la posición 3.
3. **Identificar los dígitos.** Sin el 8, la pista 4 deja 1 y 6 como correctos, y la pista 5 deja 6 y 7. Así, los dígitos son **1, 6 y 7**.
4. **Ubicar cada dígito:**
   - Pista 2: el 7 es correcto y está en su posición, así que va en la **posición 1**.
   - Pista 5: el 6 y el 7 están en posiciones incorrectas. Como el 7 ya está en la 1, el 6 no puede estar en la 1 ni en la 2 (pista 4), así que va en la **posición 3**.
   - El 1 queda en la **posición 2**.

## Verificación

Con el código `716`:

- Pista 1 (2 5 0): ninguno aparece. ✓
- Pista 2 (7 3 5): el 7 está en la posición 1. ✓
- Pista 3 (8 6 3): el 6 está, pero en posición 2 en lugar de 3. ✓
- Pista 4 (1 6 8): el 1 y el 6 están, pero desplazados. ✓
- Pista 5 (6 8 7): el 6 y el 7 están, desplazados. ✓

## Flag

```
deadface{716}
```

## Lección

En puzzles de tipo Mastermind, las pistas que comparten dígitos son el punto de partida. Descartar un dígito con restricciones cruzadas suele resolver el resto de forma rápida.
