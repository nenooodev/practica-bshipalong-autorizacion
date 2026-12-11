# Bloque 4 — Rastrear y explicar (resumen)

Este bloque responde a las cinco preguntas del enunciado con referencias al
corte `cf09a6f` y a las evidencias de los bloques 1-3. Cada pregunta tiene su
propio documento:

| Pregunta | Documento |
|---|---|
| 1. Rutas, autenticación, roles y por qué autenticado ≠ dueño | [`pregunta-1-evidencia-1-bloque-4.md`](pregunta-1-evidencia-1-bloque-4.md) |
| 2. Recorrido de `PUT`/`PATCH` y comprobación de propiedad | [`pregunta-2-evidencia-2-bloque-4.md`](pregunta-2-evidencia-2-bloque-4.md) |
| 3. Otras comprobaciones y por qué contrastar antes de confirmar | [`pregunta-3-evidencia-3-bloque-4.md`](pregunta-3-evidencia-3-bloque-4.md) |
| 4. Qué flota se ve, valor probatorio de una respuesta vacía y legado sin dueño | [`pregunta-4-evidencia-4-bloque-4.md`](pregunta-4-evidencia-4-bloque-4.md) |
| 5. `401` de autenticación, `403` de autorización y `409` de estado | [`pregunta-5-evidencia-5-bloque-4.md`](pregunta-5-evidencia-5-bloque-4.md) |

## Conclusión transversal

La aplicación separa cuatro decisiones que no deben confundirse:

1. **Autenticación** (`401`): ¿hay una identidad válida? La decide la cadena de
   Spring Security y `JwtAuthFilter`; el token solo aporta el `username` y los
   roles se leen de la base de datos.
2. **Rol** (`403` en el filtro): ¿la cuenta tiene el rol exigido por la ruta?
   Solo las rutas de administración usan `hasRole("ADMIN")`; las operaciones de
   juego solo exigen autenticación.
3. **Propiedad** (`403` en el servicio): ¿el barco pertenece al tablero del
   solicitante? Se comprueba con `ship → board → player`, en
   `GameService.ensureShipOwner`, no con el rol ni con el token.
4. **Regla de estado** (`409`): ¿la partida permite la operación ahora? Flota
   confirmada, turno incorrecto, partida terminada o primer ataque ya realizado.

Una respuesta vacía de la API **no** demuestra que no haya habido una
modificación: en partidas con jugadores, el anónimo y el no participante reciben
`ships = []` por privacidad. La comprobación válida es leer con la cuenta
propietaria o verificar la persistencia. La única excepción es la respuesta
completa de los tableros heredados sin dueño (anteriores a V10), que no se crean
por HTTP en el flujo actual y no admiten `join`.

## Evidencias de código y pruebas

- Extractos con números de línea de todos los archivos citados:
  [`evidence/bloque-4/codigo-referencias.txt`](../../evidence/bloque-4/codigo-referencias.txt).
- Pruebas ejecutadas:
  `./mvnw -Dtest=ShipUpdateHttpTest,GamePrivacyHttpTest,MultiplayerClosureHttpTest test`
  → `Tests run: 10, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS`
  ([`tests-resumen.txt`](../../evidence/bloque-4/tests-resumen.txt)).
- Log completo de Maven:
  [`tests-completos.log`](../../evidence/bloque-4/tests-completos.log).
- Comprobaciones de rol y token con la API en marcha:
  `b4-01-rol-player-delete-game.http.txt`,
  `b4-02-rol-player-list-users.http.txt`,
  `b4-03-anon-list-users.http.txt` y
  `b4-04-token-invalido-put.http.txt`.

## Referencias principales

- `config/ApiSecurityConfiguration.java`
- `security/JwtAuthFilter.java`
- `security/RegistrationService.java`
- `web/GameController.java`
- `service/GameService.java`
- `web/GlobalExceptionHandler.java`
- `domain/Board.java`, `domain/Ship.java`, `domain/Game.java`
- `db/migration/V9__create_board_inherit.sql`,
  `V10__add_board_player.sql`, `V11__multiplayer_turns.sql`
- `web/ShipUpdateHttpTest.java`, `web/GamePrivacyHttpTest.java`,
  `web/MultiplayerClosureHttpTest.java`
