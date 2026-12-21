# Remex Backup v1.1 (Windows & Mac — Segundo Plano Silencioso)

Aplicación liviana con logo oficial de **Remex** para respaldar automáticamente cualquier carpeta (ej. `C:\mayor` en Windows o carpetas locales en Mac) hacia un **link de carpeta de Google Drive**, sin bloquear archivos ni frenar la computadora.

## Paquetes listos en `~/Downloads/Remex-Backup`
- **Mac (Apple Silicon / macOS):** `Remex Backup.app` (lista para abrir) y instalador/paquete comprimido.
- **Windows (64-bit):**
  - `Remex-Backup-Windows-Instalador-1.1.0.exe` (crea acceso directo e inicio oculto automático con Windows).
  - `Remex-Backup-Windows-Portable-1.1.0.exe` (ejecutable directo sin instalar).

## Características de Segundo Plano Silencioso (`v1.1`)
- **Cada 1 hora por defecto** (también admite *Cada 15/30 min*, *Tiempo Real* al detectar cambios, o *Horarios Fijos*).
- **Prioridad baja de CPU y disco (`PRIORITY_BELOW_NORMAL`):** primero verifica fecha y tamaño en milisegundos; si nada cambió, no lee ni copia nada del disco.
- **Copia Sombra Zero-Lock:** jamás bloquea tablas `.DBF` / `.FPT` abiertas en facturadores.
- **Espera silenciosa sin carteles molestos:** si algún archivo puntual está ocupado o se corta Internet, sube todo lo demás y deja ese pendiente esperando en silencio en segundo plano hasta poder subirlo solo.
