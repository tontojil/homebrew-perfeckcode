# Homebrew tap de PerfeckCode

Fórmula de Homebrew para [PerfeckCode](https://github.com/tontojil/PerfeckCode): un solo binario que instala agentes, skills, reglas y hooks en Claude Code, Codex CLI, OpenCode v1/v2 y Antigravity.

## Instalar

```bash
brew install tontojil/perfeckcode/perfeckcode
```

O en dos pasos, si prefiere tener el tap agregado:

```bash
brew tap tontojil/perfeckcode
brew install perfeckcode
```

El binario queda en el prefijo de Homebrew. Después de instalarlo, aplique los assets:

```bash
perfeckcode install
```

## Actualizar

```bash
brew upgrade perfeckcode
```

Cada release de PerfeckCode necesita que esta fórmula se actualice antes: Homebrew detecta versiones nuevas leyendo el `version` de la fórmula, no consultando GitHub. Mientras la fórmula no se actualice, `brew upgrade` no ofrecerá la versión nueva.

## Qué verifica

El `sha256` de cada archivo proviene del `checksums.txt` del release correspondiente, así que Homebrew detecta cualquier archivo corrupto o alterado antes de instalar.

Además, los artefactos llevan una atestación de procedencia de build firmada por GitHub, que se puede comprobar aparte:

```bash
gh attestation verify <archivo> --repo tontojil/PerfeckCode
```

Son garantías distintas: el checksum responde "¿este archivo es el que se publicó?", la atestación responde "¿qué workflow, commit y repositorio lo produjeron?".

## Desinstalar

```bash
brew uninstall perfeckcode
brew untap tontojil/perfeckcode
```

Esto quita el binario. Los assets ya copiados a sus directorios de configuración se quitan con `perfeckcode uninstall`.

## Mantenimiento

La fuente de verdad de la fórmula es `packaging/homebrew/perfeckcode.rb` en el [repositorio principal](https://github.com/tontojil/PerfeckCode). En cada release se copia aquí con el `version` y los cuatro `sha256` tomados de `checksums.txt`; el procedimiento completo está en el README de esa carpeta.
