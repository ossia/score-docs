---
layout: default

title: Audio routing
description: "How audio goes from a process to another"

parent: In depth

permalink: /in-depth/audio-routing.html
---

# Audio routing

*score* routes audio in two ways, which can be combined in the same score. Propagation mixes each process into its parent interval, up to the main output. Explicit routing sends an outlet to an address of the [[Audio device]] (a channel of the sound card, the main output or a bus), or to another process through a cable.

## Propagation

An audio outlet with **Propagate** on sends its sound to its parent interval. Each interval sums its processes and sends the result to its parent scenario, recursively up to the root interval of the score, which sends to `audio:/out/main` (the outputs of the audio interface selected in **Preferences → Audio**). An interval sums its processes with as many channels as the widest of them.

Select an audio outlet to turn its propagation on or off in the [[inspector]]. When you connect an audio outlet to another audio inlet, *score* turns propagation off on that outlet, so the dry output of the source process is no longer mixed in its parent interval.

New processes propagate by default. To start them without propagation, turn off **Propagate new processes** in **Preferences → Audio**. The processes created from then on start with Propagate off, while the processes already in a document, and the ones you paste or duplicate, keep their own state. This helps in a score where each process is routed by hand, since a process that propagates by default is easy to miss.

## Sending to an address

An audio outlet can also send to an address of the [[Audio device]], set in its inspector (`audio:/out/main`, a single output such as `audio:/out/3`, or a bus). In the same way, an audio inlet can read from `audio:/in/main`, from a single input, or from a bus.

The channels of a signal land on the channels of the address in order:

* `audio:/out/N` has one channel, so only the first channel of the signal plays there.
* `audio:/out/main` has every output of the sound card, so channel 1 of the signal plays on output 1, channel 2 on output 2, and so on.
* A bus has the number of channels set in its dialog. Channels of the signal beyond that number are dropped, and the channels of the bus that the signal does not reach stay silent.

## Choosing the output channels

There are two ways to play a stereo file on outputs 3 and 4:

1. In the [[Soundfiles]] process, set **Start channel** to 2, which moves the channels of the file by two. Then let the process propagate, or send its outlet to `audio:/out/main`.
2. Add a bus with two channels, route it to outputs 3 and 4 (see [Buses]({{ site.baseurl }}/devices/audio-device.html#buses)), and send the outlet of the process to that bus.

The first way only exists for sound files. For any other process (synthesizers, effects, plugins), use a bus.

The **Upmix channels** setting of a sound file copies a mono file onto several channels. When **Auto-Stereo** is on in **Preferences → Audio**, a sound file process that loads a mono file sets Upmix channels to 2, so the file plays on both sides of a stereo pair. Upmix channels has no effect on files with two channels or more.

## Routing without propagation

A score can turn propagation off everywhere and route each process by hand. In that case, there are three ways to reach the sound card:

* Send mono signals to the single outputs (`audio:/out/N`).
* Send to `audio:/out/main`, using the Start channel of a sound file to choose its outputs.
* Send to buses routed to the sound card, or to groups (see below) whose output goes to such a bus.

## Groups

An interval marked as an **Audio group** in its inspector gets a strip in the Groups section of the [[Mixer]], with a fader and three buttons:

* **M** mutes the group.
* **S** solos the group, which silences the groups that neither contain it nor are inside it.
* **P** sends the sound of the group to its parent interval when on, and to the output address of the interval (for instance a bus) when off.

## Splitting and stacking channels

Two [[Audio utilities]] change how the channels of a signal are grouped:

* The [Audio Splitter]({{ site.baseurl }}/processes/audio-utilities.html#splitter) turns a multichannel signal into one mono outlet per channel. Set its **Channels** to the number of channels of the source. For instance, it lets each channel of a stereo or multichannel file feed its own source in a spatialization process.
* The [Stereo merger]({{ site.baseurl }}/processes/audio-utilities.html#stereo-merger) stacks its inputs, the first one on channels 1 and 2, the second one on channels 3 and 4, and so on.
