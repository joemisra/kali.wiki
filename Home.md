![image](https://user-images.githubusercontent.com/326734/188243002-2eeb0e70-e826-40f7-a30f-a2e2358cf20f.png)

## Overview

The core idea for KALI is that complex and musical sonic patterns/beats can be created naturally by combining a modulated audio source with a time-domain (i.e. a delay) effect, **especially if the modulation is synchronized to the effect**.

Kali has two major sections to facilitate this.
* 32-bit (Float) 48000khz Stereo Time Domain FX Processor
* 6 x Bipolar 12-bit CV Outs (-7v to 7v) + 2 x Clocks

The L and R delay times are the main timebase to which everything else is synchronized; the rates of everything else can be adjusted in multiples of this time, both independently and (with the lfo rate knob) all at once.
The core idea for KALI is that complex and musical sonic patterns/beats can be created naturally by combining a modulated audio source with a time-domain (i.e. a delay) effect, especially if the modulation is synchronized to the effect.

Kali has two major sections to facilitate this.
* 32-bit (Float) 48000khz Stereo Time Domain FX Processor
* 6 x Bipolar 12-bit CV Outs (-7v to 7v) + 2 x Clocks

The L and R delay times are the main timebase to which everything else is synchronized; the rates of everything else can be adjusted in multiples of this time, both independently and (with the lfo rate knob) all at once.

## Specs

Kali is built around an [Electrosmith Daisy Patch Submodule](https://www.electro-smith.com/daisy/patch-sm), an embedded development platform (STM32 H7 @ 480mhz) with a high fidelity PCM3060 codec.

Audio input/output is 48000khz @ 24-bit, internally 32-bit (floating point).

Because of the generous SDRAM on the Daisy Patch Submodule, these delay lines have a maximum time of roughly 150 seconds per channel (we cap it at 10 seconds in most modes as that has proven to be a good generally useful range, but this maximum can be changed).

CV outputs are all 12-bit, and lowpassed to mitigate aliasing. Output range is -7v to 7v, most LFO modes can be toggled between bipolar and unipolar output. Currently their sample rate is once per block of audio, or 500hz.

### Synchronization

Sync in by pulse/trigger or TRS MIDI In (A or B, thx to lpzwmodules).
Pulse sync out x2

# The Panel

## CV Inputs + Knobs
Kali expects a range of 0v to 5v, you can think of this as 0% to 100% of a parameter's range. Input voltages from -5v to 0v will be flipped to positive voltages. Anything outside of -5v and 5v will be clipped.

The 8 knobs in the center of are attenuators, they will reduce the amplification of any CV input and they are normalled to 5v (So by default, 0% to 100%). 

### CV & KNOB  

META 1  
META 2  
LFO RATE (MULTIPLIER)  
LEFT DELAY TIME  
RIGHT DELAY TIME  
CUTOFF  
FEEDBACK  
MIX  

### KNOB ONLY  

LFO ADJUST
DELAY ADJUST

### TRIGGER/GATE IN & BUTTON

SYNC IN  
FREEZE IN  

Input and button are linked.

### ALSO

OLED + ENCODERS
MIDI IN/OUT
