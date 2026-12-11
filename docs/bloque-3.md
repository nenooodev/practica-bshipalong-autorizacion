# Bloque 3 — Completar el recorrido de juego

## Confirmación de flotas y comienzo

Con los barcos del bloque 1 (y la edición del bloque 2 ya aplicada), cada
jugador confirma su flota con `POST /api/games/1/ready`.

| Paso | Cuenta | Estado HTTP | `status` resultante | `turnBoardId` |
|---|---|---|---|---|
| Confirma A | A (creadora) | `200` | `PENDING` | `null` |
| Confirma B | B (rival) | `200` | `IN_PROGRESS` | `1` (tablero de A) |

Cuando ambos tableros tienen `ready = true`, la partida pasa a `IN_PROGRESS` y
el turno se asigna al tablero creador (`creatorBoardId = 1`). Evidencias:
`b3-01-ready-a.http.txt` y `b3-03-ready-b.http.txt`.

Antes de que ambos confirmen, un ataque devuelve `409` con
`Game is not in progress`; y si ya está en curso pero no es el turno, devuelve
`409` con `It is not your turn`:

| Intento | Momento | Estado HTTP | Mensaje |
|---|---|---|---|
| A ataca `(7,7)` | solo A ha confirmado | `409` | `Game is not in progress` |
| B ataca `(1,2)` | turno de A | `409` | `It is not your turn` |

Evidencias: `b3-02-attack-a-too-early.http.txt` y
`b3-04-attack-b-out-of-turn.http.txt`.

## Secuencia de ataques y cambios de turno

Barcos implicados:

- Barco de A: `Patrulla-Editada`, longitud 2, vertical en `(1,2)` y `(1,3)`.
- Barco de B: `Guardia`, longitud 2, horizontal en `(7,7)` y `(8,7)`.

| Turno | Atacante | Coordenada | Resultado | `turnBoardId` tras el ataque | `status` |
|---|---|---|---|---|---|
| 1 | A | `(7,7)` | Impacto en el barco de B | `2` (B) | `IN_PROGRESS` |
| 2 | B | `(1,2)` | Impacto en el barco de A | `1` (A) | `IN_PROGRESS` |
| 3 | A | `(8,7)` | Impacto y hundimiento de `Guardia` | `null` | `WON` |

Tras el tercer ataque, el barco de B queda `sunk = true`; como era su único
barco, la partida termina con `winnerBoardId = 1` (tablero de A). El turno se
limpia (`turnBoardId = null`).

Evidencias de los tres ataques:
`b3-06-turno-1-a-attack.http.txt`,
`b3-11-turno-2-b-attack.http.txt` y
`b3-12-turno-3-a-attack-victoria.http.txt`. El resumen legible está en
`b3-20-secuencia-turnos.txt`.

También se comprobó que A no puede atacar dos veces seguidas
(`b3-07-a-repite-fuera-de-turno.http.txt`, `409`) y que no se puede atacar una
vez terminada la partida (`b3-19-attack-after-won.http.txt`, `409`,
`Game is not in progress`).

## Regla de estado: la flota confirmada queda congelada

Después de que A confirme su flota, un `PUT` del **propietario** sobre su propio
barco devuelve `409`:

```json
{"error":"CONFLICT","message":"Confirmed fleet cannot be changed", ...}
```

Evidencia: `b3-05-edit-after-ready.http.txt`. Esto no es un problema de
propiedad: la cuenta es la dueña, pero la regla de estado impide editar una
flota ya confirmada. Es la razón por la que el contraste de propiedad del
bloque 2 se hizo **antes** de confirmar.

## Comparación de lecturas durante la partida

Tras el primer ataque (`IN_PROGRESS`, turno de B):

| Solicitante | `ships` | `attacks` | `ownBoardId` |
|---|---|---|---|
| Anónimo | `[]` | `[]` | `null` |
| Cuenta A | Solo `Patrulla-Editada` | Los ataques registrados (1) | `1` |
| Cuenta B | Solo `Guardia` | Los ataques registrados (1) | `2` |

Evidencias: `b3-08-detail-anon-tras-ataque-1.http.txt`,
`b3-09-detail-a-tras-ataque-1.http.txt` y
`b3-10-detail-b-tras-ataque-1.http.txt`.

Cada participante ve **solo los objetos de su propia flota**. La lista
`attacks` sí incluye los ataques de ambos, pero cada ataque lleva
`targetBoardId`, de modo que se puede reconstruir a qué tablero se disparó sin
revelar los barcos rivales.

## Comparación de lecturas al finalizar

Con `status = WON`:

| Solicitante | `ships` | `attacks` | `winnerBoardId` |
|---|---|---|---|
| Anónimo | `[]` | `[]` | `1` (dato público) |
| Cuenta A | `Patrulla-Editada` (`sunk = false`) | 3 ataques | `1` |
| Cuenta B | `Guardia` (`sunk = true`) | 3 ataques | `1` |

Evidencias: `b3-13-final-detail-anon.http.txt`,
`b3-14-final-detail-a.http.txt` y
`b3-15-final-detail-b.http.txt`.

El listado público `GET /api/games` aplica la misma regla:

| Solicitante | `content[0].ships` | `content[0].attacks` |
|---|---|---|
| Anónimo | `[]` | `[]` |
| Cuenta A | Solo `Patrulla-Editada` | 3 |
| Cuenta B | Solo `Guardia` | 3 |

Evidencias: `b3-16-final-list-anon.http.txt`,
`b3-17-final-list-a.http.txt` y `b3-18-final-list-b.http.txt`.

## Qué información ve cada uno

- **Anónimo o cuenta no participante:** metadatos públicos de la partida
  (`id`, `boardSize`, `status`, `createdAt`, `creatorBoardId`, `turnBoardId`,
  `winnerBoardId`) y listas `ships`/`attacks` vacías. No ve flotas ni impactos.
- **Participante:** su propia flota completa y todos los resultados de ataques
  (con `targetBoardId`). No ve los objetos de los barcos rivales, ni siquiera
  después de la victoria.
- El campo `ownBoardId` identifica el tablero del solicitante y permite seguir
  el turno junto con `turnBoardId`/`winnerBoardId`.

## Ataque legítimo frente a edición ilegítima

Atacar el tablero rival cuando corresponde el turno es una **operación
prevista** por el juego: no modifica los barcos del rival, solo registra un
ataque contra su tablero. Editarlos con `PUT`/`PATCH` es otra operación, sujeta
a propiedad y a las reglas de estado. Los `409` de este bloque (turno
incorrecto, flota confirmada, partida terminada) son reglas de estado, no
rechazos de propiedad.

## Tabla resumen del bloque

| # | Petición | Cuenta | Estado HTTP | Resultado |
|---|---|---|---|---|
| 1 | `POST /ready` | A | `200` | `PENDING`, turno `null` |
| 2 | `POST /attacks (7,7)` | A | `409` | partida aún no iniciada |
| 3 | `POST /ready` | B | `200` | `IN_PROGRESS`, turno A (`1`) |
| 4 | `POST /attacks (1,2)` | B | `409` | no es su turno |
| 5 | `PUT /ships/1` | A (dueña) | `409` | flota confirmada |
| 6 | `POST /attacks (7,7)` | A | `201` | impacto; turno B (`2`) |
| 7 | `POST /attacks (8,7)` | A | `409` | no es su turno |
| 8 | `POST /attacks (1,2)` | B | `201` | impacto; turno A (`1`) |
| 9 | `POST /attacks (8,7)` | A | `201` | impacto, `WON`, ganador A (`1`) |
| 10 | `POST /attacks (0,0)` | A | `409` | partida terminada |

## Conclusión del bloque

La partida se completó con tres ataques alternos y una victoria de la Cuenta A.
Las lecturas confirman que la privacidad por propietario se mantiene durante
toda la partida y al finalizar: el anónimo no recibe flotas ni ataques, y cada
jugador solo recibe los barcos de su tablero.
