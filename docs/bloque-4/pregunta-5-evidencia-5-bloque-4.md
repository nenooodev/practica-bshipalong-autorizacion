# Pregunta 5 / Evidencia 5 — Bloque 4

## Tres rechazos distintos: autenticación, autorización y estado

Los tres pueden aparecer en la misma ruta (`PUT /api/games/{id}/ships/{shipId}`),
pero los produce capas distintas y con cuerpos distintos. El estado HTTP por sí
solo no basta: hay que mirar el cuerpo, el mensaje y el punto del código que lo
genera.

### 1. Falta de autenticación → `401`

La cadena de seguridad exige autenticación para cualquier ruta no pública
(`ApiSecurityConfiguration.java` línea 103: `anyRequest().authenticated()`). Si
no hay token válido, interviene `BearerTokenAuthenticationEntryPoint`
(líneas 104-105). `JwtAuthFilter` también devuelve `401` si el token es inválido,
está caducado, la cuenta no existe, está desactivada o no tiene hash
(`security/JwtAuthFilter.java` líneas 44-67).

Evidencias:

| Petición | Estado | Cuerpo |
|---|---|---|
| `PUT /api/games/1/ships/1` sin token (`b2-10-anon-put-no-token`) | `401` | vacío |
| `GET /api/users` sin token (`b4-03-anon-list-users`) | `401` | vacío |
| `PUT /api/games/999/ships/1` con token inválido (`b4-04-token-invalido-put`) | `401` | vacío |

Matiz: `GET /api/games` y `GET /api/games/**` son públicos
(`ApiSecurityConfiguration.java` línea 93). Un `200` en una lectura pública no
significa que el solicitante esté autorizado a ver la flota; la respuesta puede
venir enmascarada por `toResponse` (pregunta 4).

### 2. Falta de autorización → `403`

Hay dos fuentes diferentes:

#### 2.a. Rol insuficiente (cadena de seguridad)

Las rutas de administración usan `hasRole("ADMIN")`
(`ApiSecurityConfiguration.java` líneas 94-98). Una cuenta `PLAYER` autenticada
recibe `403` antes de llegar al controlador:

| Petición con `PLAYER` | Estado | Cuerpo |
|---|---|---|
| `DELETE /api/games/999` (`b4-01-rol-player-delete-game`) | `403` | `{"status":403,"error":"Forbidden","path":"/api/games/999"}` |
| `GET /api/users` (`b4-02-rol-player-list-users`) | `403` | `{"status":403,"error":"Forbidden","path":"/api/users"}` |

El cuerpo es el error por defecto del despacho `/error`, no el `ErrorPayload`
del `GlobalExceptionHandler`.

#### 2.b. No ser dueño del recurso (servicio)

`GameService.ensureShipOwner` lanza `AccessDeniedException`
(`GameService.java` líneas 550-557). `GlobalExceptionHandler` la convierte en
`403` con un cuerpo propio (`web/GlobalExceptionHandler.java` líneas 29-32):

```json
{"error":"FORBIDDEN","message":"Only the board owner can edit this ship","timestamp":"..."}
```

Evidencias: `b2-06-rival-put.http.txt` y `b2-07-rival-patch.http.txt`.

Este es el punto clave para no deducir la causa solo del número: **los dos son
`403`**, pero el rol se rechaza en el filtro y la propiedad en el servicio. El
cuerpo (`Forbidden` genérico frente a `FORBIDDEN` + mensaje) y el código lo
distinguen.

### 3. Regla de estado → `409`

`IllegalStateException` se traduce en `409 CONFLICT`
(`web/GlobalExceptionHandler.java` líneas 33-36). Son reglas del juego, no
problemas de identidad ni de propiedad:

| Regla | Código | Evidencia real |
|---|---|---|
| La partida aún no está en curso | `attack` líneas 309-311 | `b3-02-attack-a-too-early` → `409 Game is not in progress` |
| No es el turno | `attack` líneas 320-322 | `b3-04-attack-b-out-of-turn` → `409 It is not your turn` |
| Flota ya confirmada | `ensureFleetEditable` líneas 535-539 | `b3-05-edit-after-ready` → `409 Confirmed fleet cannot be changed` |
| Partida terminada | `ensureShipEditable` líneas 561-564 | `b3-19-attack-after-won` → `409 Game is not in progress` |
| Primer ataque ya realizado | `ensureShipEditable` líneas 565-567 | `ShipUpdateHttpTest.editAfterAttackReturns409ThroughHttp` |
| Unirse dos veces / partida llena / terminada | `joinGame` líneas 81-90 | pruebas de `GamePlayerAssociationTest` y `MultiplayerClosureHttpTest` |

El `409` del dueño en `b3-05` es especialmente claro: la cuenta **sí** es la
propietaria; lo que impide el cambio es que su flota ya está confirmada. Si se
dedujera «no es el dueño» solo por el `403/409`, se llegaría a una conclusión
falsa.

### 4. Caso adicional: datos inválidos → `400`

No es un rechazo de seguridad, sino de validación. `IllegalArgumentException`
se traduce en `400 BAD_REQUEST` (`GlobalExceptionHandler.java` líneas 24-27).
Ejemplo: `PATCH` con `startX = 4294967296`
(`ShipUpdateHttpTest.outOfRangePatchReturns400AndKeepsShip`) devuelve `400` y
el barco no cambia. Conviene no confundirlo con el `409` de estado ni con el
`403` de propiedad.

## Cómo distinguirlos sin fiarse solo del número HTTP

1. **`401`**: no hay identidad utilizable. Cuerpo vacío del entry point bearer.
2. **`403` + cuerpo `{"status":403,"error":"Forbidden","path":...}`**: identidad
   válida pero rol insuficiente; lo produjo la cadena de seguridad.
3. **`403` + cuerpo `{"error":"FORBIDDEN","message":"Only the board owner..."}`**:
   identidad válida y rol suficiente, pero el recurso no pertenece al
   solicitante; lo produjo `ensureShipOwner` en el servicio.
4. **`409` + `{"error":"CONFLICT","message":"..."}`**: identidad y propiedad
   correctas (o al menos no evaluadas como fallo), pero una regla de estado
   impide la operación. El mensaje concreto (`Game is not in progress`,
   `It is not your turn`, `Confirmed fleet cannot be changed`) identifica cuál.
5. **`400` + `{"error":"BAD_REQUEST","message":"..."}`**: el cuerpo o la
   configuración del barco no son válidos.

Las pruebas de `ShipUpdateHttpTest`, `GamePrivacyHttpTest` y
`MultiplayerClosureHttpTest` (10 pruebas, 0 fallos) refuerzan estas
distinciones en el propio repositorio:
`evidence/bloque-4/tests-resumen.txt`.

## Referencias

- `config/ApiSecurityConfiguration.java` (91-105)
- `security/JwtAuthFilter.java` (44-76)
- `service/GameService.java` (81-90, 309-322, 535-539, 550-557, 559-568)
- `web/GlobalExceptionHandler.java` (24-36)
- `web/ShipUpdateHttpTest.java`, `web/GamePrivacyHttpTest.java`,
  `web/MultiplayerClosureHttpTest.java`
