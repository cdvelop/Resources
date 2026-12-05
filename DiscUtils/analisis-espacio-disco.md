# Análisis de espacio en disco (Debian 13, SSD 512 GB)

Diagnóstico realizado el **2026-11-30**. Disco: `nvme0n1` (476,9 GiB reales), raíz `/` en `nvme0n1p2` ext4.

## Estado al momento del análisis

| Montaje | Tamaño | Usado | Libre | Uso |
|---|---|---|---|---|
| `/` (nvme0n1p2) | 467G | 407G | 37G | **92 %** |
| `/home/partimag` (USB exFAT, Clonezilla) | 699G | 620G | 79G | 89 % |

> Un SSD de "512 GB" son 476,9 GiB reales; ext4 además reserva ~5 % para root. Por eso nunca verás 512 libres.

## Qué ocupa el espacio (de mayor a menor)

| Ruta | Tamaño | Qué es | ¿Se puede liberar? |
|---|---|---|---|
| `~/Dev/Docker/Models/comfyui_models` | **91G** | Modelos de ComfyUI (unet 37G, checkpoints 31G, diffusion 18G, text_encoders 5G) | Sí: borrar los modelos que no uses o moverlos al disco USB |
| `~/Dev/VM/QEMU/images` | **89G** | VMs Windows (ver detalle abajo) | Sí, mucho |
| `~/Dev/LMmodels` | 25G | Modelos LLM locales (Mapika, Qwen, unsloth...) | Borrar los que no uses |
| `~/go/pkg/mod` | 16G | Caché de módulos Go | `go clean -modcache` (se re-descarga al compilar) |
| `/var/cache/apt` | **16G** | 438 paquetes `.deb` descargados y ya instalados | **Sí, 100 %** con `sudo apt clean` |
| `~/.cache/goimports` | **15G** | 1083 índices viejos de gopls/goimports que nunca se borran | **Sí, 100 %** (se regenera) |
| `~/Videos` | 17G | Recording 6G, YouTube 5G, DLNA 5G | Decisión personal |
| `/var/lib/docker` | ~12G | Imágenes Docker (9,4G no usadas), volumes 0,9G, build cache 1,4G | `docker system prune` |
| `~/.android/avd` | 8,6G | Emuladores Android | Borrar AVDs no usados desde Android Studio |
| `~/.config/Code` | 6,4G | Datos de VS Code (workspaceStorage, caché) | Parcial |
| `~/.cache` (resto) | ~16G | Navegadores, tinygo, webtyp, codex, playwright... | Sí, es caché |
| `/opt` | 7,6G | Android Studio, OnlyOffice, Zoom, LM Studio | Desinstalar lo que no uses |
| `~/.lmstudio` | 5,3G | Modelos de LM Studio | Borrar modelos no usados |
| `/var/lib/flatpak` | 3,3G | Runtimes flatpak | `flatpak uninstall --unused` |
| `/var/log/journal` | 3,0G | Logs del sistema | `sudo journalctl --vacuum-size=200M` |

### Detalle de las VMs QEMU (89G)

| Archivo | En disco | Nota |
|---|---|---|
| `win10.qcow2` | 52G | Disco virtual de 40G que pesa 52G por **snapshots internos** (reziseDisk40gb, drivers-ok, windows-activate, windows-update) |
| `win10.1775277046` | 14G | Overlay externo (snapshot) encima de `win10.1775274221` → `win10.qcow2` |
| `win10.1775274221` | 189M | Overlay intermedio |
| `win10-mem.ready-manual-test` | 2,1G | Memoria RAM guardada de un snapshot |
| `win10-mem.ssh-install` | 1,9G | Memoria RAM guardada de un snapshot |
| `win-srv-2012-r2.qcow2` | 19G | VM Windows Server 2012 R2 |
| `virtio-win-0.1.285.iso` | 754M | Drivers virtio (re-descargable) |

**Por qué `win10.qcow2` pesa 52G si el disco virtual es de 40G** (revisado con `qemu-img check`):

1. **Snapshots internos con RAM**: cada snapshot interno guarda la memoria de la VM dentro del qcow2 (reziseDisk40gb 1,9G, drivers-ok 1,9G, windows-activate 1,6G, windows-update 2,0G = ~7,4G).
2. **Bloques viejos retenidos**: cuando Windows modifica un bloque después de un snapshot, qcow2 escribe el bloque nuevo aparte y conserva el viejo para el snapshot. Con 6 snapshots internos (incluyendo edgeConfig, keyboardOK y reziseDisk), Windows Update y las instalaciones duplicaron mucho contenido.
3. **qcow2 nunca se achica solo**: lo que Windows borra no se devuelve al host (salvo que haya discard/TRIM configurado).
4. **Ya no es el disco activo**: los snapshots externos (`ssh-install`, `ready-manual-test`) lo convirtieron en base congelada. La VM escribe en `win10.1775277046` (14G), que depende de `win10.1775274221`, que a su vez depende de `win10.qcow2`.

Solo ~25G del disco son datos vivos (58,6 % de los clusters). El resto son snapshots y huecos.

**Solución**: consolidar toda la cadena en un único qcow2 nuevo, sin snapshots (con la VM apagada):

```bash
cd ~/Dev/VM/QEMU/images      # importante: correrlo desde la carpeta de las imágenes
qemu-img convert -p -O qcow2 win10.1775277046 win10-limpio.qcow2
```

Esto genera un archivo de ~25-30G con el estado actual. Después hay que apuntar la VM al archivo nuevo, borrar la metadata de los snapshots (`virsh snapshot-delete win10 <nombre> --metadata`) y eliminar los 5 archivos viejos (~70G). Se pierden los puntos de restauración.

`virsh snapshot-list win10` muestra **9 snapshots**. Cada snapshot conserva bloques viejos, así el qcow2 crece por encima de su tamaño virtual.

## Plan de limpieza (de más seguro a menos)

### 1. Sin riesgo — ~33G

```bash
sudo apt clean                          # 16G: .deb ya instalados
rm -rf ~/.cache/goimports               # 15G: índices de gopls, se regeneran
sudo journalctl --vacuum-size=200M      # ~2,8G
sudo rm -rf /var/tmp/.guestfs-0         # 745M: caché de libguestfs
flatpak uninstall --unused
```

### 2. Docker — hasta ~11G

```bash
docker image prune -a      # imágenes no usadas por contenedores (9,4G)
docker volume prune        # volúmenes huérfanos (0,9G) — revisa que no tengan datos
docker builder prune       # build cache
```

### 3. VMs — hasta ~40G

Antes de borrar, decide qué snapshots necesitas de verdad:

```bash
virsh snapshot-list win10
virsh snapshot-delete win10 <nombre>    # borra uno; repetir por cada uno sobrante
```

Para que el qcow2 quede compacto (con la VM apagada):

```bash
cd ~/Dev/VM/QEMU/images
qemu-img convert -O qcow2 -c win10.qcow2 win10-compacto.qcow2   # copia limpia sin snapshots
# verificar que arranca y luego reemplazar el original
```

Si no usas la VM Windows Server 2012, borrarla libera 19G:

```bash
virsh undefine win-srv-2012-r2 --remove-all-storage
```

### 4. Caches de desarrollo (se regeneran) — ~20G

```bash
go clean -modcache                 # 16G
rm -rf ~/.cache/tinygo ~/.cache/goesm ~/.cache/ms-playwright
npm cache clean --force            # ~1,4G
```

### 5. Modelos de IA — decisión personal (hasta ~120G)

Lo más pesado del disco son modelos: ComfyUI 91G, LLMs 25G, LM Studio 5G. Si no los usas a diario, muévelos al disco USB (`/home/partimag` tiene 79G libres) o a otro disco externo.

```bash
du -sh ~/Dev/Docker/Models/comfyui_models/*/* | sort -rh | head -20   # los modelos más grandes
```

## Registro de limpieza

| Fecha | Acción | Libre después |
|---|---|---|
| 2026-11-30 | Antes de limpiar | 37G (92 %) |
| 2026-11-30 | Paso 1: `apt clean`, `~/.cache/goimports`, journal, guestfs, `flatpak uninstall --unused` | 70G (85 %) |
| 2026-11-30 | ComfyUI eliminado por completo: `~/Dev/Docker/Models/comfyui_models` (91G), `~/Dev/Docker/Volumes/comfyui_volumes` (nodos personalizados, 36M), volúmenes Docker `comfyui_models_vol` y `comfyui_volume_vol`. La imagen Docker de ComfyUI ya no existía | **191G (57 %)** |

| 2026-11-30 | VM win10 consolidada en `win10-limpio.qcow2` (20G, sin snapshots). Se borraron los 9 snapshots y los archivos viejos (`win10.qcow2`, 2 overlays, 2 `win10-mem.*`, 2 overlays de virtio-win). El CD de drivers apunta a `virtio-win-0.1.285.iso`. Respaldo de la config anterior: `~/Dev/VM/QEMU/win10-config-antes-de-consolidar.xml` | **252G (44 %)** |

Docker quedó solo con `jdownloader2` y `pg14-dev` (640M). 2026-11-30: Penpot eliminado (nunca se usó): volúmenes `penpot_penpot_assets` y `penpot_penpot_postgres_v15`, y la carpeta `~/Dev/Docker/App/Penpot` (docker-compose). No tenía contenedores ni imágenes.

## Por qué "no deja instalar" el analizador

Con 92 % de uso y sólo 37G libres, `apt` todavía debería funcionar. Si falla, es probable que `/var/cache/apt` (16G) o otra descarga llene lo que queda. Después de `sudo apt clean` se puede instalar:

```bash
sudo apt install ncdu          # analizador en terminal
# o gráfico:
sudo apt install baobab        # "Analizador de uso de disco" de GNOME
```

## Comandos para repetir este diagnóstico sin instalar nada

```bash
df -hT -x tmpfs -x devtmpfs                                  # uso por partición
sudo du -xh --max-depth=1 / 2>/dev/null | sort -rh | head    # carpetas grandes en la raíz
du -xh --max-depth=2 ~ 2>/dev/null | sort -rh | head -30     # carpetas grandes en home
docker system df                                             # espacio de Docker
journalctl --disk-usage                                      # logs
du -sh /var/cache/apt                                        # paquetes descargados
qemu-img info <imagen>.qcow2                                 # tamaño virtual vs real de una VM
```

> `du` sin `sudo` no puede leer `/var/lib/docker` ni `/opt/containerd`; por eso la suma de `du` (395G) es menor que `df` (407G).

## Causas a vigilar para que no vuelva a pasar

- **goimports/gopls** acumula un índice nuevo de ~15 MB cada vez que cambia el módulo caché y nunca borra los viejos. Revisar `~/.cache/goimports` cada mes.
- **apt** guarda todos los `.deb` descargados. Activar limpieza automática:
  ```bash
  echo 'APT::Keep-Downloaded-Packages "false";' | sudo tee /etc/apt/apt.conf.d/01-no-keep
  ```
- **Snapshots de VM**: cada snapshot hace crecer el qcow2. Borrar los que ya no sirven.
- **Modelos de IA**: cada modelo pesa entre 2 y 20 GB.
