# Le Sound Normalizer

![Three Le Sound Normalizer windows side by side: the cyan palette in the dark theme, the green palette in the dark theme and the cyan palette in the light theme. Each shows Normalize ON, input and normalized LED meters, compressor knobs with gain reduction, the oscilloscope, the output spectrum and the 17-band equalizer](assets/le-sound-normalizer-three-themes.png)

You are watching a film, people are talking quietly, then an action scene starts and you reach for the volume again. And again when it is over. It annoyed me, so I built a normalizer for it. It was also my test of building, compiling and packaging an application for Windows, because most of what I write is for Linux and I wanted to try this too.

Le Sound Normalizer sits in the sound path of Windows. You tell it how loud is loud enough, and it keeps every sound under that level and brings quiet dialogue and loud scenes closer together, in films, series and games. In one window you set the level, the compressor and the equalizer and watch what they are doing. The work itself is done by a small native component that Windows Audio loads. It has no public page.

## Tech stack

| Layer | Technologies |
|---|---|
| Controller | C#, Windows Forms, .NET Framework, x64 |
| Audio component | C++, Windows audio processing object (APO) |
| Audio libraries | WASAPI, NAudio |
| Sound processing | Compressor, limiter, tone controls, 17-band equalizer, per-speaker trim, 1 to 8 channels |
| Packaging | One setup program |

## Output level and normalization

This is the one slider you need first. **Output level** says how loud the loudest moment may be, from -60 to +12 dBFS, with a marker at 0, and a limiter at the very end makes sure nothing gets over it. The Help in the app suggests starting around -15 dBFS. If explosions are still too loud, go lower; if you want it louder, move toward 0.

Want to hear what it does? Click **Normalize ON/OFF** in the header. Processing stops, you hear the original sound and the meters keep running.

## Compressor

![Compressor during a loud sound, taking away 9.3 dB: panel with Threshold, Ratio, Attack, Release and Output knobs, the gain reduction meter, the Auto button and the Sensitivity and Output level sliders](assets/le-sound-normalizer-compressor.png)

The compressor is what brings whispering and shooting closer together. It has five controls: **Threshold** from -60 to 0 dB, **Ratio** from 1:1 to 10:1, **Attack** from 0.1 to 100 ms, **Release** from 50 ms to 2 s, and **Output** from -60 to +12 dBFS, which is the same output level as the slider below. The value is written under each of them, and the **Gain reduction** LED meter next to them shows how many dB are being taken away right now.

If you do not want to study compressors, use the **Sensitivity** slider. It is the ratio under a simpler name: 0 is 1:1, 100 is 10:1, and the Ratio knob and the slider move together. You can also show the buttons **Soft**, **Balanced** and **NMS**, which set the slider and the threshold with one click.

In Settings > Compressor you choose which of the five controls you want to see, whether they are knobs or vertical faders, whether the gain reduction meter fills from the bottom, and whether the two sliders stay when you fold the compressor. Two more things for the sound are there:

- **Applause-safe dynamics** is for applause and other dense clicks. The compressor follows a 30 ms average and the limiter recovers quickly after a short spike, so the clapping does not pull the whole sound down.
- The **Auto** button is an experiment. It listens to what is playing for about 15 seconds and sets the threshold and ratio for you. Attack and release stay as you had them.

## Volume, balance and output

![Header with the Normalize ON button, the balance and volume sliders, the speaker button and the output list with Refresh](assets/le-sound-normalizer-header.png)

**Volume** goes from 0 to 200%, with a tick at 100%. Above 100% it adds a boost after the limiter while Normalize is ON, so the evened-out sound gets louder as a whole, but never over 0 dBFS. **L/R balance** catches in the centre, and Home or a double-click puts it back there.

In the **playback output** list you pick where the sound goes, or let it follow the Windows default. Refresh looks for the outputs again. The speaker button mutes or unmutes that output only when you click it yourself. File > **App mixer** opens the Windows volume settings for single applications.

## Input and Normalized meters

![Input and Normalized panels during a loud sound: input -0.4 dBFS with the LED bars deep in red, normalized output -12.0 dBFS](assets/le-sound-normalizer-meters.png)

On the left is what came in, on the right what goes to your speakers. Both have the number in dBFS, LED bars for left and right and a scale from -90 to +24 dBFS. The bars turn yellow from -24 dBFS and red from -12 dBFS, and when it goes over 0 dBFS, OVER lights up. With 5.1 and 7.1 you can have a bar for every speaker. The numbers, how fast the LEDs fall and where the display begins are set in Settings > Display.

## Speakers

When one speaker is louder than the others, you can fix it here. Every speaker your output has gets a fader from -24 to +12 dB and a level meter: FL and FR on stereo, eight channels on 7.1. Reset puts all of them back to 0 dB. The panel is off at first; you switch it on in Settings > Compressor.

## Output spectrum and oscilloscope

![Oscilloscope at 740% intensity and below it the output spectrum in bars from 20 Hz to 20 kHz, both showing a loud sound after the effects](assets/le-sound-normalizer-oscilloscope-spectrum.png)

Here you can see the sound. The spectrum listens to what really goes to the chosen output, through Windows loopback capture, and works it out with a 2048-sample FFT. Its frequencies, from 20 Hz to 20 kHz, are the same 17 as in the equalizer, so each caption stands right above its slider. You can show **Raw input** (an estimate of the signal before the normalizer), **After effects** (what comes out), or both, and **Curve** draws smooth filled curves instead of bars. Drag up or down in the picture to stretch the dB scale.

The oscilloscope draws the wave of the same sound, with the same Raw input and After effects switches. When the wave is too small to see, **Wave intensity** in its header enlarges the drawing from 30% to 3000%. It changes only the picture, not the sound. Home or a double-click returns it to 100%.

## Equalizer

![17-band equalizer with a slider and a dB value per band, the After limiter, Bass safe and EQ ON switches and the Range and Strength sliders](assets/le-sound-normalizer-equalizer.png)

There are two, you choose in Settings > Compressor, and each remembers its own values:

- **Simple** has just Bass, Middle and Treble, each from -18 to +18 dB.
- **17-band** has sliders at 20, 31, 63, 90, 125, 180, 250, 355, 500 and 710 Hz and 1, 2, 4, 8, 12, 16 and 20 kHz, also from -18 to +18 dB. The first and the last one, 20 Hz and 20 kHz, are shelves. The Up and Down keys move a band by 1 dB and Home puts it back to 0.

In its header are three switches:

- **EQ ON** switches only the equalizer off and on.
- **After limiter** puts the equalizer behind the compressor and limiter. When you add bass, you really hear it, and one more limiter at the end still keeps your output level.
- **Bass safe** leaves the bass alone and lets the compressor and limiter work only on the middle and treble. A strong bass then does not make the whole sound pump. **Range** under the bands says how far the protected bass goes (0 to 150 Hz by default) and **Strength** how completely it is left out.

## Presets

Once you have it the way you like, save it. File > Save preset… writes everything in the window to an XML file and Load preset… brings it back:

- every knob and slider
- the equalizer bands as frequency and gain
- the speaker trims
- which panels are shown, collapsed or stretched, and their heights
- the window size, zoom, text size, theme and colour palette

The output device, the engine and the position of the Settings window are not saved in it.

## Layout, zoom and appearance

![Le Sound Normalizer Settings window on the Compressor page: the eight pages Audio, Compressor, Inputs, Display, Layout, Application, Diagnostics and Logs on the left, and switches for the Threshold, Ratio, Attack, Release and Output level controls and for applause-safe dynamics](assets/le-sound-normalizer-settings-compressor.png)

You can put the window together your way. In Settings > Layout you order the blocks: Input / Normalized, Output level / Compression, Speaker levels, Output spectrum, Oscilloscope and Equalizer. You choose which are open, which stretch when you enlarge the window, and whether the side rails are there. The handles under the panels change their height. A panel does not grow bigger than it can use, and when the window is too low for everything, the whole content gets smaller.

In Settings > Application you find:

- **Zoom** from 10 to 300%, also with Ctrl + and Ctrl -, or Ctrl and the mouse wheel.
- **Text size** from 20 to 180%, also with Ctrl 1 to 9.
- Minimizing or closing to the system tray, and remembering the window size.
- Arrow keys: Up and Down change the volume by 2%, Left and Right the output level by 1 dB.

The app does not add itself to Windows startup. Light and Dark, and the Green and Cyan colours, are switched in the top right corner of the main window.

When you close the app, Normalize, the equalizer and the volume boost are switched off in the system too. If you want them to stay, turn on **Keep the effects active after the app is closed**.

## Recording inputs

Settings > Inputs shows the microphones and other recording inputs that Windows knows, each with its live level. **Listen** switches the Windows function "listen to this device" and takes effect when you press Save. **Mute** works at once. Refresh inputs looks for them again and forgets changes you have not saved.

## Audio engines

![Le Sound Normalizer Settings window on the Audio page: Windows Audio restart under Audio recovery, the processing engine set to System DSP, and the compatibility output latency and queue capacity](assets/le-sound-normalizer-settings-audio.png)

In Settings > Audio you choose how the sound is processed:

- **System DSP** is the app's own component right inside Windows Audio. You need neither Equalizer APO nor a virtual cable.
- **Compatibility** goes another way, through WASAPI and VB-CABLE, if you have it installed. The app has to stay open, and when it stops, it puts back the default devices it changed. You can set its latency and queue capacity.
- **Automatic fallback** uses Compatibility when the system component cannot run.

When the sound in Windows gets stuck, **Restart audio** restarts the Windows Audio service after an administrator confirms it. It will not do it while another running service depends on it, and what was muted stays muted. When Windows or a driver adds a new device later, File > Connect to devices… connects System DSP to it.

## Diagnostics, logs and help

When something does not work, Settings > Diagnostics shows the engine, output, errors, how long the start took and where the files are. Settings > Logs keeps the history of App events, the Native component and Crashes with UTC times, refreshed twice per second. The sound itself is never recorded. Help explains every control in one window.

## Installation

One file, LeSoundNormalizerSetup.exe, installs everything, the controller and the audio component. It asks for administrator approval.

## Playback it covers

It works on sound that Windows sends through its shared mode, as 32-bit float PCM with 1 to 8 channels at 8 to 192 kHz. When you send encoded sound over HDMI or S/PDIF to a receiver, or a program takes the device in exclusive mode, the sound goes around it. And dBFS tells you about the digital signal; how loud it is in your room also depends on the amplifier and the speakers.

---

Private code: [le-sound-normalizer](https://github.com/logicencoder/le-sound-normalizer)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
