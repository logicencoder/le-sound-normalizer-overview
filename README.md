# Le Sound Normalizer

Le Sound Normalizer is a Windows desktop tool for people who watch films, series and games on a PC and do not want to keep reaching for the volume. It holds every sound under an output level you choose and compresses the gap between quiet dialogue and loud scenes inside the Windows audio path. A controller window sets the level, the compressor and the equalizer and shows what the processor is doing; the processing itself runs in a native audio component loaded by Windows Audio. It has no public page.

![Three Le Sound Normalizer windows side by side: the cyan palette in the dark theme, the green palette in the dark theme and the cyan palette in the light theme. Each shows Normalize ON, input and normalized LED meters, compressor knobs with gain reduction, the oscilloscope, the output spectrum and the 17-band equalizer](assets/le-sound-normalizer-three-themes.png)

> **About the screenshots:** the picture above is the running app on my own Windows computer, playing real audio. The pictures below were drawn by the application itself in a lab copy, with an invented signal instead of live audio.

## Tech stack

| Layer | Technologies |
|---|---|
| Controller | C#, Windows Forms, .NET Framework, x64 |
| Audio component | C++ Windows audio processing object (APO) loaded by the Windows shared-mode audio engine |
| Compatibility engine | WASAPI capture and playback with NAudio through an existing VB-CABLE installation |
| Processing | 32-bit floating-point audio, 1 to 8 channels, 8 to 192 kHz; compressor, sample-peak limiter, tone controls, 17-band equalizer, per-speaker trim |
| Spectrum and waveform | Loopback capture of the selected output, 2048-sample FFT |
| Packaging | One setup executable that carries the controller, the audio component and the runtime files |

## Output level and normalization

**Output level** is the ceiling for the loudest digital peak, from -60 to +12 dBFS, with a marker at 0. A limiter at the end of the chain keeps the output under it. The built-in Help suggests starting around -15 dBFS, lowering it if effects are still too loud and moving it toward 0 for louder output.

**Normalize ON/OFF** in the header switches processing off for a direct comparison: the original signal plays and the meters keep running.

## Compressor

The compressor panel has five controls: **Threshold** from -60 to 0 dB, **Ratio** from 1:1 to 10:1, **Attack** from 0.1 to 100 ms, **Release** from 50 ms to 2 s and **Output** from -60 to +12 dBFS, which is the same output level as the slider below. Each control shows its value under it. A **Gain reduction** LED meter beside them shows how many dB the compressor is taking away at that moment.

The **Sensitivity** slider is the ratio itself: 0 is 1:1 and 100 is 10:1, and moving the Ratio knob moves the slider. Optional **Soft**, **Balanced** and **NMS** buttons set the slider and the threshold of their mode in one click.

Settings > Compressor chooses which of the five controls are shown, whether they are drawn as knobs or as vertical faders, whether the gain reduction meter fills from the bottom, and whether a collapsed compressor keeps its two sliders. Two dynamics options sit there too:

- **Applause-safe dynamics** makes the compressor follow a 30 ms average level and lets the limiter recover quickly after short spikes, so applause and dense clicks do not pull the whole sound down.
- An experimental **Auto** button listens to the playing audio for about 15 seconds and sets threshold and ratio, leaving attack and release as they are.

![Le Sound Normalizer main window in the light theme with the compressor controls drawn as vertical faders, the Soft, Balanced and NMS buttons, the input and normalized LED meters, the output spectrum and the oscilloscope (lab copy, invented signal)](assets/le-sound-normalizer-main-window-light-faders.png)

## Volume, balance and output

**Volume** runs from 0 to 200% with a tick at 100%. Above 100% it adds a preamp boost before the limiter while Normalize is ON. **L/R balance** snaps to the centre, and Home or a double-click resets it.

The **playback output** list follows the Windows default output or a chosen one, and Refresh rescans the outputs. The speaker button mutes or unmutes that output only when you click it. File > **App mixer** opens the Windows per-app volume settings.

## Input and Normalized meters

Two LED meters show the signal before and after processing: a digital dBFS readout, left and right LED bars and a scale from -90 to +24 dBFS. The bars turn yellow from -24 dBFS and red from -12 dBFS, and OVER appears when a reading passes 0 dBFS. With per-speaker meters switched on, 5.1 and 7.1 outputs get one bar per speaker. Settings > Display sets the numeric readout, the LED fall speed and the display floor.

## Speakers

The speaker panel has one trim fader from -24 to +12 dB with a level meter for every speaker the output reports, for example FL and FR on stereo or eight channels on 7.1. Reset returns all speakers to 0 dB. The panel is off by default and is switched on in Settings > Compressor.

## Output spectrum and oscilloscope

The spectrum listens to the selected output through Windows loopback capture and runs a 2048-sample FFT. Its frequency axis uses the 17 equalizer band centres from 20 Hz to 20 kHz, so each caption sits above its equalizer slider. Header switches show **Raw input** (the estimated signal before the normalizer), **After effects** (the output) or both, and **Curve** draws smooth filled curves instead of bars. Dragging up or down in the plot stretches the dB scale.

The oscilloscope draws the waveform of the selected output from the same capture, with the same Raw input and After effects switches. Its **Wave intensity** slider in the header scales the drawing from 30% to 3000% without changing the audio, and Home or a double-click returns it to 100%.

## Equalizer

Settings > Compressor chooses between two equalizer views, and each keeps its own values:

- **Simple** has Bass, Middle and Treble, each from -18 to +18 dB.
- **17-band** has vertical sliders at 20, 31, 63, 90, 125, 180, 250, 355, 500 and 710 Hz and 1, 2, 4, 8, 12, 16 and 20 kHz, each from -18 to +18 dB. The 20 Hz and 20 kHz bands are shelves. A band moves 1 dB at a time with the Up and Down keys, and Home resets it to 0.

Three switches sit in the equalizer header:

- **EQ ON** bypasses only the equalizer.
- **After limiter** places the equalizer after the compressor and limiter, so a boosted band stays audible and a final limiter still holds the output level.
- **Bass safe** lets the compressor and limiter work only on the middle and treble, so loud bass does not pump the whole sound. The **Range** slider under the bands sets the protected bass span (0 to 150 Hz by default) and **Strength** sets how completely it is ignored.

## Presets

File > Save preset… writes everything set in the window to an XML file, and Load preset… brings it back:

- every knob and slider
- the equalizer bands as frequency and gain
- the speaker trims
- which panels are shown, collapsed or stretched, and their heights
- the window size, zoom, text size, theme and colour palette

The output device, the engine and the Settings window position are not part of a preset.

## Layout, zoom and appearance

![Le Sound Normalizer Settings window on the Compressor page: the eight pages Audio, Compressor, Inputs, Display, Layout, Application, Diagnostics and Logs on the left, and switches for the Threshold, Ratio, Attack, Release and Output level controls and for applause-safe dynamics](assets/le-sound-normalizer-settings-compressor.png)

Settings > Layout orders the dashboard blocks: Input / Normalized, Output level / Compression, Speaker levels, Output spectrum, Oscilloscope and Equalizer. It also sets which blocks are expanded and which stretch when the window grows, and switches the side rails on or off. A panel never grows beyond what its content can use, and when the window is lower than all minimum heights together the whole content is scaled down. Height handles under the panels change their height.

Settings > Application sets:

- **Zoom** from 10 to 300%, also with Ctrl + and Ctrl - and Ctrl with the mouse wheel.
- **Text size** from 20 to 180%, also with Ctrl 1 to 9.
- Minimize or close to the system tray, and a remembered window size.
- Arrow keys: Up and Down change the volume by 2%, and Left and Right change the output level by 1 dB.

Nothing is added to Windows startup. The Light and Dark switch and the Green and Cyan palette dots sit in the top right corner of the main window.

**Keep the effects active after the app is closed** is off by default: closing the app switches Normalize, the equalizer and the volume boost off in the system.

## Recording inputs

Settings > Inputs lists the recording inputs Windows reports, with a live level for each. A **Listen** button switches Windows "listen to this device" and applies on Save. A **Mute** button mutes the input at once. Refresh inputs rescans and drops unsaved edits.

## Audio engines

![Le Sound Normalizer Settings window on the Audio page: Windows Audio restart under Audio recovery, the processing engine set to System DSP, and the compatibility output latency and queue capacity](assets/le-sound-normalizer-settings-audio.png)

Settings > Audio chooses the processing engine:

- **System DSP** runs the application's own component inside Windows Audio and needs no Equalizer APO or virtual cable.
- **Compatibility** captures and plays back through WASAPI with an existing VB-CABLE installation, needs the controller to stay open and restores the default routes it changed when it stops. Its output latency and queue capacity are adjustable.
- **Automatic fallback** uses Compatibility when the system component cannot run.

**Restart audio** restarts the Windows Audio service after an administrator confirmation. It refuses while another running service depends on Windows Audio and keeps muted outputs muted. File > Connect to devices… attaches the System DSP to playback devices that Windows or a driver created later.

## Diagnostics, logs and help

Settings > Diagnostics shows the current engine, output, errors, startup timings and file locations. Settings > Logs shows App events, Native component and Crashes histories with UTC timestamps, refreshed twice per second; no audio is recorded. Help explains each control in one window.

## Installation

One setup file, LeSoundNormalizerSetup.exe, installs the controller and the audio component and asks for administrator approval.

## Playback it covers

Processing applies to audio that Windows sends through its shared-mode effects chain as 32-bit float PCM with 1 to 8 channels at 8 to 192 kHz. Encoded HDMI or S/PDIF passthrough and exclusive-mode streams bypass that chain. dBFS readings describe the digital signal; loudness in the room also depends on the amplifier and the speakers.

---

Private code: [le-sound-normalizer](https://github.com/logicencoder/le-sound-normalizer)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
