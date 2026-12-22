# Tailscale en Debian 13 (servicio y comandos básicos)

En Linux, Tailscale no incluye una aplicación gráfica de escritorio por defecto como en Android o Windows. Funciona como un servicio en segundo plano llamado **`tailscaled`** y se gestiona desde la terminal (o desde el panel web para administración).

---

## 1. Verificar que se inicia automáticamente

```bash
systemctl is-enabled tailscaled   # Debe devolver: enabled
systemctl is-active tailscaled    # Debe devolver: active
systemctl status tailscaled       # Estado detallado y logs recientes
```

Si alguna vez no estuviera habilitado al arranque:
```bash
sudo systemctl enable --now tailscaled
```

---

## 2. Comandos más útiles

| Comando | Qué hace |
|---------|----------|
| `tailscale status` | Muestra los dispositivos de tu red (tailnet), sus IPs y estado. |
| `tailscale ip -4` | Muestra tu IP IPv4 de Tailscale (formato `100.x.y.z`). |
| `sudo tailscale up` | Conecta el equipo a tu red Tailscale. |
| `sudo tailscale down` | Desconecta temporalmente el equipo sin desinstalar nada. |
| `tailscale ping <ip-o-nombre>` | Verifica conectividad y si la conexión es directa o por relay DERP. |

---

## 3. Administración desde la web

Para gestionar dispositivos, permisos (ACLs), llaves de acceso o desautorizar equipos:

- Panel de administración: **https://login.tailscale.com/admin**

> **Recomendación de seguridad:** Mantén activo el **2FA / MFA** en la cuenta con la que inicias sesión en Tailscale, ya que controla el acceso a toda tu red privada.
