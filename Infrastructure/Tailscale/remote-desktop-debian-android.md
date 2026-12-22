# Acceso por Escritorio Remoto a Debian 13 desde Android usando Tailscale

Guía paso a paso para conectarte de forma segura a tu laptop con **Debian 13** desde una tableta **Android** usando **Tailscale** y **Remote Desktop (RDP)**.

---

## 1. Requisitos previos

- **Tailscale** instalado y con sesión iniciada tanto en Debian 13 como en la tableta Android (misma cuenta/tailnet).
- Verificar que ambos dispositivos se ven en la red Tailscale:
  ```bash
  tailscale status
  ```
  Anotar la **IP de Tailscale** de tu laptop (formato `100.x.y.z`).
- Un servidor de escritorio remoto activo en Debian 13 (puerto `3389`):
  - **GNOME** (Wayland/X11): *Configuración → Sistema → Escritorio remoto* (activar *Escritorio remoto* y definir usuario/contraseña).
    - **Importante:** En GNOME debes elegir entre *Desktop Sharing* y *Remote Login* (ver sección 1.1).
  - **Alternativa (xrdp)**:
    ```bash
    sudo apt install xrdp
    sudo systemctl enable --now xrdp
    ```
  - Verificar que el puerto `3389` está escuchando:
    ```bash
    sudo ss -tulpn | grep 3389
    ```

### 1.1. GNOME: *Desktop Sharing* vs *Remote Login*

| Característica | *Desktop Sharing* (Compartir escritorio) | *Remote Login* (Inicio de sesión remoto) |
|----------------|------------------------------------------|------------------------------------------|
| **Qué muestra** | Tu sesión actual abierta (lo mismo que ves en la pantalla de la laptop). | Una sesión gráfica nueva e independiente (pantalla de login). |
| **¿Funciona con la pantalla bloqueada o sesión cerrada?** | **No.** Necesita que tu sesión esté iniciada y desbloqueada. | **Sí.** Funciona incluso recién encendido el equipo o con la pantalla bloqueada. |
| **Resolución de pantalla** | Usa la resolución física de tu laptop. | Se adapta a la resolución de tu tableta Android. |
| **Control simultáneo** | Si activas *Remote Control*, ves y controlas la misma sesión que en la laptop. | Sesión separada; no interfiere con la pantalla física. |
| **Puerto por defecto** | `3389` | `3389` (si ambos están activos, *Desktop Sharing* usa otro puerto como `3390`). |

**¿Cuál deberías usar?**
- Usa ***Desktop Sharing*** (activando también ***Remote Control***) si quieres **continuar viendo y usando las mismas ventanas que ya tienes abiertas en tu laptop** desde la tableta.
- Usa ***Remote Login*** si quieres conectarte cuando la laptop está **bloqueada o sin sesión iniciada**, o si prefieres que la pantalla se **adapte a la resolución de tu tableta** (mucho más cómodo en pantallas distintas).

---

## 2. Configurar firewall (`nftables`)

Si tienes una política `policy drop` en `/etc/nftables.conf` (como en `Linux/nftables/nftables.conf`), **el tráfico de Tailscale y el puerto RDP `3389` estarán bloqueados por defecto**.

### Opción recomendada: permitir la interfaz `tailscale0`

Permite acceder a RDP (y otros servicios) **únicamente desde tu red privada de Tailscale**, sin exponer el puerto `3389` a la red local ni a internet.

En `/etc/nftables.conf`, dentro de `table inet filter` → `chain input`:

```nft
# --- REGLAS PARA TAILSCALE ---
iifname "tailscale0" accept   # Tráfico entrante desde la VPN Tailscale (RDP, SSH, etc.)
udp dport 41641 accept        # (Opcional) Conexiones directas WireGuard sin pasar por relay DERP
# -----------------------------
```

> **¿Por qué `iifname` y no `iif`?**
> `iifname` hace match por nombre en tiempo de ejecución. Si `tailscale0` aún no existe al arrancar, `nftables` no fallará con `exit 1`.

### Opción más restrictiva: solo RDP por Tailscale

Si prefieres permitir únicamente el puerto de escritorio remoto dentro de Tailscale:

```nft
iifname "tailscale0" tcp dport 3389 accept
iifname "tailscale0" udp dport 3389 accept
```

### Aplicar los cambios

```bash
sudo nft -f /etc/nftables.conf
# Verificar que la regla esté activa:
sudo nft list table inet filter | grep tailscale
```

---

## 3. Conectar desde la tableta Android

1. Abre la app de **Tailscale** en la tableta y verifica que esté **Conectada**.
2. Abre la app de **Windows App** (antes *Microsoft Remote Desktop*) o cualquier cliente RDP compatible.
3. Agrega un nuevo equipo/PC:
   - **Nombre de PC / Host:** la IP de Tailscale de tu laptop (`100.x.y.z`).
   - **Usuario / Contraseña:** las credenciales configuradas en *Escritorio remoto* de GNOME o tu usuario de Debian (si usas `xrdp`).
4. Conecta y acepta el certificado TLS la primera vez.

---

## 4. Solución de problemas

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| Error de conexión / timeout al conectar | `nftables` bloquea `tailscale0` o el puerto `3389` | Verificar con `sudo nft list table inet filter \| grep tailscale` y recargar `nftables.conf`. |
| Timeout incluso con firewall abierto | El servicio RDP no está escuchando | Revisar con `sudo ss -tulpn \| grep 3389`. |
| Funciona en LAN pero no por Tailscale | Tailscale desconectado o IP incorrecta | Ejecutar `tailscale status` en Debian y confirmar la IP `100.x.y.z`. |
| Conexión lenta | Tráfico pasando por relay DERP | Abrir `udp dport 41641 accept` en `nftables.conf` para facilitar conexión directa. |
| Error de autenticación en GNOME | Credenciales distintas al login del sistema | Revisar el usuario y contraseña definidos en *Configuración → Sistema → Escritorio remoto*. |
