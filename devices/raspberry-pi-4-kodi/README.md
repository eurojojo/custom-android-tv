# Raspberry Pi 4B met Kodi (LibreELEC)

Notities bij de Kodi-speler. Dit staat los van het Android TV-startscherm in de rest van deze repo.

## Geluid niet synchroon, of geen geluid bij DTS: zet doorvoer uit

Opgelost op 2026-12-11 (LibreELEC 13 bèta, Kodi 22 RC2, geluid via HDMI). Hetzelfde probleem speelde een paar jaar eerder ook al.

**Klachten met doorvoer (passthrough) aan**
- Bij video's met AAC-geluid (HE-AAC 5.1) liep het geluid niet gelijk met het beeld. Dvd's (AC3) en tv-opnames liepen wel gelijk.
- Een film met DTS-geluid gaf helemaal geen geluid.

**Oplossing**

Zet in Kodi bij Instellingen, Systeem, Audio de optie **Doorvoer toestaan** uit (`audiooutput.passthrough = false`). Kodi decodeert het geluid dan zelf, ook DTS. Daarna liep het geluid weer gelijk.

**Terugdraaien:** dezelfde optie weer aanzetten.

Bij een nieuw geluidsprobleem op dit apparaat: controleer eerst of doorvoer nog uit staat.
