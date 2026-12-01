# ssoo-cpp-exam-desktop

Genera el paquete para preparar los puestos del examen de C++ de *Sistemas Operativos*
(Universidad de La Laguna) en máquinas Ubuntu **sin conexión a internet**.

Cada cuenta preparada tiene en el escritorio una carpeta `examen/` con:

- el PDF de la práctica (unidades 1-3);
- **cppreference** offline;
- el **manual del sistema** en HTML con las páginas que enlaza la práctica: en español
  cuando hay traducción y siempre con la versión en inglés actualizada;
- VS Code configurado: extensión C/C++, `g++-15` y C++23 en IntelliSense, IA desactivada.

## Descargar el paquete

Lo más fácil es bajar `examen-cpp.tar.gz` ya hecho de [Releases](../../releases). La
máquina necesita red al prepararla, porque la extensión C/C++ se descarga entonces del
Marketplace; después el examen funciona sin conexión.

Las instrucciones para preparar las cuentas están en el `LEEME.md` de dentro del paquete.
En resumen:

```bash
tar -xzf examen-cpp.tar.gz && cd examen-cpp
sudo ./preparar.sh alumno1 alumno2 ...
```

### Alternativa: `prueba-cpp.tar.gz`, con espacio de trabajo y script `code`

Para quien prepara los puestos con sus propias herramientas, la release trae también
`prueba-cpp.tar.gz`: la misma documentación y configuración, pero sin tocar los ajustes del
usuario y con otro nombre de carpeta («prueba») para distinguirlo. Se descomprime en el
home de la cuenta:

```bash
tar -xzf prueba-cpp.tar.gz -C ~
```

y deja:

| Ruta | Qué es |
|---|---|
| `~/prueba/` | el PDF, `cppreference/`, `man/` y `LEEME.html` |
| `~/prueba/prueba.code-workspace` | espacio de trabajo con toda la configuración: IA desactivada, compilador, estándar, autoguardado, exclusiones de la documentación |
| `~/.local/bin/code` | script que abre VS Code en ese espacio de trabajo |

El `.profile` de Ubuntu pone `~/.local/bin` en el `PATH` por delante de `/usr/bin` si la
carpeta existe al iniciar sesión, así que tras volver a entrar `code` y `code main.cpp`
abren siempre la prueba. El script añade `--disable-workspace-trust`,
`--disable-telemetry`, `--disable-updates` y `--disable-experiments`, porque esos ajustes
no se pueden fijar en un espacio de trabajo. Las órdenes que empiezan por `-`
(`code --list-extensions`…) pasan tal cual al VS Code real. El lanzador de VS Code del
menú de aplicaciones no pasa por el script.

La extensión C/C++ (`ms-vscode.cpptools`) tiene que estar instalada aparte.

## Construirlo

Hace falta [uv](https://docs.astral.sh/uv/), `git`, `mandoc` y, solo si falla la descarga
principal de cppreference, `bsdtar`:

```bash
sudo apt install mandoc libarchive-tools
uv run construir                      # deja los paquetes en dist/
uv run construir --apuntes ../ssoo-practica-backup   # con una copia local de los apuntes
```

La primera vez descarga unos 250 MB (todo queda en `.cache/`); las siguientes tarda
segundos. `--refrescar` fuerza a descargarlo todo de nuevo.

Lo que hace, paso a paso:

1. **Apuntes:** clona el [repo de la práctica](https://github.com/ull-esit-sistemas-operativos/ssoo-practica-backup)
   y copia el PDF ya generado del perfil `basico`.
2. **Páginas del manual:** las descubre en los enlaces a manpages.debian.org de los
   `.qmd` de ese perfil, y añade las de `[manual] extra` de `config.toml`.
3. **Manual:** inglés de los paquetes `manpages` y `manpages-dev` de Debian; español de
   manpages.debian.org, las mismas páginas que enlaza el libro. Las convierte con `mandoc`.
4. **cppreference:** el html-book oficial, sin el script de Google Analytics.
5. **Empaquetado:** con `plantilla/` (incluye `preparar.sh`) en `dist/`. La extensión
   `ms-vscode.cpptools` no va en el paquete: `preparar.sh` la instala del Marketplace.
6. **Alternativa:** `prueba-cpp.tar.gz`, con la documentación y, desde
   `plantilla-espacio/`, el espacio de trabajo y el script `code`.

## Configuración

Todo lo que cambia de un curso a otro está en [`config.toml`](config.toml): el repo y el
PDF de los apuntes, páginas extra del manual, la versión de cppreference, el compilador,
y el estándar.

## GitHub Actions

El workflow [`construir.yml`](.github/workflows/construir.yml) construye el paquete en
cada push a `main` y lo publica como release al lanzarlo a mano (*Actions → Construir
paquete del examen → Run workflow*) o al subir una etiqueta `v*`.

Como el repo de los apuntes es privado, necesita el secreto **`APUNTES_TOKEN`**: un
*fine-grained token* con permiso de solo lectura (*Contents: Read*) sobre
`ssoo-practica-backup`. Se añade en *Settings → Secrets and variables → Actions*.
