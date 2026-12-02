# Panel de expertos

Skill de Codex para contrastar hipótesis, verificar resultados y guardar una investigación que se pueda revisar. Está pensada principalmente para ciencia y se adapta a otros ámbitos, como marketing.

## Instalación

Con Git instalado, clona el repositorio en la carpeta de skills de Codex.

**macOS y Linux**

```bash
git clone https://github.com/L10IA/panel-de-expertos.git "${CODEX_HOME:-$HOME/.codex}/skills/panel-de-expertos"
```

**Windows (PowerShell)**

```powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
git clone https://github.com/L10IA/panel-de-expertos.git (Join-Path $codexDir 'skills/panel-de-expertos')
```

## Uso

Abre un chat de Codex en tu proyecto y escribe algo como esto.

> Usa `$panel-de-expertos` para investigar si la intervención A mejora el rendimiento con los datos de este proyecto. Contrasta explicaciones rivales y guarda el expediente.

El modo automático ejecuta hasta tres rondas por defecto. Pide **modo dirigido** para completar una sola ronda y decidir tú si se abre otra.

## Licencia

Disponible bajo la [licencia MIT](LICENSE).
