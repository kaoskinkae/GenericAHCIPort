# GenericAHCIPort - Gigabyte Z77X-D3H (Marvell 88SE9172)

Kext personalizado/parcheado para habilitar el soporte completo de los puertos SATA 3 (6 Gb/s) gestionados por la controladora **Marvell 88SE9172** en placas base **Gigabyte GA-Z77X-D3H** bajo macOS (Hackintosh).

## 📋 Descripción del problema
En versiones recientes de macOS, Apple eliminó el soporte nativo para ciertas controladoras SATA de terceros, provocando que los discos conectados a los puertos SATA grises (Marvell) de la placa Gigabyte Z77X-D3H no sean detectados o aparezcan como unidades externas (iconos naranjas).

Este repositorio proporciona el archivo `GenericAHCIPort.kext` configurado para restaurar el reconocimiento nativo e interno de estos puertos.

## 🖥️ Hardware compatible
* **Placa base:** Gigabyte GA-Z77X-D3H (rev. 1.0 / 1.1)
* **Controladora SATA:** Marvell 88SE9172 (Puertos GSATA3 6 y 7)
* **Bootloader:** OpenCore (recomendado) / Clover

## 📸 Captura de pantalla

![Captura de pantalla 2025-04-19 a las 22 13 17](https://github.com/user-attachments/assets/8e01b08f-21b4-4f70-bf27-e94988714255)

![Información del sistema - Marvell 88SE9172](https://githubusercontent.com)
*(Nota: Se recomienda subir la imagen directamente a una carpeta `/images` del repo para evitar enlaces caducados).*

## 🚀 Instalación (OpenCore)

1. Descarga el archivo `GenericAHCIPort.kext` desde la sección de [Releases](../../releases) (o clona este repositorio).
2. Copia `GenericAHCIPort.kext` en la carpeta `EFI/OC/Kexts/` de tu partición EFI.
3. Abre tu archivo `config.plist` usando **ProperTree** o **OpenCore Configurator**.
4. Haz un *OC Snapshot* (en ProperTree: `Cmd/Ctrl + R`) para añadir el kext en la sección `Kernel -> Add`.
5. Asegúrate de que el kext esté marcado como **Enabled (`True`)**.
6. Guarda los cambios y reinicia el equipo.

## ⚠️ Notas y Créditos
* **Importante:** Haz siempre una copia de seguridad de tu carpeta `EFI` en un USB externo antes de realizar cambios.
* Basado en el trabajo de la comunidad Hackintosh para controladoras AHCI genéricas.

*Marvell 88S39172*
