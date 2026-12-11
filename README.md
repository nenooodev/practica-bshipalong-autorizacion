# Práctica bshipAlong — Autorización y propiedad de flotas

Informe y evidencias de la práctica **«¿quién puede modificar una flota?»**
sobre la API [`IES-Rafael-Alberti/bshipAlong`](https://github.com/IES-Rafael-Alberti/bshipAlong).

| Dato | Valor |
|---|---|
| Corte | `cf09a6f` |
| Hash verificado | `cf09a6ff793e7bd305c7beef15ae0656dd22eff1` |
| JDK | 25 |
| Base de datos | H2 en memoria |
| Ejecución | Local, cuentas de prueba propias |

## Informe

El informe completo está en **[`informe.md`](informe.md)**. Incluye el hash
comprobado, los pasos, la tabla de controles, los estados HTTP, las evidencias
del antes y después, la secuencia de turnos y victoria, las respuestas al
análisis y las referencias a archivos y métodos.

Pull request: <https://github.com/nenooodev/practica-bshipalong-autorizacion/pull/1>
(rama `practica/evidencias` → `main`).

Documentos por bloque:

- [Bloque 1 — Preparar una partida](docs/bloque-1.md)
- [Bloque 2 — Contrastar la propiedad](docs/bloque-2.md)
- [Bloque 3 — Recorrido de juego y victoria](docs/bloque-3.md)
- [Bloque 4 — Rastrear y explicar](docs/bloque-4/00-resumen-bloque-4.md)
  - [Pregunta 1](docs/bloque-4/pregunta-1-evidencia-1-bloque-4.md)
  - [Pregunta 2](docs/bloque-4/pregunta-2-evidencia-2-bloque-4.md)
  - [Pregunta 3](docs/bloque-4/pregunta-3-evidencia-3-bloque-4.md)
  - [Pregunta 4](docs/bloque-4/pregunta-4-evidencia-4-bloque-4.md)
  - [Pregunta 5](docs/bloque-4/pregunta-5-evidencia-5-bloque-4.md)

## Resultado en una línea

El dueño puede editar su barco antes de confirmar la flota (`200`); el rival
recibe `403` y el barco no cambia; tras confirmar, ni el dueño puede editarlo
(`409`). La lectura de flotas está filtrada por `Board.player` y una respuesta
vacía no demuestra que no haya habido cambios.

## Evidencias

Las peticiones y respuestas están en [`evidence/`](evidence/), organizadas por
bloque. No contienen contraseñas, tokens ni la clave JWT. Los extractos de
código con números de línea están en
[`evidence/bloque-4/codigo-referencias.txt`](evidence/bloque-4/codigo-referencias.txt).

## Reproducción

```sh
git clone https://github.com/IES-Rafael-Alberti/bshipAlong.git
cd bshipAlong
git checkout cf09a6f
git rev-parse HEAD

export APP_SECURITY_JWT_SECRET="$(openssl rand -base64 32)"
./mvnw spring-boot:run
```

La API escucha en `http://localhost:8080` y usa H2 en memoria: los datos se
pierden al detenerla. Las credenciales de prueba no forman parte de este
repositorio.
