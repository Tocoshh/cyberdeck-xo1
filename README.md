# OLPC XO-1 -> Cyberdeck Project

Retro-modding an OLPC XO-1 laptop (2007) into a portable Linux terminal powered by a Radxa Zero 3W SBC. The original hardware was locked by a firmware security system - instead of fixing it, I'm gutting it.

## 🛠️ Fase de Diagnóstico

**Se intentó el desbloqueo masivo mediante el firmware oficial (bootfw.zip) vía USB (FAT32/MBR).** 

*Resultado:* **Fallido.** El sistema sufre de un corto en la membrana del teclado y pérdida de RTC (Invalid System Date - Año 2000). El OpenFirmware rechaza la lectura del USB por protocolos de seguridad.

*Decisión:* Descarte de la placa base Geode LX original y transición total a chasis vacío para hardware ARM.
