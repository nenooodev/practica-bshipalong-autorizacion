# Práctica: ¿quién puede modificar una flota?

## Datos de la ejecución

| Dato | Valor |
|---|---|
| Repositorio | `https://github.com/IES-Rafael-Alberti/bshipAlong.git` |
| Corte solicitado | `cf09a6f` |
| Hash verificado (`git rev-parse HEAD`) | `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` |
| Fecha | 2026-12-11 |
| JDK | Temurin 25.0.4.1 |
| OpenSSL | 4.1.0 |
| Base de datos | H2 en memoria (`jdbc:h2:mem:bshipalong`) |
| Arranque | `APP_SECURITY_JWT_SECRET="$(openssl rand -base64 32)" ./mvnw spring-boot:run` |
| API local | `http://localhost:8080` |

Las dos cuentas de la partida se denominan **Cuenta A (creadora)** y **Cuenta B
(rival)**. Sus nombres y contraseñas no se incluyen; tampoco se guardaron
tokens ni la clave JWT. Para las comprobaciones de rol se usó además una cuenta
`PLAYER` auxiliar en un arranque posterior (ver limitaciones).

Las capturas de este informe son imágenes PNG generadas a partir de las
respuestas HTTP reales guardadas durante la ejecución. Se han omitido las
cabeceras `Authorization`, las contraseñas y los tokens. Cada captura indica el
método, la ruta, el estado HTTP y la cuenta que realizó la petición.

---

## 1. Preparar una partida (Bloque 1)

### Pasos

1. `POST /auth/register` con cada cuenta → `201`.
2. `POST /auth/login` con cada cuenta → `200`; el token se usó solo en memoria.
3. `POST /api/games` con la Cuenta A y `{"boardSize":10}` → `201`.
4. `POST /api/games/1/join` con la Cuenta B → `200`.
5. `POST /api/games/1/ships` con cada cuenta para colocar un barco.
6. `GET /api/games/1` con la dueña y con la rival, antes de confirmar.

### Identificadores

| Dato | Valor |
|---|---|
| `gameId` | `1` |
| `creatorBoardId` | `1` |
| Tablero de B (`ownBoardId` al unirse) | `2` |
| Barco de A | `id = 1`, `Patrulla`, longitud 2, `(0,0)`, horizontal |
| Barco de B | `id = 2`, `Guardia`, longitud 2, `(7,7)`, horizontal |

### Capturas

![Bloque 1 · crear la partida y unirse](capturas/01-bloque-1-crear-unirse.png)

*Captura 1. La creación devuelve `id = 1`, `creatorBoardId = 1` y
`ownBoardId = 1`. Al unirse, la Cuenta B recibe `ownBoardId = 2`.*

![Bloque 1 · colocar un barco en cada tablero](capturas/02-bloque-1-barcos.png)

*Captura 2. Cada jugador coloca su barco en su propio tablero; los dos reciben
`201`.*

![Bloque 1 · estado del barco visto por su dueña](capturas/03-bloque-1-duena.png)

*Captura 3. Antes de confirmar, la dueña ve `Patrulla` y la partida sigue en
`PENDING`.*

![Bloque 1 · lo que ve la cuenta rival](capturas/04-bloque-1-rival.png)

*Captura 4. La Cuenta B solo ve `Guardia`; el barco de A no aparece en su
respuesta.*

### Conclusión del bloque

La partida existe con dos tableros con dueño, cada jugador tiene un barco
válido y las flotas siguen sin confirmar. El barco que se usará en el bloque 2
es el `id = 1`, propiedad de la Cuenta A.

---

## 2. Contrastar la propiedad (Bloque 2)

### Condiciones

Se reutiliza la partida `gameId = 1` con las flotas **sin confirmar**
(`status = PENDING`, `ready = false`, sin ataques). Así se compara propiedad sin
mezclarla con las reglas de estado. El barco objetivo es el `id = 1` de A.

### Control positivo: el dueño modifica su barco

- `PUT` reemplaza todos los campos editables.
- `PATCH` modifica solo los campos enviados.

| Control | Acción | HTTP | Resultado |
|---|---|---|---|
| Positivo | `PUT` del dueño | `200` | `Patrulla` → `Patrulla-Editada`; `(0,0)` → `(1,1)`; horizontal → vertical |
| Positivo | `PATCH` del dueño (`startY = 2`) | `200` | `startY` `1` → `2`; el resto se conserva |
| Negativo | `PUT` del rival | `403` | `Only the board owner can edit this ship` |
| Negativo | `PATCH` del rival | `403` | El parche ni siquiera se interpreta |
| Sin autenticación | `PUT` sin token | `401` | Lo rechaza la cadena de seguridad antes del controlador |

### Capturas

![Bloque 2 · estado inicial](capturas/05-bloque-2-antes.png)

*Captura 5. Estado inicial: `Patrulla`, longitud 2, `(0,0)`, horizontal.*

![Bloque 2 · PUT del dueño](capturas/06-bloque-2-put.png)

*Captura 6. `PUT` del dueño: `200` y lectura posterior con el nuevo estado.*

![Bloque 2 · PATCH del dueño](capturas/07-bloque-2-patch.png)

*Captura 7. `PATCH` del dueño: `200`; solo cambia `startY`.*

![Bloque 2 · PUT y PATCH del rival](capturas/08-bloque-2-rival.png)

*Captura 8. El rival recibe `403` en `PUT` y `PATCH`. La lectura posterior con
la dueña demuestra que el barco no cambió.*

![Bloque 2 · PUT sin autenticación](capturas/09-bloque-2-401.png)

*Captura 9. Sin token, `PUT` devuelve `401` y no llega al controlador.*

### Comparativa de campos

| Momento | `shipName` | `length` | `startX` | `startY` | `isHorizontal` |
|---|---|---|---|---|---|
| Antes del `PUT` | `Patrulla` | 2 | 0 | 0 | `true` |
| Tras `PUT` del dueño | `Patrulla-Editada` | 2 | 1 | 1 | `false` |
| Tras `PATCH` del dueño | `Patrulla-Editada` | 2 | 1 | 2 | `false` |
| Tras `PUT`/`PATCH` del rival | `Patrulla-Editada` | 2 | 1 | 2 | `false` |

Ningún campo cambió por los intentos del rival. La respuesta del rival no sirve
para demostrarlo: su `GET` oculta el barco ajeno. La comprobación válida es la
lectura con la cuenta propietaria (Captura 8) o la persistencia.

### Conclusión del bloque

El dueño puede editar su barco mientras la flota no esté confirmada. El rival,
aunque participa y lleva un token válido, recibe `403` y el barco permanece
idéntico. Esto separa autenticación, rol y propiedad.

---

## 3. Completar el recorrido de juego (Bloque 3)

### Confirmación y comienzo

| Paso | Cuenta | HTTP | `status` | `turnBoardId` |
|---|---|---|---|---|
| Confirma A | A | `200` | `PENDING` | `null` |
| Confirma B | B | `200` | `IN_PROGRESS` | `1` (A) |
| Ataque 1: A → `(7,7)` | A | `201` | `IN_PROGRESS` | `2` (B) |
| Ataque 2: B → `(1,2)` | B | `201` | `IN_PROGRESS` | `1` (A) |
| Ataque 3: A → `(8,7)` | A | `201` | `WON` | `null` |

El tercer ataque hundió el único barco de B (`Guardia`, `sunk = true`). Ganó la
Cuenta A: `winnerBoardId = 1`. Los ataques fueron alternos (A, B, A).

### Capturas

![Bloque 3 · confirmar flotas](capturas/10-bloque-3-ready.png)

*Captura 10. Al confirmar B, la partida pasa a `IN_PROGRESS` y el turno se
asigna al tablero de A (`turnBoardId = 1`).*

![Bloque 3 · ataques alternos y victoria](capturas/11-bloque-3-ataques.png)

*Captura 11. Tres ataques con impacto; el tercero deja `status = WON`,
`winnerBoardId = 1` y `turnBoardId = null`.*

![Bloque 3 · rechazos por reglas de estado](capturas/12-bloque-3-409.png)

*Captura 12. `409` por atacar antes de empezar, fuera de turno, editar una flota
confirmada o atacar una partida terminada.*

### Lecturas durante y después de la partida

| Solicitante | `ships` | `attacks` | `ownBoardId` |
|---|---|---|---|
| Anónimo | `[]` | `[]` | `null` |
| Cuenta A | Solo su flota | Todos los ataques | `1` |
| Cuenta B | Solo su flota | Todos los ataques | `2` |

Cada participante ve únicamente los objetos de su propia flota. La lista
`attacks` incluye los ataques de ambos, cada uno con `targetBoardId`, sin
revelar los barcos rivales. El listado `GET /api/games` aplica la misma regla.

![Bloque 3 · lectura final sin autenticar](capturas/13-bloque-3-final-anonimo.png)

*Captura 13. El anónimo recibe `ships = []` y `attacks = []` aunque existan dos
flotas y tres ataques.*

![Bloque 3 · lectura final de cada jugador](capturas/14-bloque-3-final-jugadores.png)

*Captura 14. A ve su barco y B ve el suyo; ambos ven los tres ataques. Ninguno
ve el barco rival, ni siquiera después de la victoria.*

![Bloque 3 · listado público](capturas/15-bloque-3-listado.png)

*Captura 15. El listado aplica la misma privacidad: vacío para el anónimo y solo
la flota propia para el participante.*

### Ataque legítimo frente a edición ilegítima

Atacar el tablero rival cuando corresponde el turno es una operación prevista
por el juego: registra un ataque contra el tablero, no modifica los barcos del
rival. Editar barcos con `PUT`/`PATCH` es otra operación, sujeta a propiedad y a
las reglas de estado. Los `409` de la Captura 12 son reglas de estado, no
rechazos de propiedad.

### Conclusión del bloque

La partida se completó con tres ataques alternos y una victoria de A. La
privacidad por propietario se mantiene durante toda la partida y al finalizar.

---

## 4. Rastrear y explicar (Bloque 4)

### 4.1 ¿Dónde se exige autenticación y dónde un rol?

La cadena de seguridad está en
`config/ApiSecurityConfiguration.java`, método `apiFilterChain` (líneas
85-107). Allí se decide:

- `POST /auth/login` y `POST /auth/register` → públicos.
- `GET /api/games` y `GET /api/games/**` → públicos.
- `GET/POST /api/users` y `DELETE /api/users/{id}` → `hasRole("ADMIN")`.
- `DELETE /api/games/{id}` → `hasRole("ADMIN")`.
- Todo lo demás (`POST /join`, `/ready`, `/ships`, `/attacks`, `PUT/PATCH` de
  barcos) → `anyRequest().authenticated()`.

Por tanto, `PUT`/`PATCH` exigen **autenticación**, pero no un rol concreto. Las
únicas rutas con rol son las de administración. `@EnableMethodSecurity` y el
`@PreAuthorize` de `GameController` están comentados, así que no hay una segunda
capa de roles por anotaciones en este corte.

`JwtAuthFilter` (44-76) verifica el token y obtiene el `username`; los roles se
leen de la base de datos en cada petición y se convierten en `ROLE_*`. El
registro asigna `PLAYER` (`RegistrationService.java` 29-32). Tener una cuenta
autenticada no demuestra ser dueño de un barco: la propiedad es una relación
`Ship → Board → AppUser`, no un rol ni un dato del token. El filtro autoriza la
petición; la pertenencia del recurso se comprueba en el servicio.

![Bloque 4 · reglas de ruta y roles](capturas/18-bloque-4-codigo-seguridad.png)

*Captura 16. Reglas de autorización de `ApiSecurityConfiguration`.*

### 4.2 Recorrido de `PUT` y `PATCH`

`GameController` (89-101) delega en `GameService.replaceShip` (223-240) y
`patchShip` (242-299). Ambos:

1. bloquean la partida (`findGameForUpdate`);
2. comprueban que es continuable (`ensureSupportedGame`);
3. cargan el barco y verifican que pertenece a la partida (`findShip`,
   541-548);
4. comprueban el dueño (`ensureShipOwner`);
5. aplican las reglas de estado (`ensureShipEditable`);
6. validan la configuración (`validateShipConfiguration`);
7. solo entonces asignan los campos y guardan.

La comprobación de propiedad va **antes** de validar y modificar (comentarios en
227-228 y 249-250), de modo que un no propietario no puede provocar cambios
parciales ni deducir nada de la validación.

Relaciones del modelo:

- `Ship` tiene `game` y `board` obligatorios (`Ship.java` 14-25).
- `Board` tiene `game` obligatorio y `player` anulable (`Board.java` 15-28).
- V9 crea el tablero y mueve barcos/ataques; V10 añade `board.player_id`; V11
  añade `ready` y las referencias de creador, turno y ganador.

El chequeo que impide editar el barco ajeno es `ensureShipOwner` (550-557):

```java
private void ensureShipOwner(Ship ship) {
    String username = currentUsername();
    AppUser owner = ship.getBoard() == null ? null : ship.getBoard().getPlayer();
    if (username == null || owner == null || !username.equals(owner.getUsername())) {
        throw new AccessDeniedException("Only the board owner can edit this ship");
    }
}
```

`AccessDeniedException` se traduce en `403` con cuerpo `FORBIDDEN` en
`GlobalExceptionHandler` (29-32). Si no hay propietario, el mismo `if` devuelve
`403`: los tableros heredados sin dueño no admiten ediciones. Además, `joinGame`
rechaza entrar en una partida con un tablero sin dueño con `409` (92-95), y
`ensureSupportedGame` rechaza las partidas con dueño anteriores a V11 (527-533).

![Bloque 4 · comprobación de propiedad](capturas/19-bloque-4-codigo-propiedad.png)

*Captura 17. Orden de `replaceShip` y comprobación `ship → board → player`.*

### 4.3 Otras comprobaciones y por qué contrastar antes de confirmar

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

### 4.4 ¿Qué flota aparece en las lecturas? ¿Basta una respuesta vacía?

`GameService.toResponse` (460-500) decide según el solicitante:

1. `playerGame` es cierto si al menos un tablero tiene dueño.
2. Si el solicitante está autenticado, se busca su tablero por
   `board.player.id == usuario.id`.
3. Si `playerGame` y no hay tablero propio → `ships = []`, `attacks = []`,
   `ownBoardId = null`.
4. Si es participante → solo los barcos de su tablero; los ataques de todos, con
   `targetBoardId`.
5. Si ningún tablero tiene dueño (legado V9/V10) → respuesta completa heredada,
   también para anónimos.

Una respuesta vacía **no** demuestra que no hubo modificación: el anónimo y el
no participante reciben listas vacías aunque los barcos existan (Capturas 13 y
15). La prueba `GamePrivacyHttpTest.anonymousDetailOfPlayerGameHidesFleetAndAttacks`
coloca un barco y espera `ships` vacío para el anónimo;
`ShipUpdateHttpTest.nonOwnersCannotUpdateShip` verifica en el repositorio que el
barco no cambió tras un `403`.

La excepción de los tableros heredados sin dueño es técnica: V9 creó tableros
sin jugador y V10 dejó `player_id` anulable; esas partidas conservan la
respuesta completa anónima, pero no se crean por HTTP y `joinGame` las rechaza
con `409`. Nuestra partida nueva siempre tiene tableros con dueño, así que sus
respuestas vacías son enmascaramiento, no ausencia.

![Bloque 4 · código de privacidad en las lecturas](capturas/20-bloque-4-codigo-privacidad.png)

*Captura 18. `toResponse`: `playerGame`, `ownBoard` y filtrado de `ships`.*

### 4.5 `401`, `403` y `409`: no deducir la causa solo del número

| Tipo | Código | Dónde se produce | Cuerpo / pista | Evidencia |
|---|---|---|---|---|
| Autenticación | `401` | Cadena de seguridad / `JwtAuthFilter` | Vacío | Captura 19: sin token y token inválido |
| Rol | `403` | `hasRole("ADMIN")` en la cadena | `{"status":403,"error":"Forbidden",...}` | Captura 19: `PLAYER` en ruta `ADMIN` |
| Propiedad | `403` | `ensureShipOwner` → `AccessDeniedException` | `{"error":"FORBIDDEN","message":"Only the board owner..."}` | Capturas 8 y 19 |
| Estado | `409` | `IllegalStateException` en el servicio | `{"error":"CONFLICT","message":"..."}` | Captura 12 |
| Validación | `400` | `IllegalArgumentException` | `{"error":"BAD_REQUEST","message":"..."}` | Prueba de `startX` fuera de rango |

Los dos `403` tienen orígenes distintos: el rol se rechaza en el filtro y la
propiedad en el servicio. El cuerpo (`Forbidden` genérico frente a `FORBIDDEN` +
mensaje) y el punto del código permiten distinguirlos. Del mismo modo, hay
varios `409` con mensajes distintos (`Game is not in progress`,
`It is not your turn`, `Confirmed fleet cannot be changed`) que identifican la
regla de estado concreta.

![Bloque 4 · 401 de autenticación y 403 de autorización](capturas/16-bloque-4-401-403.png)

*Captura 19. `401` sin identidad, `403` de rol y `403` de propiedad con cuerpos
diferentes.*

---

## 5. Pruebas ejecutadas

```sh
./mvnw -Dtest=ShipUpdateHttpTest,GamePrivacyHttpTest,MultiplayerClosureHttpTest test
```

Resultado: `Tests run: 10, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS`.

![Bloque 4 · pruebas automatizadas](capturas/17-bloque-4-pruebas.png)

*Captura 20. Salida real de Maven con las 10 pruebas y 0 fallos.*

---

## 6. Limitaciones e incidencias

- H2 es en memoria: al detener la aplicación se pierden cuentas y partidas. Las
  evidencias de los bloques 1-3 se recogieron en una misma ejecución. Para los
  `401/403` de rol se reinició la aplicación y se usó una cuenta `PLAYER`
  auxiliar; esas comprobaciones no dependen de la partida anterior.
- No se modificó la seguridad de la aplicación ni se probaron servicios ajenos.
- No se incluyen cabeceras `Authorization`, contraseñas, tokens ni la clave JWT
  en las capturas.
- El corte no incluye una pantalla web; las capturas muestran las peticiones y
  respuestas HTTP reales.

---

## 7. Conclusiones

1. El dueño puede modificar su barco mientras la flota no esté confirmada
   (`200` en `PUT` y `PATCH`).
2. El rival, aun siendo participante y con token válido, recibe `403` y el
   barco permanece idéntico.
3. Una vez confirmada la flota, ni siquiera el dueño puede modificarla (`409`);
   tras un ataque tampoco. Es una regla de estado, no de propiedad.
4. La autorización combina autenticación JWT, roles de ruta, pertenencia por
   `Board.player` y reglas de estado del juego.
5. La lectura de flotas aplica privacidad por propietario. Una respuesta vacía
   no es prueba de ausencia de cambios, y la excepción de los tableros heredados
   sin dueño no se aplica a las partidas nuevas creadas por HTTP.

---

## Anexo: índice de capturas

| # | Archivo | Contenido |
|---|---|---|
| 1 | `capturas/01-bloque-1-crear-unirse.png` | Crear partida y unirse |
| 2 | `capturas/02-bloque-1-barcos.png` | Colocar un barco en cada tablero |
| 3 | `capturas/03-bloque-1-duena.png` | Estado del barco visto por la dueña |
| 4 | `capturas/04-bloque-1-rival.png` | Lo que ve la cuenta rival |
| 5 | `capturas/05-bloque-2-antes.png` | Estado inicial del barco |
| 6 | `capturas/06-bloque-2-put.png` | `PUT` del dueño y lectura posterior |
| 7 | `capturas/07-bloque-2-patch.png` | `PATCH` del dueño y lectura posterior |
| 8 | `capturas/08-bloque-2-rival.png` | `PUT`/`PATCH` del rival y lectura del dueño |
| 9 | `capturas/09-bloque-2-401.png` | `PUT` sin autenticación |
| 10 | `capturas/10-bloque-3-ready.png` | Confirmar flotas y decidir el turno |
| 11 | `capturas/11-bloque-3-ataques.png` | Tres ataques alternos y victoria |
| 12 | `capturas/12-bloque-3-409.png` | Rechazos por reglas de estado |
| 13 | `capturas/13-bloque-3-final-anonimo.png` | Lectura final sin autenticar |
| 14 | `capturas/14-bloque-3-final-jugadores.png` | Lectura final de cada jugador |
| 15 | `capturas/15-bloque-3-listado.png` | Listado público con privacidad |
| 16 | `capturas/18-bloque-4-codigo-seguridad.png` | Código: reglas de ruta y roles |
| 17 | `capturas/19-bloque-4-codigo-propiedad.png` | Código: comprobación de propiedad |
| 18 | `capturas/20-bloque-4-codigo-privacidad.png` | Código: privacidad en lecturas |
| 19 | `capturas/16-bloque-4-401-403.png` | `401` de autenticación y `403` de autorización |
| 20 | `capturas/17-bloque-4-pruebas.png` | Pruebas automatizadas |
