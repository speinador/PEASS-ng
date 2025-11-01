# PEASS-ng

**PEASS-ng (Privilege Escalation Awesome Scripts Suite)**

PEASS-ng es una colección de scripts para **reconocimiento post-explotación** orientada a encontrar **vectores locales de escalado de privilegios** en sistemas Linux, Windows y macOS. Está pensada para pentesters, investigadores y estudiantes que quieran automatizar la búsqueda de configuraciones, archivos y servicios que puedan facilitar la obtención de privilegios elevados (root/Administrator).

---

## Contenido del repositorio

- `linPEAS/` – Script para sistemas **Linux** (linpeas.sh).
- `winPEAS/` – Binaries y scripts para **Windows** (winPEAS.exe, winPEAS.bat).
- `macPEAS/` – Script para **macOS** (macpeas.sh).
- `README.md` – (este archivo) descripción, instalación y uso.

---

## Qué hace PEASS

PEASS realiza un escaneo exhaustivo del sistema recopilando información que puede ser útil para escalar privilegios, por ejemplo:

- Configuraciones `sudo` y permisos incorrectos.
- Archivos y credenciales en texto plano.
- Binarios SUID/SGID o con capacidades inusuales.
- Servicios y tareas programadas (cron, tareas programadas de Windows).
- Paquetes/versión del kernel vulnerables.
- Variables de entorno y rutas inseguras.
- Posibles vectores de DLL hijacking, servicios con permisos débiles, y más.

El objetivo no es explotar automáticamente, sino **reunir pistas** y **priorizar** vectores de escalamiento para el análisis manual.

---

## Requisitos

- Acceso a la máquina objetivo (shell con permisos de usuario normal, acceso remoto, etc.).
- Dependencias básicas: `bash`, `awk`, `find`, `sudo` (según lo que se analice). En Windows se puede ejecutar en PowerShell o como binario.

---

## Instalación / Descarga

La forma más sencilla es clonar el repositorio oficial:

```bash
git clone https://github.com/carlospolop/PEASS-ng.git
cd PEASS-ng
```

Alternativamente podés descargar directamente los scripts desde las releases o usar `wget` / `curl` para obtener `linpeas.sh` o `winPEAS.exe`.

---

## Uso rápido (Linux)

1. Subí `linpeas.sh` a la máquina víctima (por ejemplo vía `scp`, `wget` o `curl`).

2. Dále permisos de ejecución y ejecútalo:

```bash
chmod +x linpeas.sh
./linpeas.sh | tee linpeas_result.txt
```

3. Revisa `linpeas_result.txt` con calma. LinPEAS resalta hallazgos importantes con colores y secciones organizadas.

### Si falta `wget` o `curl`:

```bash
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh -o linpeas.sh
```

---

## Uso rápido (Windows)

1. Transferí `winPEAS.exe` a la máquina Windows.
2. Ejecutalo desde PowerShell o CMD:

```powershell
.\winPEAS.exe > winpeas_report.txt
```

También hay una versión `.bat` (menos completa) si no podés ejecutar el binario.

---

## Opciones y modos

- **Modo rápido**: menos exhaustivo, útil en shells lentos.
- **Modo detallado**: revisa más cheques y tarda más tiempo.

Ejemplos (según la versión):

```bash
./linpeas.sh -q   # quick
./linpeas.sh -a   # all checks
./linpeas.sh -f   # fast mode (menos exhaustivo)
```

> Observación: las opciones pueden variar entre versiones; consultá la cabecera del script.

---

## Interpretación de resultados

- **Rojo / Alta prioridad**: hallazgos muy probables para escalada (e.g., binarios SUID explotables, credenciales en texto plano).
- **Naranja / Media**: cosas sospechosas que pueden llevar a una escalada con esfuerzo.
- **Verde / Info**: datos informativos (usuarios, grupos, versiones) que ayudan al análisis.

Siempre corroborá manualmente antes de ejecutar exploit code; PEASS *apunta* vectores, no los explota por sí mismo.

---

## Buenas prácticas

- Usar en entornos de laboratorio o sólo con autorización explícita.
- Redirigir la salida a un archivo para análisis y documentación.
- Combinar los hallazgos con búsquedas en bases de datos de CVE/Exploit-DB y con análisis manual.
- Mantener las herramientas actualizadas: cloná el repo o bajá la última release antes de cada prueba.

---

## Ejemplo de flujo en un laboratorio

1. Obtener acceso con `www-data` (por ejemplo via RCE/SSH).
2. Subir y ejecutar `linpeas.sh`.
3. Encontrar un binario SUID sospechoso o un `cron` como `root`.
4. Analizar la posibilidad de abuso (buscar PoC, revisar permisos, probar técnicas manuales).
5. Escalar privilegios si corresponde y documentar el proceso.

---

## Alternativas y herramientas complementarias

- `LinEnum`, `Linux Exploit Suggester` (LES) para sugerir exploits por kernel.
- `Seatbelt`, `PowerUp` para Windows en PowerShell.
- Herramientas de enumeración manual y búsqueda en Exploit-DB.

---

## Referencias

- Repositorio oficial: https://github.com/carlospolop/PEASS-ng

---

## Autor
Explicación elaborada por Sebastian Peinador para propósitos didácticos y de investigación en ciberseguridad ofensiva.

## Licencia
Este material se distribuye bajo la licencia MIT.