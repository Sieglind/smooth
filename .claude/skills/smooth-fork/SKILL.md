---
name: smooth-fork
description: Cómo trabajar en el fork Sieglind/smooth (fork de fursonek/smooth, shell de Windows 11 en Rust). Úsala al añadir o cambiar una función, corregir algo, abrir o fusionar una PR, sacar una versión, resolver una fusión con upstream o instalar una compilación local.
---

# Trabajar en el fork de Smooth

Este repositorio es un fork de `fursonek/smooth` mantenido en `Sieglind/smooth`. Lo que se fusiona en `main` **se publica solo**: cada push a `main` compila y crea una release, y el Smooth instalado se actualiza desde ahí. Por eso `main` solo recibe PRs ya terminadas.

## Reglas que no se saltan

1. **Nunca empujes commits directamente a `main`.** Rama → PR → fusión. Un push a `main` es una release.
2. **No fusiones una PR sin que el usuario lo pida.** Abre la PR, espera al CI, da el enlace y para. Fusionar es publicar.
3. **Una PR es una función completa**, no cada commit suelto. Se pueden hacer varios commits en la rama; solo la fusión publica.
4. **Correo de git: el `noreply` de GitHub**, nunca el personal: `73443385+Sieglind@users.noreply.github.com` (ya está en `git config --local`). Comprueba con `git config --local user.email` antes del primer commit.
5. **Nada de secretos en el repositorio**: ni el token ni rutas personales. El token vive en la variable de usuario `GH_TOKEN` y en el secreto `SYNC_TOKEN` del repositorio.
6. **Confirma con el usuario antes de acciones que salen del PC** que no estén dentro de este flujo (borrar ramas o releases ajenas, tocar ajustes del repositorio, abrir PRs hacia upstream).

## Piezas que hay que conocer

- Remotos: `origin` = `Sieglind/smooth` (el fork), `upstream` = `fursonek/smooth`. Rama principal: `main`.
- Versiones: `X.Y.Z.N` = versión de upstream + `N` commits propios del fork sobre esa release (sin contar fusiones). Se calcula sola en `.github/workflows/fork-release.yml`; **no toques `version` en `Cargo.toml`**, es de upstream y causaría conflictos. Squash en la PR suma 1; un merge commit suma tantos como commits tenga la rama.
- Las releases del fork se etiquetan **sin `v`** (`0.6.0.4`), para no chocar con las etiquetas `v*` copiadas de upstream.
- `SMOOTH_REPO` (al compilar) fija de dónde se actualiza el programa; `SMOOTH_FORK_BUILD` fija el cuarto número. **Los tests se ejecutan sin ninguna de las dos**: `Version::own()` y `REPO` tienen tests que suponen los valores de upstream.
- Cada día a las 05:17 UTC el workflow fusiona la última release de upstream en `main`. Si hay conflictos abre un issue y no publica nada.
- Mantén los cambios **pequeños y localizados**: cada línea tocada en un archivo de upstream es un posible conflicto al fusionar sus versiones. Código nuevo en funciones o archivos propios mejor que reescribir el de ellos.

## Hacer una función, paso a paso

1. Partir de `main` al día:
   ```
   git fetch origin
   git checkout -B main origin/main
   git checkout -b feature/<nombre-corto>
   ```
2. Leer antes de escribir: `docs/DESIGN.md` y `CONTRIBUTING.md` (reglas de upstream, ver abajo). Imitar el patrón de la función más parecida (por ejemplo, la isla de GPU se hizo copiando la de CPU).
3. Compilar y probar a menudo. En PowerShell hace falta el PATH de Rust y de `gh`:
   ```
   $env:Path = "$env:USERPROFILE\.cargo\bin;" + [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
   $env:GH_TOKEN = [Environment]::GetEnvironmentVariable("GH_TOKEN","User")
   cargo build -p smooth-shell --profile fast        # unos segundos
   ```
4. Antes de abrir la PR, las tres comprobaciones de upstream, **con los mismos avisos que su CI** (`RUSTFLAGS=-Dwarnings`):
   ```
   cargo fmt --all
   $env:RUSTFLAGS="-Dwarnings"; cargo clippy --workspace --all-targets --locked --keep-going; Remove-Item Env:RUSTFLAGS
   cargo test --workspace --locked
   ```
   Si `cargo fmt --all --check` da diferencias, el CI falla.
5. Commits en inglés, en imperativo, con cuerpo que explique el porqué. Terminar con la línea de coautoría que indique la sesión de Claude Code (`Co-Authored-By: …`).
6. Subir la rama y abrir la PR **hacia el fork**, nunca hacia upstream por defecto:
   ```
   git push -u origin feature/<nombre>
   gh pr create --repo Sieglind/smooth --base main --head feature/<nombre> --title "<título>" --body "<qué, por qué, cómo se probó>"
   ```
   El cuerpo de la PR termina con la línea `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
7. Esperar al CI: `gh pr checks <n> --repo Sieglind/smooth --watch`. Si falla, arreglar en la misma rama.
8. Dar al usuario el enlace y esperar su orden. Cuando la dé: `gh pr merge <n> --repo Sieglind/smooth --squash --delete-branch`.
9. Comprobar la publicación: `gh run list --repo Sieglind/smooth --workflow fork-release --limit 1`, luego `gh release list --repo Sieglind/smooth`. La release nueva debe llamarse `X.Y.Z.N`.
10. El Smooth instalado ofrecerá la actualización en la píldora (un clic). Para no esperar, instalar la compilación local, **siempre con la dirección del fork**:
    ```
    $env:SMOOTH_REPO="Sieglind/smooth"; cargo build --release --locked -p smooth-shell; Remove-Item Env:SMOOTH_REPO
    target\release\smooth.exe --install
    ```
    Una compilación sin `SMOOTH_REPO` se actualizaría desde upstream y perdería los cambios del fork.

## Reglas de upstream que se aplican también aquí (de `CONTRIBUTING.md`)

- La lógica va en `core`, con un test. Un bug con test lleva un test que fallaba antes del arreglo.
- Un cambio de vista lleva imágenes: `target\release\smooth.exe --render <vista> out.png`, tema oscuro y claro (`light`), y una vez con `de` o `ru` (textos más largos). Mirarlas de verdad antes de dar el cambio por bueno.
- Todo texto de la interfaz pasa por `tr("…")`; el inglés es la clave. **Un texto nuevo debe añadirse a los 15 archivos de `crates/core/src/lang/`** (`cs de es fr hu it ja ko pl pt ru tr vi zh-cn zh-tw`, `en.txt` no), con el formato `Clave = Traducción`. El test `catalogs_are_whole` falla si falta uno. Un texto con valores usa `{}`, nunca trozos pegados.
- Nada debe ejecutarse mientras no pasa nada: tras tocar temporizadores o animaciones, mira el procesador de una copia en reposo.
- Lo que toque la barra de Windows debe sobrevivir a `taskkill /F` en cualquier momento.
- `unsafe` solo en `platform`, `compose` y los pocos archivos de ventana de `shell`, junto a la llamada que lo necesita.
- Dependencias nuevas, solo con razón. Activar una característica del crate `windows` ya fijado (`=0.62.2`) en `Cargo.toml` no es una dependencia nueva.

## Probar sin riesgo

- `target\fast\smooth.exe --try` (o `release`) arranca junto a la barra de Windows, sin ocultarla ni tomar teclas. Úsalo mientras se desarrolla.
- Sin `--try` oculta la barra de Windows y toma `Win`, `Win+V` y `Alt+Tab`. Si algo va mal: `smooth.exe --quit`, o `smooth.exe --restore` para recuperar la barra. Solo admite una instancia por carpeta de datos (`%LOCALAPPDATA%\Smooth`): cierra la instalada antes de probar otra.
- `--render` genera imágenes sin tocar la pantalla; la configuración de demostración está en `demo()` de `crates/shell/src/render.rs`. Si cambias el orden de islas para una prueba visual, **revierte ese cambio** (`git checkout crates/shell/src/render.rs`).

## Fusiones con upstream

- Normal: lo hace el workflow cada día. Si abre un issue "Merging upstream … failed", resuelve a mano en una rama:
  ```
  git fetch upstream --tags
  git checkout -b chore/merge-upstream-<tag> main
  git merge <tag>          # resolver conflictos; en Cargo.toml gana siempre la versión de upstream
  ```
  Después, comprobaciones, PR y fusión con *merge commit* (no squash, para conservar el historial de upstream). El siguiente run del workflow sigue solo.
- Para llevar una función al proyecto original (solo si el usuario lo pide): rama nueva desde `upstream/main` con solo esa función, sin nada específico del fork (`SMOOTH_REPO`, `SMOOTH_FORK_BUILD`, el workflow), y PR hacia `fursonek/smooth` siguiendo su `CONTRIBUTING.md`.

## Si algo sale mal

- **El CI de la PR falla en `fmt` o `clippy`:** `cargo fmt --all` y repetir clippy con `-Dwarnings`.
- **Falla `catalogs_are_whole`:** falta una traducción en algún `lang/*.txt`.
- **El workflow `fork-release` falla en la fusión:** issue automático, ver arriba.
- **El push a `main` desde el workflow se rechaza:** `main` avanzó mientras se compilaba; el siguiente run lo reintenta. No fuerces nada.
- **`gh` no se encuentra:** abre una terminal nueva o reconstruye el PATH como en el paso 3.
