# WAHN&SINN

**Microverse – Synth | FMooP**

The second instrument in FMooP’s Microverse – Synth series. WAHN&SINN is a compact, four-note paraphonic virtual-analog instrument for MPC and Force. Following ÜBEL&GEMEIN, it explores wide supersaw textures, FM, gritty basses, leads, pads and arpeggios in an original compact hardware-inspired interface.

![WAHN&SINN B1012 OSC page (rendered plugin skin)](docs/screenshots/wahn-sinn.png)

## Features

- Four-note paraphonic and mono operation; shared 12 dB low-pass filter and amplifier.
- Two oscillators, seven-saw detune, two-operator FM, ring modulation, PWM and noise.
- Filter and amplifier envelopes, LFO modulation, glide and a 12-bit DAC model.
- Built-in arpeggiator with internal and host-tempo operation.
- Six pages: OSC, MOD, VCF, AMP, ARP and GLOBAL. Change pages using the panel buttons; eight contextual Q-Links per page.
- 32 original factory presets: bass, lead, pad, pluck, keys, experimental and drums.
- Play via the host's pads or MIDI. No on-screen keyboard required.

## Release 1.0.1012

Download the single `WAHN-SINN-1.0.1012-mpc-sdk.zip` asset from Releases. It contains the Akai SDK 1.2 plugin folder, ARM32 and ARM64 VST2 binaries, a Windows x64 DLL, skin files and factory presets. Open MPC Catalogue installation targets MPC OS 3.10.1 or later with External Plugin Support enabled. ARM32 is for Gen1 MPC/Force; ARM64 is for Gen2 MPC. The Windows DLL is included for the separate MPC Desktop workflow, not an Open MPC standalone catalog target.

For manual standalone installation, extract the SDK archive and place the unmodified `FMooP - VST - WAHN&SINN` folder into the host's `VST2 Plugins` directory. Refresh the host's plugin list as required. Alternatively, once the entry is accepted and listed, use the Open MPC Plugin Manager.

## Notes

The output is dual mono; there are no built-in effects. Host-tempo arpeggiation does not implement PPQ-grid lock. Internal ARP tempo is 120 BPM. Screen graphics are parameter-linked diagrams, not real-time audio scopes. The DAC model is mathematical, not a measured hardware emulation.

B1012 was approved for release by the developer after their testing. The package passed strict SDK structural validation and Open MPC conversion/checks locally for both ARM architectures. This is not a platform-by-platform compatibility certification: individual test-device and firmware details have not been recorded in the handover.

## Support and license

Report issues in this repository's Issues tab. Please include MPC/Force model, OS version, plugin version and reproduction steps.

Closed-source freeware under [LicenseRef-Freeware](LICENSE). The SDK's MIT and font's OFL license notices are preserved within the SDK archive. The instrument is an independent FMooP product; not affiliated with or endorsed by Akai Professional, inMusic or other hardware makers.
