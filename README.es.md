# Organizador de Oficina en Casa Funcional · ARA 4991

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4991/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4991/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Oficina en Casa Funcional logo">

**Organizador de oficina en casa funcional con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de oficina en casa funcional con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su estante: etiqueta materiales, recortes y herrajes una vez y la preparación deja de comerse la primera media hora en el banco.
- La oficina en casa funciona cuando silla, pantalla y luz coinciden: pies en el suelo, pantalla a un brazo de distancia, luz del día de lado y cables fuera del suelo.
- El progreso es información, no presión: una semana de taller más lenta es un dato para el plan, y el tiempo de curado y el descanso de manos y ojos van antes que la prisa por la entrega.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, tus planos, tus fotos de la casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:49910> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (estaciones de trabajo)** = `32.0`
- **Ya organizados** = `8.0`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `9.0`

Salidas:

- **Falta organizar**: `24.0`
- **Necesario por semana**: `2.67`
- **Proyección de organizados**: `26.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4991 demo
Functional Home Office Organizer
{"agent": "ara4991", "name": "Functional Home Office Organizer", "inputs": [32.0, 8.0, 2.0, 9.0], "result": [24.0, 2.67, 26.0, 25.0]}
$ ./bin/ara4991 calculate 32.0 8.0 2.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4991","port":49910}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus planos y fotos de la casa nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y los planos y fotos de la casa quedan solo en este dispositivo. Respeta los derechos de diseño; usa planos comerciales bajo su licencia. Estructura, electricidad y gas son trabajo de profesionales habilitados. La oficina en casa funciona cuando silla, pantalla y luz coinciden: pies en el suelo, pantalla a un brazo de distancia, luz del día de lado y cables fuera del suelo.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (49xx · Diseño, Objetos e Interiores).
