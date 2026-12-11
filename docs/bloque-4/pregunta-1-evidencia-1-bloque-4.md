# Pregunta 1 / Evidencia 1 — Bloque 4

## ¿Dónde se determina si una ruta exige autenticación y dónde se exige un rol?

La decisión de ruta está en la cadena de Spring Security,
`src/main/java/es/daw2a/bshipalong/config/ApiSecurityConfiguration.java`,
método `apiFilterChain` (líneas 85-107):

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.POST, "/auth/login", "/auth/register").permitAll()
        .requestMatchers(HttpMethod.GET, "/api/games", "/api/games/**").permitAll()
        .requestMatchers(HttpMethod.GET, "/api/users").hasRole("ADMIN")
        .requestMatchers(HttpMethod.POST, "/api/users").hasRole("ADMIN")
        .requestMatchers(HttpMethod.DELETE, "/api/users/{id}").hasRole("ADMIN")
        .requestMatchers(HttpMethod.DELETE, "/api/games/{id}").hasRole("ADMIN")
        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
        .anyRequest().authenticated())
```

Consecuencias para las operaciones de esta práctica:

| Ruta | Regla |
|---|---|
| `GET /api/games`, `GET /api/games/**` | Pública (`permitAll`) |
| `POST /auth/login`, `POST /auth/register` | Públicas |
| `GET/POST /api/users`, `DELETE /api/users/{id}` | Requieren rol `ADMIN` |
| `DELETE /api/games/{id}` | Requiere rol `ADMIN` |
| `POST /api/games/{id}/join`, `/ready`, `/ships`, `/attacks` | `anyRequest().authenticated()` |
| `PUT/PATCH /api/games/{id}/ships/{shipId}` | `anyRequest().authenticated()` |

Por tanto, `PUT` y `PATCH` exigen **autenticación**, pero no un rol concreto:
cualquier cuenta autenticada (en el flujo normal, `PLAYER`) puede intentar la
petición. La autorización por rol se aplica únicamente en las rutas marcadas
con `hasRole("ADMIN")`. El `@EnableMethodSecurity` y el `@PreAuthorize` de
`GameController` están comentados (`ApiSecurityConfiguration.java` línea 33 y
`GameController.java` líneas 81-82), así que no hay una segunda capa de roles
por anotaciones en este corte.

Los roles no viajan en el token: `JwtAuthFilter` verifica la firma y obtiene el
`username`, pero lee las autoridades de la base de datos en cada petición
(`security/JwtAuthFilter.java` líneas 54-70):

```java
// El token solo demuestra la identidad; los roles se leen del
// catálogo persistido en cada petición, nunca del propio token.
String username = verified.username();
var account = users.findWithRolesByUsername(username) ...
var authorities = account.get().getRoles().stream()
        .map(role -> new SimpleGrantedAuthority("ROLE_" + role.getName()))
        .toList();
```

El registro asigna el rol `PLAYER`
(`security/RegistrationService.java` líneas 29-32). Las dos cuentas de la
práctica son, por tanto, `ROLE_PLAYER`; ninguna es `ADMIN`.

## ¿Por qué tener una cuenta autenticada no demuestra ser dueño de un barco?

Porque la autenticación responde a **quién eres** (el `subject` del JWT), pero
la propiedad de un barco es una **relación de datos**: `Ship → Board → AppUser`.
El filtro de seguridad no conoce el barco concreto de la URL; solo decide si la
petición lleva una identidad válida. La relación está modelada así:

- `Ship.board` es obligatorio (`domain/Ship.java` líneas 20-25).
- `Board.player` es una relación anulable a `app_user`
  (`domain/Board.java` líneas 21-24), añadida por
  `V10__add_board_player.sql`.
- El tablero se creó en `V9__create_board_inherit.sql` y los barcos se
  trasladaron a él.

Tener token solo prueba que la cuenta existe y está activa. Para saber si el
barco es suyo hay que cargar el barco, su tablero y el jugador de ese tablero, y
comparar el `username`; eso ocurre en `GameService.ensureShipOwner` (ver
pregunta 2), no en la cadena de seguridad. El rol `PLAYER` tampoco distingue
propietarios: ambos jugadores tienen el mismo rol.

## Evidencia

- `PUT` del rival con token válido → `403 FORBIDDEN`
  (`evidence/bloque-2/b2-06-rival-put.http.txt`).
- `PATCH` del rival → `403 FORBIDDEN`
  (`evidence/bloque-2/b2-07-rival-patch.http.txt`).
- `PUT` sin token → `401` (`evidence/bloque-2/b2-10-anon-put-no-token.http.txt`).
- Una cuenta `PLAYER` intentando una ruta `ADMIN` → `403`
  (`evidence/bloque-4/b4-01-rol-player-delete-game.http.txt` y
  `b4-02-rol-player-list-users.http.txt`).
- Prueba automatizada: `ShipUpdateHttpTest.nonOwnersCannotUpdateShip` comprueba
  que tanto el rival como una cuenta ajena reciben `403`, y después verifica en
  el repositorio que el barco sigue igual.

## Referencias

- `config/ApiSecurityConfiguration.java` (85-107)
- `security/JwtAuthFilter.java` (44-76)
- `security/RegistrationService.java` (29-32)
- `domain/Ship.java` (14-25), `domain/Board.java` (15-28)
- `db/migration/V9__create_board_inherit.sql`, `V10__add_board_player.sql`
- `service/GameService.java` (550-557)
