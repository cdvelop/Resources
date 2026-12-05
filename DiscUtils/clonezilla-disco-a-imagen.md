# Clonezilla sin ISO — Disco USB → imagen

Caso real resuelto: disco WD 500 GB (NTFS, Windows, MBR) conectado por USB,
imagen guardada en otro disco USB exFAT. 24 GB de datos → imagen de 14 GB, verificada con `ocs-chkimg` (las 3 particiones «restorable").

Instalación previa: [clonezilla-instalar.md](clonezilla-instalar.md).

> Clonezilla guarda una **carpeta** de imagen, no un solo `.img`.
> Para un solo archivo, ver «Alternativa con dd».

---

## 0. Antes de empezar

- El disco **origen** no debe estar montado. La imagen no puede ir en el origen
  ni en un disco sin espacio.
- Ejecuta `lsblk` antes de cada paso destructivo: las letras (`sda`, `sdb`) cambian.

## 1. Identificar discos y espacio

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
```

`TRAN=usb` marca los discos externos. Mide lo que **ocupa** cada partición
(montándola solo lectura) y el espacio libre del destino:

```bash
sudo mkdir -p /mnt/origen
sudo mount -o ro /dev/sda2 /mnt/origen && df -h /mnt/origen; sudo umount /mnt/origen
df -h /media/usuario/destino
```

`Used` del origen debe ser menor que `Avail` del destino (la imagen pesa menos que `Used`).

## 2. Comprobar la tabla de particiones

```bash
sudo fdisk -l /dev/sda
```

Si Clonezilla dice `This disk contains mismatched GPT and MBR partition`, ver
«Problema A». Si no, sigue.

## 3. Preparar el destino

```bash
sudo mkdir -p /home/partimag /var/log/clonezilla
mkdir -p /media/usuario/destino/imagenes
sudo mount --bind /media/usuario/destino/imagenes /home/partimag
```

`/home/partimag` pasa a apuntar a esa carpeta. El `bind` dura hasta reiniciar.
(exFAT aparece como «FAT» en el log y fija trozos de 4096 MB: es normal.)

## 4. Crear la imagen

Modo directo:

```bash
sudo umount /dev/sda?* 2>/dev/null
sudo ocs-sr -q2 -c -j2 -z1p -i 4096 -sfsck -scs -senc -batch \
  savedisk 2026-11-26-wd500 sda
```

| Opción | Significado |
|---|---|
| `-q2` | usar `partclone` (solo bloques usados) |
| `-z1p` | compresión gzip paralela (`pigz`) |
| `-i 4096` | trocear en archivos de 4096 MB |
| `-sfsck` | no revisar el sistema de archivos antes |
| `-scs` | no verificar al crear (se verifica en el paso 5) |
| `-senc` | no cifrar |
| `-batch` | no pedir confirmación (`-p true` **no** evita la pregunta `Are you sure? (y/n)`) |
| `savedisk` | disco completo: MBR, datos tras la MBR y todas las particiones |

Una sola partición: `saveparts NOMBRE sda2`. Modo menú: `sudo clonezilla`.

Éxito = `This image was saved successfully: NOMBRE`. Si dice `NOT saved correctly`,
revisa «Problemas».

## 5. Verificar y soltar

```bash
sudo ocs-chkimg -b 2026-11-26-wd500
ls -lh /home/partimag/2026-11-26-wd500
sudo umount /home/partimag
```

---

## Problemas

### A. `mismatched GPT and MBR partition`

El disco tiene MBR válida y una GPT residual. **No ejecutes** los `sgdisk -z` /
`dd if=/dev/zero` que sugiere el mensaje sin mirar: modifican el disco origen.

```bash
sudo fdisk -l /dev/sda      # tabla MBR real (dos)
sudo sgdisk -p /dev/sda     # si dice "Invalid partition data!", la GPT es basura
```

(`gdisk -l` es interactivo: sal con `Ctrl+C`, no respondas.) Si la GPT es basura,
respalda y bórrala **solo la GPT** (`-z` minúscula; `-Z` borraría también la MBR):

```bash
D=/media/usuario/destino/imagenes
sudo dd if=/dev/sda of=$D/sda-inicio-1MiB.bin bs=512 count=2048
sudo dd if=/dev/sda of=$D/sda-final-1MiB.bin bs=512 skip=$(( $(sudo blockdev --getsz /dev/sda) - 2048 )) count=2048
sudo sgdisk -z /dev/sda
sudo fdisk -l /dev/sda      # las particiones deben seguir igual
sudo dd if=/dev/sda bs=512 count=1 2>/dev/null | cmp - <(head -c 512 $D/sda-inicio-1MiB.bin) && echo "MBR igual"
```

Revertir: `sudo dd if=$D/sda-inicio-1MiB.bin of=/dev/sda` (y el final con `seek=`).
Alternativa sin tocar el disco: copia exacta con `dd` (abajo).

### B. NTFS «scheduled for a check or it was shutdown uncleanly»

Windows dejó la partición marcada como sucia (Inicio rápido, hibernación o apagado
incorrecto). `partclone` no copia así; `-ntfs-ok` solo vale para `ntfsclone`.

- Limpia: arranca ese disco en Windows y apágalo completo (Shift + Apagar, o
  `shutdown /s /f /t 0`).
- Desde Debian (solo quita la marca, no repara): `sudo ntfsfix -d /dev/sda2`.
  Si estaba hibernado, Windows descartará el estado guardado (no los archivos).

Después borra la imagen incompleta y repite:

```bash
sudo rm -rf /home/partimag/2026-11-26-wd500
```

### C. Otros

- **`ocs-sr: command not found`**: usa `sudo` (está en `/usr/sbin`).
- **`/home/partimag is not a directory`** / **error de `tee`**: faltan las carpetas
  del [documento de instalación](clonezilla-instalar.md).
- **`Device is mounted`**: falta `sudo umount /dev/sda?*`.
- **Sectores dañados**: añade `-rescue` antes de `savedisk`.
- **GNOME Disks «No space left on device»**: crea imagen del disco **completo**
  (500 GB) reservando todo el tamaño de antemano, sin compresión. Úsalo solo con
  destino ≥ al disco.

---

## Restaurar la imagen a un disco

⚠️ Borra por completo el disco destino. Debe ser **igual o mayor** que el original.
(Este paso no se probó en este caso.)

```bash
lsblk -o NAME,SIZE,MODEL,TRAN               # identifica el disco destino
sudo mount --bind /media/usuario/destino/imagenes /home/partimag
sudo umount /dev/sdd?* 2>/dev/null
sudo ocs-sr -g auto -e1 auto -e2 -r -j2 -c -batch \
  restoredisk 2026-11-26-wd500 sdd
```

Disco **MBR** (como este): arranca en BIOS/CSM o Legacy. Disco GPT/UEFI: CSM desactivado
y comprobar que existe la partición EFI (`lsblk -f`).

---

## Alternativa con dd (un solo archivo `.img.gz`)

Funciona aunque el NTFS esté sucio o las tablas no coincidan, y no modifica el origen.
Lee el disco **completo**; el espacio vacío comprime poco si no es ceros.

```bash
sudo dd if=/dev/sda bs=4M status=progress | gzip > /ruta/disco.img.gz
gunzip -c /ruta/disco.img.gz | sudo dd of=/dev/sdd bs=4M status=progress   # restaurar
```

| | Clonezilla (`ocs-sr`) | `dd` |
|---|---|---|
| Copia solo datos usados | Sí | No |
| Tamaño de imagen | Pequeño | Impredecible |
| Un solo archivo | No (carpeta) | Sí |
| Exige NTFS limpio y tabla coherente | Sí | No |
