---
layout: default

title: Audio device
description: "Using multiple sound card inputs and outputs in a score"

parent: Devices
grand_parent: Reference

permalink: /devices/audio-device.html
---

# Audio device

The Audio device exposes the inputs and outputs of the sound card, and the buses of the document, as addresses of the device tree. Any process can read from these addresses or send to them, for instance to send a part of the score to a specific pair of loudspeakers, or to take a microphone from a specific input.

![Device setup window]({{ site.img }}/reference/devices/audio/audio-0.png)

## Selecting the audio interface

The Audio device describes routing inside the document; select the actual driver,
capture device, playback device, sample rate and buffer size in **Preferences → Audio**.

On Windows, the default driver is **WASAPI (miniaudio)**.
Its **Default device** entry follows the Windows system default, including changes
made in the Windows mixer. Selecting a named interface instead pins that endpoint.
On a fresh configuration, capture also follows the system default where the
backend supports it; existing saved device choices are preserved.

Check the capture selection before routing `audio:/in/main`: it is the selected
input device, not necessarily the interface used for playback. Enable the audio
engine, then connect the input bus to a process audio inlet. Avoid connecting a
live microphone straight to loudspeakers without controlling gain.

## Device tree

The Audio device holds the following addresses for a sound card with N inputs and M outputs:

* `audio:/in/main` and `audio:/out/main` carry every channel of the sound card. The root interval of a score sends its sound to `audio:/out/main`.
* `audio:/in/1` to `audio:/in/N`, and `audio:/out/1` to `audio:/out/M`, carry one channel each. Channels are numbered from 1.
* `audio:/out/cue` is the bus where the metronome and the count-in click (see [The cue bus](#the-cue-bus)).
* Each bus added to the document has its own address (see [Buses](#buses)).

![Device tree of a sound card with four inputs and eight outputs, and four buses]({{ site.img }}/reference/devices/audio/audio-1.png)

Several processes sending audio to the same address are summed. An address keeps only the channels it has room for, so a stereo signal sent to `audio:/out/3` plays its first channel on output 3 and loses the second one. To play a stereo signal on outputs 3 and 4, send it to a bus routed to those outputs (see [[Audio routing]] for the other ways).

## Gains

The value of each address is its gain, between 0 and 1 (1 leaves the signal unchanged). Gains can be automated and edited in the [[Device explorer]], and they are saved with the document. They apply as follows:

* `audio:/in/N` and `audio:/out/N` are the gains of their channel. The faders of the Inputs and Outputs sections of the [[Mixer]] show them in dB.
* `audio:/in/main` scales every input, and `audio:/out/main` scales every output. The volume control at the bottom of the window is a shortcut to `audio:/out/main`.
* The value of a bus is the gain of that bus (see [Gain of a bus](#gain-of-a-bus)).

## Buses

A bus is an address of the Audio device with its own number of channels. It sums what processes send to it, for the processes that read it. Furthermore, a bus can take channels of the sound card, send to channels of the sound card, or both.

To add a bus, choose **Add child** in the contextual menu of the Audio device in the [[Device explorer]], or press the **+** button of the Buses section of the [[Mixer]]. The dialog has four settings:

* **Name**, which gives the address of the bus (`my_bus` becomes `audio:/my_bus`).
* **Channels**, from 1 to 127.
* **From the sound card**, a matrix where each channel of the bus takes one input of the sound card, or none.
* **To the sound card**, a matrix where each channel of the bus goes to one output of the sound card, or none.

In the example below, the bus `speakers` has two channels and sends them to outputs 3 and 4 of the sound card.

![Bus dialog]({{ site.img }}/reference/devices/audio/audio-2.png)

The two matrices give four uses of a bus:

* A bus routed in neither matrix carries sound between processes only, for instance from a set of processes to a reverb that reads the bus.
* A bus routed **from** the sound card is an input, for instance a stereo pair of microphones on inputs 3 and 4.
* A bus routed **to** the sound card is an output, for instance a stereo pair of loudspeakers on outputs 3 and 4.
* A bus routed in both matrices monitors its inputs. The inputs it takes go to the outputs it sends to, together with what processes send to the bus. When nothing writes to it, the bus bypasses the score.

Buses run with the execution of the score. They carry sound while the score plays, and a monitoring bus is silent while the score is stopped.

### Gain of a bus

The gain of a bus scales the card inputs it takes (together with `audio:/in/main` and the `audio:/in/N` of each input) and what processes send to it. The card outputs it is sent to then apply `audio:/out/N` and `audio:/out/main`, as for any other sound.

### The audio routing window

The audio routing window shows every bus against the channels of the sound card, in two tables (**From the sound card** and **To the sound card**). Open it with the **▦** button of the Buses section of the [[Mixer]], or with **Audio routing...** in the contextual menu of a bus strip.

In the example below, `mics` takes inputs 1 and 2, `speakers` sends to outputs 3 and 4, `reverb` carries sound between processes only, and `monitor` sends inputs 3 and 4 to outputs 7 and 8.

![Audio routing window]({{ site.img }}/reference/devices/audio/audio-3.png)

### The cue bus

*score* creates `audio:/out/cue` in every document, on outputs 1 and 2. The metronome and the count-in click on this bus, so route it to the outputs of your headphones (in the routing window or in the bus dialog) to keep the clicks out of the loudspeakers. The mixer does not remove the cue bus, because *score* creates it again each time the audio device connects.

### Documents from earlier versions

Earlier versions of *score* had three kinds of ports on the Audio device (input ports and output ports mapped onto channels of the sound card, and virtual ports). A document from an earlier version opens with these ports as buses. Conversely, a document saved with buses opens in an earlier version with the same ports, except that a monitoring bus loses its outputs there.
