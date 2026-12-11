# Pregunta 3 / Evidencia 3 — Bloque 4

## Comprobaciones distintas de la propiedad que impiden editar una flota

Además de `ensureShipOwner`, `PUT`/`PATCH` pasan por estas reglas:

### 1. Partidas no continuables (`ensureSupportedGame`)

`GameService.java` líneas 527-533:

```java
// V10 owned games have no trustworthy creator/turn. Do not invent one.
private void ensureSupportedGame(Game game) {
    if (game.getCreatorBoardId() == null && boardRepository.findByGame_IdOrderByIdAsc(game.getId())
            .stream().anyMatch(board -> board.getPlayer() != null)) {
        throw new IllegalStateException("Pre-V11 owned game cannot be continued");
    }
}
```

Una partida con dueño pero sin `creator_board_id` (anterior a V11) no se puede
continuar: `409`.

### 2. Flota confirmada o partida fuera de `PENDING` (`ensureFleetEditable`)

Líneas 535-539:

```java
private void ensureFleetEditable(Game game, Board board) {
    if (game.getCreatorBoardId() != null && (board.isReady() || game.getStatus() != GameStatus.PENDING)) {
        throw new IllegalStateException("Confirmed fleet cannot be changed");
    }
}
```

En cuanto un tablero tiene `ready = true`, su flota queda congelada. También se
congela si la partida deja de estar en `PENDING`. Es la regla que impidió el
`PUT` del dueño después de `POST /ready` (`b3-05`, `409`).

### 3. Partida terminada/cancelada o primer ataque (`ensureShipEditable`)

Líneas 559-568:

```java
private void ensureShipEditable(Game game, Board board) {
    ensureFleetEditable(game, board);
    if (!game.isActive() || game.getStatus() == GameStatus.WON
            || game.getStatus() == GameStatus.CANCELLED) {
        throw new IllegalStateException("Cannot edit ships on a finished or cancelled game");
    }
    if (!attackRepository.findByGame_Id(game.getId()).isEmpty()) {
        throw new IllegalStateException("Cannot edit ships after the first attack");
    }
}
```

Aunque la flota no estuviera marcada `ready`, el primer ataque ya impide editar.
La prueba `ShipUpdateHttpTest.editAfterAttackReturns409ThroughHttp` confirma
`409` tras un ataque.

### 4. Validación geométrica y de contenido (`validateShipConfiguration`)

Líneas 416-454. Rechaza con `IllegalArgumentException` → `400`:

- nombre nulo o en blanco;
- longitud menor que 1;
- posición inicial fuera del tablero;
- barco que no encaja horizontal o verticalmente;
- nombre repetido en el mismo tablero;
- solape con otro barco del mismo tablero.

La prueba `ShipUpdateHttpTest.outOfRangePatchReturns400AndKeepsShip` envía
`startX = 4294967296` y comprueba `400` y que el barco conserva sus valores.

### 5. Barco que no pertenece a la partida (`findShip`)

Líneas 541-548: si el `shipId` no existe o su `game.id` no coincide con el de la
URL, devuelve `404` (`ShipNotFoundException`). No se puede editar un barco
«moviéndolo» a otra partida por la ruta.

## Por qué el contraste del apartado 2 debe hacerse antes de confirmar

Porque `ensureShipOwner` se ejecuta antes que las reglas de estado, pero el
**control positivo** (el dueño edita) sí depende de que la flota sea editable.
Si se confirma primero:

- el dueño recibe `409 Confirmed fleet cannot be changed` y ya no se puede
  demostrar que la edición propia funciona;
- el rival seguiría recibiendo `403` (la propiedad se comprueba antes), pero se
  mezclaría la explicación de propiedad con la de estado;
- tras el primer ataque, `ensureShipEditable` también bloquearía al dueño.

Por eso el bloque 2 se ejecutó con `status = PENDING`, `board.ready = false` y
sin ataques: mismo estado para dueño y rival, de modo que la única diferencia
observable fuera la propiedad.

## Evidencia

| Regla | Prueba real | Estado |
|---|---|---|
| Flota confirmada | `b3-05-edit-after-ready.http.txt` (dueño) | `409 Confirmed fleet cannot be changed` |
| Partida terminada | `b3-19-attack-after-won.http.txt` | `409 Game is not in progress` |
| Primer ataque | `ShipUpdateHttpTest.editAfterAttackReturns409ThroughHttp` | `409` |
| Validación fuera de rango | `ShipUpdateHttpTest.outOfRangePatchReturns400AndKeepsShip` | `400` y barco intacto |
| Barco de otra partida | `findShip` (541-548) | `404` |

En `evidence/bloque-4/tests-resumen.txt` aparecen las 5 pruebas de
`ShipUpdateHttpTest` con 0 fallos.

## Referencias

- `service/GameService.java` (416-454, 527-533, 535-539, 541-548, 559-568)
- `web/ShipUpdateHttpTest.java`
- `web/GlobalExceptionHandler.java` (24-36)
