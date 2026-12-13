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

## LibreELEC-instellingen in het aan/uit-menu

Toegevoegd op 2026-12-13. In de aangepaste bovenbalk van de skin (Arctic Fuse 3) staat geen tandwiel meer. De LibreELEC-instellingen zitten daarom in het menu achter de aan/uit-knop linksboven, als **LibreELEC-instellingen**. De gewone Kodi-instellingen zitten daar onder **Instellingen en meer**.

Het menu is een eigen add-on, `script.uitmenu`. De regel staat in de lijst `KEUZES` in `/storage/.kodi/addons/script.uitmenu/default.py`:

```python
("LibreELEC-instellingen", "RunAddon(service.libreelec.settings)"),
```

**Terugdraaien:** die regel verwijderen. Herstarten is niet nodig.
