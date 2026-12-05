# Solucionar error de validación de Sysprep en Windows

Al intentar generalizar una instalación de Windows (o Windows Server) para crear una plantilla de máquina virtual, clonar un equipo o preparar una imagen de despliegue, Sysprep puede detenerse con el siguiente error:

> *"Sysprep was not able to validate your Windows installation. Review the log file at `%WINDIR%\System32\Sysprep\Panther\setupact.log` for details. After resolving the issue, use Sysprep to validate your installation again."*

## Causa más común

Una aplicación de Microsoft Store (paquete AppX) fue instalada o actualizada para un usuario específico, pero no está aprovisionada para todos los usuarios del sistema. Sysprep requiere que los paquetes sean consistentes antes de generalizar la imagen.

---

## Paso 1: Identificar el paquete que bloquea Sysprep

1. Abre **PowerShell como Administrador** (clic derecho en el menú Inicio → **Terminal (Administrador)** o **Windows PowerShell (Administrador)**).
2. Ejecuta el siguiente comando para leer las últimas líneas de error en el registro `setupact.log`:

   ```powershell
   Select-String -Path "$env:WINDIR\System32\Sysprep\Panther\setupact.log" -Pattern "was installed for a user|SYSPRP.*Error" | Select-Object -Last 10
   ```

   También puedes abrir el archivo manualmente presionando `Win + R` y ejecutando:

   ```cmd
   notepad %WINDIR%\System32\Sysprep\Panther\setupact.log
   ```

3. Busca al final del registro una línea similar a:

   ```text
   SYSPRP Package <NombreDelPaquete> was installed for a user, but not provisioned for all users.
   ```

4. Anota el nombre del paquete (por ejemplo, `Microsoft.OneDriveSync` o `Clipchamp.Clipchamp`).

---

## Paso 2: Eliminar el paquete conflictivo

En la misma ventana de **PowerShell como Administrador**, reemplaza `NombreDelPaquete` por el nombre encontrado en el paso anterior y ejecuta ambos comandos:

```powershell
# 1. Eliminar el paquete instalado para los usuarios
Get-AppxPackage -AllUsers "*NombreDelPaquete*" | Remove-AppxPackage -AllUsers

# 2. Eliminar el paquete aprovisionado de la imagen de Windows
Get-AppxProvisionedPackage -Online | Where-Object DisplayName -like "*NombreDelPaquete*" | Remove-AppxProvisionedPackage -Online
```

> **Advertencia:** No ejecutes estos comandos con comodines vacíos (`"**"` o `"*"`), ya que intentarían eliminar todas las aplicaciones del sistema. Especifica siempre el nombre del paquete detectado en el log.

*(Si en versiones antiguas de Windows el parámetro `-AllUsers` en `Remove-AppxPackage` devuelve error, ejecútalo sin ese parámetro: `Get-AppxPackage -AllUsers "*NombreDelPaquete*" | Remove-AppxPackage`.)*

---

## Paso 3: Volver a ejecutar Sysprep

1. Presiona `Win + R` y ejecuta:

   ```cmd
   %WINDIR%\System32\Sysprep\sysprep.exe
   ```

2. Configura las opciones:
   - **Acción de limpieza del sistema:** `Iniciar la Configuración rápida (OOBE)`
   - Marca la casilla **Generalizar**
   - **Opciones de apagado:** `Apagar` (recomendado antes de clonar o capturar la imagen)
3. Haz clic en **Aceptar**.

> **Nota:** Sysprep se detiene al encontrar el primer paquete con problemas. Si vuelve a fallar, repite desde el **Paso 1** hasta eliminar todos los paquetes que aparezcan en el registro.

---

## Consejos adicionales si el problema persiste

- **Desconecta la red temporalmente:** Mientras preparas la imagen, desconectar internet evita que Microsoft Store descargue o actualice aplicaciones en segundo plano y vuelva a romper Sysprep.
- **Desactiva BitLocker:** Si la unidad del sistema está cifrada, Sysprep fallará. Desactívalo desde CMD como Administrador con `manage-bde -off C:` y espera a que finalice el descifrado.
- **Reinicios pendientes:** Asegúrate de reiniciar el equipo si acabas de instalar actualizaciones de Windows antes de lanzar Sysprep.

---

**Fuente:** [Video de referencia en YouTube](https://www.youtube.com/watch?v=tKLypAmGrMs)
