# Jardín ahorrador de agua · Calendario de siembra · ARA 3487

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Convierte el día de siembra de camas secas en germinación, cosecha y siembras sucesivas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Convierte el día de siembra de camas secas en germinación, cosecha y siembras sucesivas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El día del año es un mapa, no el clima: ajústalo a tu zona.
- Los días de germinación suponen calor; el suelo frío espera.
- La siembra sucesiva convierte una cosecha en una temporada de cosechas.
- Anota las fechas reales; el año que viene te lo agradecerás.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:34870> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Día de siembra del año (1-365)** = `60.0`
- **Germinación (días)** = `10.0`
- **Días hasta la cosecha** = `80.0`
- **Intervalo de sucesión (días)** = `14.0`

Salidas:

- **Día de germinación**: `70.0`
- **Día de cosecha**: `140.0`
- **Próxima siembra (día)**: `74.0`
- **Duración de la temporada (días)**: `70.0`

```console
$ ./bin/ara3487 demo
Water-Wise Garden Sowing Calendar
{"agent": "ara3487", "name": "Water-Wise Garden Sowing Calendar", "inputs": [60.0, 10.0, 80.0, 14.0], "result": [70.0, 140.0, 74.0, 70.0]}
$ ./bin/ara3487 calculate 60.0 10.0 80.0 14.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3487","port":34870}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no recomendación agronómica profesional: espaciado, agua y fechas son estimaciones iniciales para un jardín casero. Suelo, clima, cultivar y plagas lo cambian todo: observa tus plantas, sigue el sobre de semillas y la guía local, y ajusta. Nada aquí sustituye a un agrónomo para cultivo comercial.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
