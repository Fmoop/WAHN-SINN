# WAHN&SINN — Installation

Version **1.0.1016 (B1016)** · FMooP Microverse – Synth

## English

### Requirements and download

- Akai Force (ARM32) or MPC One Gen 2 (ARM64), standalone.
- Target firmware: 3.11.0. Catalog minimum: MPC OS 3.10.1; External Plugin Support must be enabled.
- [Download the official SDK release](https://github.com/Fmoop/WAHN-SINN/releases/download/v1.0.1016/WAHN-SINN-1.0.1016-mpc-sdk.zip).
- The archive contains both ARM binaries, six standalone touch pages, Q-Link mappings and 32 factory presets. No Windows DLL or desktop skin is included.

### Install or update

**Open MPC Plugin Manager:** Once the catalog update is available, select WAHN&SINN and install or update to 1.0.1016. The manager uses the package for your device architecture.

**Manual installation:**

1. Save your projects and back up your existing WAHN&SINN folder and user presets. Close the plugin before replacing files.
2. Extract the SDK ZIP on your computer.
3. Move any existing WAHN&SINN installation out of the active `VST2 Plugins` directory to a backup location. Do not mix files from different builds.
4. Copy the complete, unchanged `FMooP - VST - WAHN&SINN` folder into the `VST2 Plugins` directory on your device's chosen storage medium.
5. Refresh the plugin list or restart the device. Open a new project, select WAHN&SINN as a plugin instrument and load a preset.
6. Verify all six pages (OSC, MOD, VCF, AMP, ARP, GLOBAL) and the contextual Q-Links. On Force use all eight Q-Links; on MPC One Gen 2 use the applicable Q-Link banks. Test OSC1 Wave and OSC2 Wave in both directions.

If the plugin fails to load, verify External Plugin Support and the folder structure. Restore your backed-up plugin folder and restart if necessary. Do not delete your projects or user presets.

### Validation

FMooP confirmed [B1016 hardware tests](tested.json) on Akai Force and MPC One Gen 2 running firmware 3.11.0 on 2 January 2027. Strict SDK validation passed with zero errors and warnings. Both local Open MPC conversions passed the catalog checks. Each waveform selection should move the orange mark to the next major tick. Encoder sensitivity is unchanged.

SHA-256 of the original release ZIP:

`e3316374086b0d953c47124f8d6ebc90f6b0e4d4f5b8e97b87b566247d9a3789`

## Deutsch

### Voraussetzungen und Download

- Akai Force (ARM32) oder MPC One Gen 2 (ARM64) im Standalone-Betrieb.
- Ziel-Firmware 3.11.0; Katalog-Mindestversion MPC OS 3.10.1. External Plugin Support muss aktiviert sein.
- [Offizielles SDK-Release herunterladen](https://github.com/Fmoop/WAHN-SINN/releases/download/v1.0.1016/WAHN-SINN-1.0.1016-mpc-sdk.zip).
- Enthalten sind beide ARM-Binärdateien, sechs Touchseiten, Q-Link-Zuordnungen und 32 Factory-Presets. Keine Windows-Version.

### Installation oder Update

**Open MPC Plugin Manager:** Sobald das Katalog-Update verfügbar ist, WAHN&SINN auswählen und Version 1.0.1016 installieren bzw. aktualisieren.

**Manuelle Installation:**

1. Projekte, eigene Presets und den vorhandenen Plugin-Ordner sichern. Plugin schließen.
2. SDK-ZIP am Computer entpacken.
3. Bei einem Update den alten WAHN&SINN-Ordner aus dem aktiven Verzeichnis `VST2 Plugins` in einen Sicherungsordner verschieben. Keine Dateien verschiedener Builds mischen.
4. Den vollständigen Ordner `FMooP - VST - WAHN&SINN` unverändert in `VST2 Plugins` auf dem verwendeten Speichermedium kopieren.
5. Plugin-Liste aktualisieren oder Gerät neu starten. In einem neuen Projekt WAHN&SINN als Plugin-Instrument öffnen und ein Preset laden.
6. Alle sechs Seiten (OSC, MOD, VCF, AMP, ARP, GLOBAL) sowie die Q-Links kontrollieren. Auf Force alle acht Q-Links, auf MPC One Gen 2 die entsprechenden Q-Link-Bänke nutzen. OSC1 Wave und OSC2 Wave in beide Richtungen prüfen.

Bei Problemen External Plugin Support und die Ordnerstruktur prüfen. Bei Bedarf den gesicherten Plugin-Ordner wieder einsetzen und neu starten. Projekte und eigene Presets nicht löschen.

### Prüfstatus

FMooP hat die erfolgreichen [Hardwaretests für B1016](tested.json) am 02.01.2027 auf Akai Force und MPC One Gen 2 mit Firmware 3.11.0 bestätigt. Die strikte SDK-Prüfung meldete keine Fehler oder Warnungen. Beide lokal konvertierten ARM-Pakete bestanden die Katalogprüfung. Pro ausgewählter Wellenform wechselt die orange Markierung zum nächsten Hauptstrich. Die Empfindlichkeit der physischen Q-Links bleibt unverändert.

SHA-256 des SDK-ZIP: `e3316374086b0d953c47124f8d6ebc90f6b0e4d4f5b8e97b87b566247d9a3789`
