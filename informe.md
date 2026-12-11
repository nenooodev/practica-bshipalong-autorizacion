# Informe — Práctica: ¿quién puede modificar una flota?

## 1. Datos de la ejecución

| Dato | Valor |
|---|---|
| Repositorio | `https://github.com/IES-Rafael-Alberti/bshipAlong.git` |
| Corte solicitado | `cf09a6f` |
| Hash verificado (`git rev-parse HEAD`) | `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` |
| Fecha de la ejecución | 2026-12-11 |
| JDK | Temurin 25.0.4.1 |
| OpenSSL | 4.1.0 |
| Base de datos | H2 en memoria (`jdbc:h2:mem:bshipalong`) |
| Arranque | `APP_SECURITY_JWT_SECRET="$(openssl rand -base64 32)" ./mvnw spring-boot:run` |
| API local | `http://localhost:8080` |

Las dos cuentas de la partida se denominan **Cuenta A (creadora)** y **Cuenta B
(rival)**. Para las comprobaciones de rol se usó además una cuenta `PLAYER`
auxiliar en un arranque posterior (ver limitaciones). Los nombres y contraseñas
no se incluyen en el informe; tampoco se guardaron tokens ni la clave JWT en el
repositorio. La evidencia del entorno y
del hash está en
[`evidence/bloque-1/entorno-y-hash.txt`](evidence/bloque-1/entorno-y-hash.txt).

El trabajo se hizo únicamente contra la instancia local, con dos cuentas de
prueba propias y sin modificar la configuración de seguridad de la aplicación.

## 2. Pasos realizados

1. Clonar el repositorio y situarse en `cf09a6f`; comprobar el hash.
2. Generar la clave JWT con `openssl` y arrancar con H2 en memoria.
3. Registrar y autenticar la Cuenta A y la Cuenta B.
4. Crear la partida con A (`POST /api/games`, `boardSize = 10`) y unirse con B
   (`POST /api/games/1/join`).
5. Colocar un barco válido en cada tablero:
   - A: `Patrulla`, longitud 2, `(0,0)`, horizontal.
   - B: `Guardia`, longitud 2, `(7,7)`, horizontal.
6. Guardar el estado del barco de A visto por su dueña antes de confirmar.
7. Ejecutar el contraste de propiedad con `PUT` y `PATCH` (dueña y rival).
8. Confirmar ambas flotas, atacar alternando turnos y obtener una victoria.
9. Comparar el detalle anónimo y el de cada jugador durante y después de la
   partida.
10. Rastrear el código y ejecutar las pruebas específicas.

## 3. Bloque 1 — Preparar una partida

Identificadores obtenidos:

| Dato | Valor |
|---|---|
| `gameId` | `1` |
| `creatorBoardId` | `1` |
| Tablero de B (`ownBoardId` al unirse) | `2` |
| Barco de A | `id = 1`, `Patrulla` |
| Barco de B | `id = 2`, `Guardia` |

La partida quedó en `PENDING`, sin flotas confirmadas. La dueña veía su barco:

```json
{"id":1,"status":"PENDING",
 "ships":[{"id":1,"shipName":"Patrulla","length":2,"startX":0,"startY":0,
           "isHorizontal":true,"sunk":false}],
 "attacks":[],"creatorBoardId":1,"turnBoardId":null,"winnerBoardId":null,
 "ownBoardId":1}
```

La Cuenta B, en cambio, solo veía su propio barco (`Guardia`), no el de A.
Evidencias: [`b1-09`](evidence/bloque-1/b1-09-owner-detail-before-ready.http.txt)
y [`b1-10`](evidence/bloque-1/b1-10-rival-detail-before-ready.http.txt). Detalle
completo en [`docs/bloque-1.md`](docs/bloque-1.md).

## 4. Bloque 2 — Contrastar la propiedad

Se mantuvo la flota sin confirmar para no mezclar propiedad con reglas de
estado. El barco objetivo era el `id = 1` de la Cuenta A.

| Control | Acción | HTTP | Resultado |
|---|---|---|---|
| Positivo | `PUT` del dueño | `200` | `Patrulla` → `Patrulla-Editada`, `(0,0)` → `(1,1)`, horizontal → vertical |
| Positivo | `PATCH` del dueño (`startY = 2`) | `200` | `startY` `1` → `2`; el resto se conserva |
| Negativo | `PUT` del rival | `403` | `Only the board owner can edit this ship` |
| Negativo | `PATCH` del rival | `403` | `Only the board owner can edit this ship` |
| Sin autenticación | `PUT` sin token | `401` | Sin cuerpo; lo rechaza la cadena de seguridad |

Comparativa de campos del barco:

| Momento | `shipName` | `length` | `startX` | `startY` | `isHorizontal` |
|---|---|---|---|---|---|
| Antes del `PUT` | `Patrulla` | 2 | 0 | 0 | `true` |
| Tras `PUT` del dueño | `Patrulla-Editada` | 2 | 1 | 1 | `false` |
| Tras `PATCH` del dueño | `Patrulla-Editada` | 2 | 1 | 2 | `false` |
| Tras los intentos del rival | `Patrulla-Editada` | 2 | 1 | 2 | `false` |

La lectura posterior con la cuenta propietaria demuestra que ningún campo
cambió por los intentos del rival. La respuesta del rival no sirve para
demostrarlo porque su `GET` oculta el barco ajeno. Evidencias en
[`evidence/bloque-2/`](evidence/bloque-2/) y explicación en
[`docs/bloque-2.md`](docs/bloque-2.md).

## 5. Bloque 3 — Recorrido de juego y victoria

### Confirmación y turnos

| Paso | Cuenta | HTTP | `status` | `turnBoardId` |
|---|---|---|---|---|
| Confirma A | A | `200` | `PENDING` | `null` |
| Confirma B | B | `200` | `IN_PROGRESS` | `1` (A) |
| Ataque 1: A → `(7,7)` | A | `201` | `IN_PROGRESS` | `2` (B) |
| Ataque 2: B → `(1,2)` | B | `201` | `IN_PROGRESS` | `1` (A) |
| Ataque 3: A → `(8,7)` | A | `201` | `WON` | `null` |

El tercer ataque hundió el único barco de B (`Guardia`). Ganó la Cuenta A:
`winnerBoardId = 1`. Los ataques fueron alternos (A, B, A). Se comprobó además
que A no podía atacar dos veces seguidas (`409 It is not your turn`) ni atacar
con la partida terminada (`409 Game is not in progress`).

### Qué ve cada solicitante

| Solicitante | `ships` | `attacks` | `ownBoardId` |
|---|---|---|---|
| Anónimo | `[]` | `[]` | `null` |
| Cuenta A | Solo su flota | Todos los ataques | `1` |
| Cuenta B | Solo su flota | Todos los ataques | `2` |

Al finalizar se mantiene la misma regla: el anónimo sigue sin flotas ni ataques,
y cada jugador solo ve los objetos de sus propios barcos. El listado
`GET /api/games` aplica la misma privacidad. Evidencias en
[`evidence/bloque-3/`](evidence/bloque-3/) y detalle en
[`docs/bloque-3.md`](docs/bloque-3.md).

## 6. Bloque 4 — Rastrear y explicar

Las respuestas completas, con fragmentos y números de línea, están en
[`docs/bloque-4/`](docs/bloque-4/); el resumen es
[`00-resumen-bloque-4.md`](docs/bloque-4/00-resumen-bloque-4.md). Extractos con
números de línea en
[`evidence/bloque-4/codigo-referencias.txt`](evidence/bloque-4/codigo-referencias.txt).

### 6.1 Rutas, autenticación y roles

La cadena de seguridad está en
`config/ApiSecurityConfiguration.java`, `apiFilterChain` (85-107). Allí se
decide que `POST /auth/login` y `POST /auth/register` son públicos,
`GET /api/games` y `GET /api/games/**` son públicos, las rutas de usuarios y
`DELETE /api/games/{id}` exigen `hasRole("ADMIN")`, y **todo lo demás**
(`POST /join`, `/ready`, `/ships`, `/attacks`, `PUT/PATCH` de barcos) cae en
`anyRequest().authenticated()`. Por eso `PUT/PATCH` exigen autenticación, pero
no un rol especial.

`JwtAuthFilter` (44-76) verifica el token y obtiene el `username`; los roles se
leen de la base de datos en cada petición y se convierten en `ROLE_*`. El
registro asigna `PLAYER` (`RegistrationService.java` 29-32). Tener una cuenta
autenticada no demuestra ser dueño de un barco: la propiedad es una relación
`Ship → Board → AppUser`, no un rol ni un dato del token. El filtro autoriza la
petición; la pertenencia del recurso se comprueba en el servicio.

### 6.2 Recorrido de `PUT`/`PATCH`

`GameController` (89-101) delega en `GameService.replaceShip` (223-240) y
`patchShip` (242-299). Ambos: bloquean la partida, comprueban que es
continuable, cargan el barco (`findShip`, 541-548), comprueban el dueño
(`ensureShipOwner`, 550-557), aplican reglas de estado (`ensureShipEditable`,
559-568), validan la configuración y solo entonces guardan. La comprobación de
propiedad va **antes** de validar y modificar (comentarios en 227-228 y
249-250), de modo que un no propietario no puede provocar cambios parciales ni
deducir nada de la validación.

Relaciones: `Ship` tiene `game` y `board` obligatorios (`Ship.java` 14-25);
`Board` tiene `game` obligatorio y `player` anulable (`Board.java` 15-28); V9
crea el tablero y mueve barcos/ataques, V10 añade `board.player_id` y V11 añade
`ready` y las referencias de creador, turno y ganador. El chequeo que impide
editar el barco ajeno es `ensureShipOwner`: si no hay usuario, no hay dueño o el
`username` no coincide con `board.player.username`, lanza
`AccessDeniedException` → `403`. Si no hay propietario (tablero heredado), el
mismo `if` devuelve `403` y no se admite la edición.

### 6.3 Otras comprobaciones y por qué contrastar antes de confirmar

Además de la propiedad:

- `ensureSupportedGame` (527-533): partida con dueño anterior a V11 → `409`.
- `ensureFleetEditable` (535-539): `board.ready` o estado distinto de `PENDING`
  → `409 Confirmed fleet cannot be changed`.
- `ensureShipEditable` (559-568): partida terminada/cancelada o primer ataque ya
  realizado → `409`.
- `validateShipConfiguration` (416-454): nombre, longitud, límites, encaje,
  duplicados y solapes → `400`.
- `findShip` (541-548): barco de otra partida → `404`.

El contraste del bloque 2 se hizo antes de confirmar porque, una vez que
`board.ready = true`, el dueño recibe `409` y ya no se puede demostrar el
control positivo. Además, tras el primer ataque también queda bloqueada la
edición. Hacerlo antes aísla la propiedad de las reglas de estado.

### 6.4 Qué flota se ve y valor de una respuesta vacía

`GameService.toResponse` (460-500) decide según el solicitante:

- `playerGame` es cierto si al menos un tablero tiene dueño.
- Si el solicitante está autenticado, se busca su tablero por
  `board.player.id == usuario.id`.
- Si `playerGame` y no hay tablero propio → `ships = []`, `attacks = []`,
  `ownBoardId = null`.
- Si es participante → solo los barcos de su tablero; los ataques de todos, con
  `targetBoardId`.
- Si ningún tablero tiene dueño (legado V9/V10) → respuesta completa heredada,
  también para anónimos.

Una respuesta vacía **no** demuestra que no hubo modificación: el anónimo y el
no participante reciben listas vacías aunque los barcos existan. La prueba
`GamePrivacyHttpTest.anonymousDetailOfPlayerGameHidesFleetAndAttacks` coloca un
barco y espera `ships` vacío para el anónimo; `ShipUpdateHttpTest` verifica en el
repositorio que el barco no cambió tras un `403`. La excepción de los tableros
heredados sin dueño es técnica: V9 creó tableros sin jugador y V10 dejó
`player_id` anulable; esas partidas conservan la respuesta completa anónima,
pero no se crean por HTTP y `joinGame` las rechaza con `409`. Nuestra partida
nueva siempre tiene tableros con dueño, así que sus respuestas vacías son
enmascaramiento, no ausencia.

### 6.5 `401`, `403` y `409`

| Tipo | Código | Dónde se produce | Evidencia |
|---|---|---|---|
| Autenticación | `401` | Cadena de seguridad / `JwtAuthFilter` | `PUT` sin token (`b2-10`), `GET /api/users` sin token (`b4-03`), token inválido (`b4-04`) |
| Rol | `403` (cuerpo `Forbidden` genérico) | `hasRole("ADMIN")` en la cadena | `DELETE /api/games/999` y `GET /api/users` con `PLAYER` (`b4-01`, `b4-02`) |
| Propiedad | `403` (cuerpo `FORBIDDEN` + mensaje) | `ensureShipOwner` → `AccessDeniedException` | `PUT/PATCH` del rival (`b2-06`, `b2-07`) |
| Estado | `409` (`CONFLICT` + mensaje) | `IllegalStateException` en el servicio | ataque antes de tiempo (`b3-02`), fuera de turno (`b3-04`), flota confirmada (`b3-05`), partida terminada (`b3-19`) |

No se debe deducir la causa solo del número: hay dos `403` con orígenes
distintos y varios `409` con mensajes distintos. El cuerpo y el punto del código
que los genera permiten distinguirlos.

## 7. Pruebas ejecutadas

```sh
./mvnw -Dtest=ShipUpdateHttpTest,GamePrivacyHttpTest,MultiplayerClosureHttpTest test
```

Resultado: `Tests run: 10, Failures: 0, Errors: 0, Skipped: 0`,
`BUILD SUCCESS`. Resumen en
[`evidence/bloque-4/tests-resumen.txt`](evidence/bloque-4/tests-resumen.txt) y
log completo en
[`evidence/bloque-4/tests-completos.log`](evidence/bloque-4/tests-completos.log).

## 8. Limitaciones e incidencias

- La base de datos es H2 en memoria: al detener la aplicación se pierden las
  cuentas y la partida. Las evidencias de los bloques 1-3 se recogieron en una
  misma ejecución. Para capturar los `401/403` de rol se reinició la aplicación
  y se usó una cuenta `PLAYER` nueva; esas comprobaciones no dependen de la
  partida anterior.
- No se modificó la seguridad de la aplicación ni se probaron servicios ajenos.
- No se incluyen capturas con cabeceras `Authorization`, contraseñas, tokens ni
  la clave JWT. Los cuerpos de registro y login se conservan con esos valores
  ocultos.
- El corte no incluye una pantalla web; las evidencias son peticiones HTTP y
  cuerpos JSON guardados en texto.

## 9. Estructura de la entrega

```text
README.md                         índice breve
informe.md                        este informe
docs/bloque-1.md                  preparación de la partida
docs/bloque-2.md                  contraste de propiedad
docs/bloque-3.md                  recorrido, turnos y victoria
docs/bloque-4/                    respuestas 1-5 y resumen
evidence/bloque-1/                registro, login, creación, unión, barcos
evidence/bloque-2/                PUT/PATCH, 403/401, comparativa de campos
evidence/bloque-3/                ready, ataques, turnos, lecturas, listado
evidence/bloque-4/                código con líneas, pruebas, rol y token
```

## 10. Conclusión

La ejecución demuestra tres cosas separadas:

1. El dueño puede modificar su barco mientras la flota no esté confirmada.
2. El rival, aun siendo participante y llevando un token válido, recibe `403` y
   el barco permanece idéntico.
3. Una vez confirmada la flota, ni siquiera el dueño puede modificarla (`409`);
   y tras un ataque tampoco. Esto es una regla de estado, no de propiedad.

La autorización de esta API combina autenticación JWT, roles de ruta,
pertenencia por `Board.player` y reglas de estado del juego. La lectura de
flotas aplica privacidad por propietario; una respuesta vacía no es prueba de
ausencia de cambios, y la excepción de los tableros heredados sin dueño no se
aplica a las partidas nuevas creadas por HTTP.
