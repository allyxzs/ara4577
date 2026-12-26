# Cronista de Escape Room Casero · ARA 4577

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4577/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4577/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Escape Room Casero logo">

**Cronista de escape room casero con línea de tiempo, hitos, notas y retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Cronista de escape room casero con línea de tiempo, hitos, notas y retrospectiva. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe la historia mientras está caliente: quién jugó, el punto de giro y la frase que todos repetirán por años.
- Un escape room casero son tres buenas cerraduras y una historia: prueba cada pista con un amigo antes de la fiesta y ten siempre escalera de pistas.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la mesa es para las personas primero.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus juegos o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:45770> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Recuerdos por registrar (montajes de escape room)** = `34.0`
- **Ya registrados** = `8.5`
- **Registrados por semana** = `3.0`
- **Semanas de la retrospectiva** = `6.0`

Salidas:

- **Falta registrar**: `25.5`
- **Necesario por semana**: `4.25`
- **Proyección de registrados**: `26.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4577 demo
Home Escape Room Chronicler
{"agent": "ara4577", "name": "Home Escape Room Chronicler", "inputs": [34.0, 8.5, 3.0, 6.0], "result": [25.5, 4.25, 26.5, 25.0]}
$ ./bin/ara4577 calculate 34.0 8.5 3.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4577","port":45770}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de juego nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin apuestas y sin dinero real, sin cuentas y sin rastreo. El contenido de dados y suerte enseña solo probabilidad y nunca recomienda apostar. Un escape room casero son tres buenas cerraduras y una historia: prueba cada pista con un amigo antes de la fiesta y ten siempre escalera de pistas.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (45xx · Juegos de Tablero, RPG y Juegos Analógicos).
