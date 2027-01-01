# WAHN&SINN

The second instrument in FMooP’s Microverse – Synth series. WAHN&SINN is a compact, four-note paraphonic virtual-analog instrument for MPC and Force. Following ÜBEL&GEMEIN, it explores wide supersaw textures, FM, gritty basses, leads, pads and arpeggios in an original compact hardware-inspired interface.

![WAHN&SINN B1016 OSC page (rendered plugin skin)](docs/screenshots/wahn-sinn.png)

## Features

- Four-note paraphonic and mono operation; shared 12 dB low-pass filter and amplifier.
- Two oscillators, seven-saw detune, two-operator FM, ring modulation, PWM and noise.
- Filter and amplifier envelopes, LFO modulation, glide and a 12-bit DAC model.
- Built-in arpeggiator with internal and host-tempo operation.
- Six pages: OSC, MOD, VCF, AMP, ARP and GLOBAL. Change pages using the panel buttons; eight contextual Q-Links per page.
- 32 original factory presets: bass, lead, pad, pluck, keys, experimental and drums.
- Play via the host's pads or MIDI. No on-screen keyboard required.

## Release 1.0.1016

[Download WAHN-SINN-1.0.1016-mpc-sdk.zip](https://github.com/Fmoop/WAHN-SINN/releases/download/v1.0.1016/WAHN-SINN-1.0.1016-mpc-sdk.zip). This standalone instrument targets Akai Force (ARM32) and MPC One Gen 2 (ARM64), firmware 3.11.0. The Open MPC Catalogue minimum is MPC OS 3.10.1 with External Plugin Support enabled. The package includes both ARM builds, six touch pages and 32 factory presets, without Windows or desktop binaries.

Each of the 15 selectors now has one major tick per choice. The orange tick follows the pointer: seven positions for OSC1 Wave and six for OSC2 Wave. This changes the display, not encoder sensitivity, sound, automation or preset data. New artwork identifies the plugin in Sounds and Track Edit.

See [installation and updates (English / Deutsch)](INSTALL.md) for backup instructions and the release checksum.

## Notes

The output is dual mono; there are no built-in effects. Host-tempo arpeggiation does not implement PPQ-grid lock. Internal ARP tempo is 120 BPM. Screen graphics are parameter-linked diagrams, not real-time audio scopes. The DAC model is mathematical, not a measured hardware emulation.

FMooP confirmed successful [B1016 hardware tests](tested.json) on Akai Force and MPC One Gen 2, both running firmware 3.11.0, on 2 January 2027. The standalone ZIP passed strict SDK 1.2 validation, including both browser images. Both converted architectures passed local Open MPC catalog checks. See [release metadata](docs/release-1.0.1016.json) for details.

## Support and license

Report issues in this repository's Issues tab. Please include MPC/Force model, OS version, plugin version and reproduction steps.

Closed-source freeware under [LicenseRef-Freeware](LICENSE). The SDK's MIT and font's OFL license notices are preserved within the SDK archive. The instrument is an independent FMooP product; not affiliated with or endorsed by Akai Professional, inMusic or other hardware makers.
