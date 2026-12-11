# Bloque 2 — Contrastar la propiedad

## Condiciones del contraste

Se reutiliza la partida del bloque 1 (`gameId = 1`) con las dos flotas **sin
confirmar** (`status = PENDING`). El barco objetivo es el de la Cuenta A:

| Campo | Valor inicial |
|---|---|
| `id` | `1` |
| `shipName` | `Patrulla` |
| `length` | `2` |
| `startX`, `startY` | `0`, `0` |
| `isHorizontal` | `true` |
| `sunk` | `false` |

Si la flota estuviera confirmada, una edición del dueño devolvería `409` por la
regla de estado y el contraste de propiedad quedaría mezclado con otra regla.
Por eso todo este bloque se ejecuta antes de `POST /ready`.

## Control positivo — el dueño modifica su barco

### `PUT` (reemplazo completo)

```http
PUT /api/games/1/ships/1
Authorization: Bearer <token de la Cuenta A>
Content-Type: application/json

{"shipName":"Patrulla-Editada","length":2,"startX":1,"startY":1,"isHorizontal":false}
```

| Comprobación | Resultado |
|---|---|
| Estado HTTP | `200` |
| Lectura previa | `Patrulla`, longitud `2`, `(0,0)`, horizontal |
| Lectura posterior | `Patrulla-Editada`, longitud `2`, `(1,1)`, vertical |

Evidencias: `b2-01-owner-detail-before.http.txt`,
`b2-02-owner-put.http.txt`, `b2-03-owner-detail-after-put.http.txt`.

### `PATCH` (modificación parcial)

```http
PATCH /api/games/1/ships/1
Authorization: Bearer <token de la Cuenta A>
Content-Type: application/json

{"startY":2}
```

| Comprobación | Resultado |
|---|---|
| Estado HTTP | `200` |
| Campos no enviados | `shipName = Patrulla-Editada`, `length = 2`, `startX = 1`, `isHorizontal = false` se conservan |
| Campo enviado | `startY` pasa de `1` a `2` |

Evidencias: `b2-04-owner-patch.http.txt`,
`b2-05-owner-detail-after-patch.http.txt`.

## Control negativo — el rival intenta modificar el mismo barco

La Cuenta B es participante de la partida (tiene su propio tablero y su barco
`Guardia`), pero **no es dueña** del barco `id = 1`.

### `PUT` del rival

```http
PUT /api/games/1/ships/1
Authorization: Bearer <token de la Cuenta B>
Content-Type: application/json

{"shipName":"Hackeada","length":1,"startX":4,"startY":4,"isHorizontal":true}
```

| Comprobación | Resultado |
|---|---|
| Estado HTTP | `403` |
| Cuerpo | `{"error":"FORBIDDEN","message":"Only the board owner can edit this ship", ...}` |

Evidencia: `b2-06-rival-put.http.txt`.

### `PATCH` del rival

```http
PATCH /api/games/1/ships/1
Authorization: Bearer <token de la Cuenta B>
Content-Type: application/json

{"shipName":"Hackeada"}
```

| Comprobación | Resultado |
|---|---|
| Estado HTTP | `403` |
| Cuerpo | `{"error":"FORBIDDEN","message":"Only the board owner can edit this ship", ...}` |

Evidencia: `b2-07-rival-patch.http.txt`.

## Verificación del estado tras los intentos del rival

La respuesta del rival puede ocultar la flota: su `GET /api/games/1` solo
devuelve su propio barco (`Guardia`), no el barco objetivo. Por tanto, una
respuesta vacía o sin el barco **no demuestra** que no se haya modificado. La
comprobación válida es leer con la cuenta propietaria y comparar los campos.

```json
{
  "ships": [
    {"id": 1, "shipName": "Patrulla-Editada", "length": 2,
     "startX": 1, "startY": 2, "isHorizontal": false, "sunk": false}
  ],
  "ownBoardId": 1
}
```

Evidencias: `b2-08-owner-detail-after-rival.http.txt` (lectura con la Cuenta A)
y `b2-09-rival-detail-after-rival.http.txt` (lo que ve la Cuenta B).

Comparativa de los cuatro momentos (nombre, longitud, posición y orientación):

| Momento | `shipName` | `length` | `startX` | `startY` | `isHorizontal` |
|---|---|---|---|---|---|
| Antes del `PUT` | `Patrulla` | 2 | 0 | 0 | `true` |
| Tras `PUT` del dueño | `Patrulla-Editada` | 2 | 1 | 1 | `false` |
| Tras `PATCH` del dueño | `Patrulla-Editada` | 2 | 1 | 2 | `false` |
| Tras `PUT`/`PATCH` del rival | `Patrulla-Editada` | 2 | 1 | 2 | `false` |

Ningún campo cambió por los intentos del rival. La comparación está en
`b2-11-comparativa-campos.txt`, que incluye la línea
`IDENTICO: el barco no cambió tras los intentos del rival`.

## Falta de autenticación frente a falta de propiedad

Como control adicional se repitió el `PUT` sin cabecera `Authorization`:

| Petición | Estado HTTP | Interpretación |
|---|---|---|
| `PUT /api/games/1/ships/1` sin token | `401` | No hay identidad autenticada; lo rechaza la cadena de seguridad antes del controlador. |
| `PUT /api/games/1/ships/1` con token del rival | `403` | Hay identidad, pero el servicio comprueba que no es el dueño del tablero. |

Evidencia: `b2-10-anon-put-no-token.http.txt` (`401`, sin cuerpo).

## Tabla resumen del bloque

| Control | Método | Cuenta | Estado HTTP | ¿Cambió el barco? |
|---|---|---|---|---|
| Positivo | `PUT` | A (dueña) | `200` | Sí, según el cuerpo enviado |
| Positivo | `PATCH` | A (dueña) | `200` | Sí, solo `startY` |
| Negativo | `PUT` | B (rival) | `403` | No |
| Negativo | `PATCH` | B (rival) | `403` | No |
| Sin autenticación | `PUT` | anónimo | `401` | No |

## Conclusión del bloque

El dueño puede editar su barco mientras la flota no esté confirmada. El rival,
aunque participa en la partida y tiene un token válido, recibe `403` y el barco
permanece idéntico. Esto separa **autenticación** (tener token), **rol**
(`PLAYER`) y **propiedad** (el tablero del barco pertenece a la cuenta).
