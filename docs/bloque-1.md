# Bloque 1 — Preparar una partida

## Objetivo

Registrar dos cuentas de prueba, crear una partida con la primera, unirse con la
segunda, colocar un barco válido en cada tablero y guardar el estado del barco
del primer jugador **antes de confirmar las flotas**.

## Entorno y corte verificado

| Comprobación | Resultado |
|---|---|
| Repositorio | `https://github.com/IES-Rafael-Alberti/bshipAlong.git` |
| Corte solicitado | `cf09a6f` |
| `git rev-parse HEAD` | `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` |
| JDK | Temurin 25.0.4.1 |
| OpenSSL | 4.1.0 |
| Base de datos | H2 en memoria (`jdbc:h2:mem:bshipalong`) |
| Arranque | `APP_SECURITY_JWT_SECRET="$(openssl rand -base64 32)" ./mvnw spring-boot:run` |
| API | `http://localhost:8080` |

La evidencia completa del entorno está en
`evidence/bloque-1/entorno-y-hash.txt`. La clave JWT se generó en el arranque y
no se guardó en el repositorio. Las cuentas se denominan **Cuenta A (creadora)**
y **Cuenta B (rival)** en todo el informe; sus nombres y contraseñas de prueba
se omiten deliberadamente.

## Pasos realizados

1. `POST /auth/register` con cada cuenta → `201`.
2. `POST /auth/login` con cada cuenta → `200`. El token se conservó fuera del
   repositorio y se envió como `Authorization: Bearer <token>`.
3. `POST /api/games` con la Cuenta A y `{"boardSize":10}` → `201`.
4. `POST /api/games/1/join` con la Cuenta B → `200`.
5. `POST /api/games/1/ships` con cada cuenta para colocar un barco.
6. `GET /api/games/1` con la Cuenta A (dueña) y con la Cuenta B (rival).

Comandos representativos, sin credenciales ni tokens reales:

```sh
curl -s -X POST http://localhost:8080/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"<cuenta-a>","password":"<oculta>"}'

curl -s -X POST http://localhost:8080/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"<cuenta-a>","password":"<oculta>"}'

curl -s -X POST http://localhost:8080/api/games \
  -H "Authorization: Bearer $TOKEN_A" \
  -H 'Content-Type: application/json' \
  -d '{"boardSize":10}'

curl -s -X POST http://localhost:8080/api/games/1/join \
  -H "Authorization: Bearer $TOKEN_B"

curl -s -X POST http://localhost:8080/api/games/1/ships \
  -H "Authorization: Bearer $TOKEN_A" \
  -H 'Content-Type: application/json' \
  -d '{"shipName":"Patrulla","length":2,"startX":0,"startY":0,"isHorizontal":true}'
```

## Identificadores obtenidos

| Dato | Valor | Fuente |
|---|---|---|
| `gameId` | `1` | `Location` de `POST /api/games` y cuerpo de la respuesta |
| `creatorBoardId` | `1` | respuesta de creación |
| Tablero de la Cuenta B (`ownBoardId` al unirse) | `2` | `POST /api/games/1/join` |
| Barco de la Cuenta A | `id = 1`, `Patrulla` | `GET /api/games/1` con Cuenta A |
| Barco de la Cuenta B | `id = 2`, `Guardia` | `GET /api/games/1` con Cuenta B |

Los identificadores están en `evidence/bloque-1/b1-11-identificadores.json`.

## Estado antes de confirmar las flotas

La partida queda en `PENDING` (ninguna flota confirmada). El dueño ve su barco:

```json
{
  "id": 1,
  "boardSize": 10,
  "status": "PENDING",
  "ships": [
    {"id": 1, "shipName": "Patrulla", "length": 2, "startX": 0, "startY": 0,
     "isHorizontal": true, "sunk": false}
  ],
  "attacks": [],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": null,
  "ownBoardId": 1
}
```

Evidencia: `evidence/bloque-1/b1-09-owner-detail-before-ready.http.txt`
(`200`).

La Cuenta B, en cambio, ve únicamente su propia flota (`Guardia`), no la de la
Cuenta A, aunque ambas existen en la misma partida:

```json
{
  "ships": [
    {"id": 2, "shipName": "Guardia", "length": 2, "startX": 7, "startY": 7,
     "isHorizontal": true, "sunk": false}
  ],
  "ownBoardId": 2
}
```

Evidencia: `evidence/bloque-1/b1-10-rival-detail-before-ready.http.txt`
(`200`). Esta separación de tableros es la que permite contrastar propiedad en
el bloque 2 sin que el rival pueda siquiera leer el barco objetivo.

## Tabla de comprobaciones del bloque

| # | Petición | Cuenta | Estado HTTP | Evidencia |
|---|---|---|---|---|
| 1 | `POST /auth/register` | A | `201` | `b1-01-register-a.http.txt` |
| 2 | `POST /auth/register` | B | `201` | `b1-02-register-b.http.txt` |
| 3 | `POST /auth/login` | A | `200` | `b1-03-login-a.http.txt` |
| 4 | `POST /auth/login` | B | `200` | `b1-04-login-b.http.txt` |
| 5 | `POST /api/games` | A | `201` | `b1-05-create-game.http.txt` |
| 6 | `POST /api/games/1/join` | B | `200` | `b1-06-join-b.http.txt` |
| 7 | `POST /api/games/1/ships` (`Patrulla`) | A | `201` | `b1-07-place-a.http.txt` |
| 8 | `POST /api/games/1/ships` (`Guardia`) | B | `201` | `b1-08-place-b.http.txt` |
| 9 | `GET /api/games/1` | A (dueña) | `200` | `b1-09-owner-detail-before-ready.http.txt` |
| 10 | `GET /api/games/1` | B (rival) | `200` | `b1-10-rival-detail-before-ready.http.txt` |

## Conclusión del bloque

La partida existe con dos tableros con dueño, cada jugador tiene un barco
válido y las flotas siguen sin confirmar (`status = PENDING`). El barco que se
usará en el bloque 2 es `id = 1` (`Patrulla`, longitud 2, en `(0,0)`,
horizontal), propiedad de la Cuenta A.
