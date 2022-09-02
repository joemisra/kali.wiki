![97B3BC6C-DB97-4075-8A7B-EA67559265D7_1_201_a](https://user-images.githubusercontent.com/326734/188242902-d536d48c-fcb5-445b-9de6-2860ec23cebe.jpeg)

## Kali is the Boss of Time

Kali does many things, but has two major sections.
* 32-bit (Float) 48000khz Stereo Time Domain FX Processor
* 6 x Bipolar 12-bit CV Outs (-7v to 7v) + 2 x Clocks

Initially, the focus for Kali was this: These two sections are synchronized, with options for multiplying/dividing the respective rates relative to the "master" clocks. With this combination, it is possible to quickly produce very complex rhythmic, polyrhythmic, pulsing combinations of a modulated audio source and delay.

## Specs

Kali is built around an [Electrosmith Daisy Patch Submodule](https://www.electro-smith.com/daisy/patch-sm), an embedded development platform (STM32 H7 @ 480mhz) with a high fidelity PCM3060 codec.

Audio input/output is 48000khz @ 24-bit, internally 32-bit (floating point).

Because of the generous SDRAM on the Daisy Patch Submodule, these delay lines have a maximum time of roughly 150 seconds per channel (we cap it at 10 seconds in most modes as that has proven to be a good generally useful range, but this maximum can be changed).

CV outputs are all 12-bit, and lowpassed to mitigate aliasing. Output range is -7v to 7v, most LFO modes can be toggled between bipolar and unipolar output. * These can run at audio rates, but are pretty lo-fi and crunchy.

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
