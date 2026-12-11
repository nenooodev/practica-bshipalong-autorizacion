# Pregunta 2 / Evidencia 2 — Bloque 4

## Recorrido de `PUT` y `PATCH` desde el controlador hasta el servicio

### Controlador

`web/GameController.java` líneas 89-101:

```java
@PutMapping("/{id}/ships/{shipId}")
public ResponseEntity<GameResponseDTO> replaceShip(@PathVariable("id") Long id,
                                                   @PathVariable("shipId") Long shipId,
                                                   @Valid @RequestBody PlaceShipDTO dto) {
    return ResponseEntity.ok(service.replaceShip(id, shipId, dto));
}

@PatchMapping("/{id}/ships/{shipId}")
public ResponseEntity<GameResponseDTO> patchShip(@PathVariable("id") Long id,
                                                 @PathVariable("shipId") Long shipId,
                                                 @RequestBody JsonNode patch) {
    return ResponseEntity.ok(service.patchShip(id, shipId, patch));
}
```

Ninguno recibe `Principal`: la identidad se obtiene del `SecurityContext` en el
servicio mediante `currentUsername()` (`GameService.java` líneas 129-136).

### Servicio: `PUT`

`GameService.replaceShip` (líneas 223-240):

1. `findGameForUpdate(gameId)` bloquea la partida.
2. `ensureSupportedGame(game)` rechaza partidas pre-V11 con dueño.
3. `findShip(gameId, shipId)` carga el barco y comprueba que pertenece a la
   partida de la URL (`findShip`, líneas 541-548; si no, `404`).
4. `ensureShipOwner(ship)` comprueba la propiedad.
5. `ensureShipEditable(game, ship.getBoard())` aplica las reglas de estado.
6. `validateShipConfiguration(...)` valida nombre, longitud, límites, encaje,
   duplicados y solapes.
7. Solo entonces asigna los campos y guarda.

El comentario del código lo deja explícito: «Comprobar el dueño antes de
validar o modificar la configuración» (línea 227).

### Servicio: `PATCH`

`GameService.patchShip` (líneas 242-299) sigue el mismo orden:

1. Comprueba que el cuerpo es un objeto JSON.
2. `findGameForUpdate`, `ensureSupportedGame`, `findShip`.
3. `ensureShipOwner` y `ensureShipEditable`.
4. Copia los valores actuales a variables locales y aplica solo los campos
   editables (`shipName`, `length`, `startX`, `startY`, `isHorizontal`).
5. Rechaza campos desconocidos (`IllegalArgumentException`, `400`) y cuerpos
   sin campos (`No editable fields provided`).
6. Valida la configuración resultante, asigna y guarda.

La comprobación de propiedad también está antes de interpretar el parche
(líneas 249-251), de modo que un no propietario no puede deducir nada de la
validación ni provocar cambios parciales.

## Cómo se relacionan barco, tablero y jugador

```text
Game 1 ──< Board N ──< Ship
              └── player_id ──> AppUser
```

- `Ship` tiene `@ManyToOne game` y `@ManyToOne board` obligatorios
  (`domain/Ship.java` líneas 14-25).
- `Board` tiene `@ManyToOne game` obligatorio y `@ManyToOne player` anulable
  (`domain/Board.java` líneas 15-28).
- `V9` crea `board`, añade `ship.board_id`/`attack.board_id` y garantiza con
  claves foráneas compuestas que el tablero pertenece a la misma partida.
- `V10` añade `board.player_id` (nullable) y su FK a `app_user`.
- `V11` añade `board.ready` y en `game` las referencias
  `creator_board_id`, `turn_board_id` y `winner_board_id`.

Por tanto, la cadena que decide la propiedad es
`ship.getBoard().getPlayer().getUsername()`.

## Qué comprobación impide editar el barco ajeno

`GameService.ensureShipOwner` (líneas 550-557):

```java
// Sin usuario o sin dueño no hay autorización, tampoco en partidas heredadas.
private void ensureShipOwner(Ship ship) {
    String username = currentUsername();
    AppUser owner = ship.getBoard() == null ? null : ship.getBoard().getPlayer();
    if (username == null || owner == null || !username.equals(owner.getUsername())) {
        throw new AccessDeniedException("Only the board owner can edit this ship");
    }
}
```

`AccessDeniedException` se traduce en `403` con cuerpo `FORBIDDEN` en
`web/GlobalExceptionHandler.java` líneas 29-32. En la prueba real, el rival
recibió `403` y el barco no cambió (comparativa del bloque 2).

## Qué ocurre si no hay propietario

El mismo `if` incluye `owner == null`, así que un tablero sin dueño **no admite
ediciones**: devuelve `403` aunque el solicitante esté autenticado. Es el caso
de los tableros heredados de V9, que se crearon sin `player_id`. Además:

- `joinGame` rechaza entrar en una partida con un tablero sin dueño con `409`
  (`Cannot join a game with an unowned legacy board`, líneas 92-95).
- `ensureSupportedGame` rechaza continuar una partida con dueño pero anterior a
  V11 (`409 Pre-V11 owned game cannot be continued`, líneas 527-533).
- La prueba `ShipUpdateHttpTest.legacyBoardRejectsUpdatesAndJoining` crea una
  partida heredada sin dueño y verifica `403` en `PUT`/`PATCH` y `409` en
  `join`.

## Evidencia

- `b2-02-owner-put.http.txt` → `200` (dueño).
- `b2-04-owner-patch.http.txt` → `200` (dueño).
- `b2-06-rival-put.http.txt` y `b2-07-rival-patch.http.txt` → `403`
  (`Only the board owner can edit this ship`).
- `b2-08-owner-detail-after-rival.http.txt` → el barco sigue con los valores
  del dueño.
- `b2-10-anon-put-no-token.http.txt` → `401` (sin identidad).
- `evidence/bloque-4/tests-resumen.txt`: `ShipUpdateHttpTest` 5 pruebas,
  0 fallos, incluida `nonOwnersCannotUpdateShip` y
  `legacyBoardRejectsUpdatesAndJoining`.

## Referencias

- `web/GameController.java` (89-101)
- `service/GameService.java` (129-136, 223-299, 541-557)
- `domain/Ship.java` (14-25), `domain/Board.java` (15-28)
- `db/migration/V9...sql`, `V10...sql`, `V11...sql`
- `web/GlobalExceptionHandler.java` (29-32)
- `web/ShipUpdateHttpTest.java`
