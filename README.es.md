# orbit

[English](README.md)

`orbit` trae una app de [OrbitApp](https://orbitapp.bitlakelab.com) a una
carpeta de tu PC. Tú o tu agente de programación la cambian, la abren y la
prueban ahí, y a OrbitApp solo sube lo que está listo.

En este repositorio están la guía de instalación y el plugin para agentes. El
comando se descarga de orbitapp.bitlakelab.com.

## Instalar

En macOS y Linux:

```sh
curl -fsSL https://orbitapp.bitlakelab.com/cli/install.sh | sh
```

En Windows, ejecútalo dentro de [WSL](https://learn.microsoft.com/es-es/windows/wsl/install).

El instalador comprueba la descarga con su suma publicada y deja `orbit` en
`~/.local/bin`. Si esa carpeta no está en tu `PATH`, te dice cómo añadirla.
Para actualizar, ejecuta la misma línea otra vez.

## Empezar

Necesitas una app en OrbitApp que puedas construir. Si no tienes ninguna,
créala antes allí.

```sh
orbit clone mi-app      # se abre el navegador: elige la app y qué puede hacer este equipo
cd mi-app
orbit dev               # abre la app aquí y sigue los archivos al guardarlos
orbit test              # pasa sus tests aquí
orbit push -m "Qué cambió y por qué"
```

`orbit push` cambia el borrador, que no ven quienes usan la app. Lo revisas y
lo publicas desde la web.

La primera vez, `orbit dev` y `orbit test` descargan lo que ejecuta la app
(unos 20 MB) y, si no tienes la versión 7 o posterior, MongoDB.

## Comandos

| Comando | Qué hace |
|---|---|
| `orbit status` | qué cambió aquí y en OrbitApp |
| `orbit check` | compila la app en este equipo |
| `orbit dev` | la abre en este equipo; `--with <id del test>` empieza con los registros de ese test |
| `orbit test` | pasa sus tests en este equipo; con `--remote`, en OrbitApp |
| `orbit pull` / `orbit push` | trae lo que cambió / lo envía al borrador |
| `orbit publish` | publica el borrador, si este equipo tiene permiso |
| `orbit docs` / `orbit modules` | el lenguaje de las apps / con qué se pueden hacer |
| `orbit logout` | quita el permiso a este equipo |

## Con un agente de programación

La carpeta de una app ya trae lo que un agente necesita: una guía
(`AGENTS.md`) y las herramientas (`.mcp.json`). Abre ahí tu agente y pídele el
cambio.

Para empezar desde cualquier carpeta en Claude Code, instala el plugin:

```sh
claude plugin marketplace add Bit-Lake-Lab/orbit
claude plugin install orbitapp@orbitapp
```

En Codex:

```sh
codex mcp add orbit -- orbit mcp
```

## Sin instalar nada

Si tu agente no puede instalar `orbit`, conéctalo por internet a este servidor
MCP:

```
https://orbitapp.bitlakelab.com/mcp
```

Al conectarlo se abre el navegador: entra, elige una app y qué puede hacer el
agente. Trabaja en el borrador de OrbitApp, sin archivos en tu PC. En Claude
Code:

```sh
claude mcp add --transport http orbitapp https://orbitapp.bitlakelab.com/mcp
```

y apruébalo con `/mcp`. Si tienes un PC, `orbit` sigue siendo la mejor opción:
abre la app entera y pasa sus tests ahí.

## Qué puede hacer

- El permiso es de una sola app, caduca y se puede quitar desde tu cuenta.
- No abre los registros reales de la app, tu cuenta ni tus otras apps.
- Publicar es un permiso aparte, y nunca viene marcado.
- Lo que abres con `orbit dev` se queda en tu PC: no se envían correos,
  webhooks ni cobros.

## Ayuda

Abre un issue aquí. No incluyas tokens ni datos de tu app.
