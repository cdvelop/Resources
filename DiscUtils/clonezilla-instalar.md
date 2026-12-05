# Clonezilla — Instalar sin ISO (Debian/Ubuntu)

Clonezilla no necesita la ISO: la ISO es solo un Linux mínimo con Clonezilla
ya instalado. En un Linux normal se instala como paquete y se usa con el comando
`ocs-sr` (el motor) o `clonezilla` (menú interactivo).

Uso paso a paso: [clonezilla-disco-a-imagen.md](clonezilla-disco-a-imagen.md).

---

## 1. Instalar

```bash
sudo apt update
sudo apt install clonezilla partclone pigz pv gdisk ntfs-3g
```

- `partclone`: copia solo los bloques usados del sistema de archivos.
- `pigz`: compresión en paralelo. `pv`: barra de progreso.
- `gdisk` (`sgdisk`): inspeccionar/arreglar tablas de particiones.
- `ntfs-3g` (`ntfsfix`): quitar la marca de «sucio» de un NTFS de Windows.

Otros sistemas de archivos, según el disco: `exfatprogs dosfstools btrfs-progs xfsprogs`.

## 2. Verificar

```bash
dpkg -l clonezilla partclone | tail -2
ls /usr/sbin/ocs-sr /usr/sbin/clonezilla
```

Si `dpkg` muestra `ii` y los dos archivos existen, está instalado.

Los comandos viven en `/usr/sbin`, que **no está en el PATH de un usuario normal**
en Debian: `which ocs-sr` no devuelve nada y `ocs-sr: command not found` sin `sudo`.
Con `sudo` funciona. `ocs-sr` no tiene `--help`.

## 3. Crear las carpetas que Clonezilla espera (una sola vez)

La ISO las trae; en Debian hay que crearlas:

```bash
sudo mkdir -p /home/partimag /var/log/clonezilla
```

- `/home/partimag`: aquí se guardan y leen las imágenes (se monta el destino encima).
  Sin ella: `Please make sure your /home/partimag is a directory!!!`.
- `/var/log/clonezilla`: log de cada ejecución. Sin ella:
  `tee: /var/log/clonezilla//clonezilla.log: No such file or directory`.

## 4. Requisitos

- Ejecutar siempre con `sudo`.
- El modo interactivo usa `dialog` (`sudo apt install dialog` si falta).
- Los discos de origen **no deben estar montados** mientras se copian.

## 5. Limitaciones frente a la ISO

- No puedes clonar el disco del sistema que estás usando (está montado).
  Para eso hay que arrancar desde la ISO/Ventoy.
- Un disco **externo por USB** sí se puede clonar sin problema.
- La numeración del paquete de Debian (5.9.x) no coincide con la de la ISO (3.3.x):
  no se pueden comparar.
- Para un clon simple, ver las alternativas (`dd`, GNOME Disks) en
  [clonezilla-disco-a-imagen.md](clonezilla-disco-a-imagen.md).

## 6. Desinstalar

```bash
sudo apt remove clonezilla partclone
```
