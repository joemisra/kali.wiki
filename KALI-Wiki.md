## Kali is the Boss of Time

Kali does many things, but has two major sections.
* 32-bit 48000khz Stereo Time Domain FX Processor
* 6 x Bipolar 12-bit CV Outs + 2 x Clocks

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

# FX Modes

These modes use META 1 and META 2 for algorithm specific settings, all other controls serve the same function unless noted otherwise.

Knob positions are stored for each mode and submode as you are editing, and will be recalled. When you select a mode for the first time, positions are initialized to wherever knobs (or CV input) are set.

## Basic
### Basic & Ping-Pong
M1: Fine Time Adjust   
M2: Sharp Time Divider. 

M1 and M2 change delay time independently of the master l/r times other parts of kali use.  
"Sharp Time Divider" Divides L Time and R Time by a whole number, with no smoothing - note that because of this it has a risk of introducing clicks while it is being adjusted or modulated.

### Free & FreePong
As above, but L Time and R Time are independent.

## Parvati (Grains)

### Chorus
M1: Modulation Rate   
M2: Modulation Amplification   

### Parvati (Submode)
M1: Grain Speed (?)   
M2: Multiplier (?)   

Old school harmonizer / granular delay. 3 grains per channel running at slightly different speeds.

### Knives
M1: Grain Speed (?)   
M2: Multiplier (?)   

### Shards
M1: Grain Speed (?)   
M2: Multiplier (?)   

### Splat
M1: Grain Speed (?)   
M2: Multiplier (?)  

### Gramma (Parvati + AM)
M1: Grain Speed (?)   
M2: Multiplier (?)  

Gramma is the same algorithm as Parvati above, but one of the control signals used in the algorithm is applied to amplitude as well.

### Grampa (Knives + AM)
M1: Grain Speed (?)   
M2: Multiplier (?)  

Grampa is the same algorithm as Knives above, but one of the control signals used in the algorithm is applied to amplitude as well.

## Kali (Distortion)
### Sin
M1: L Amount   
M2: R Amount   

Sin is a waveshaper:

`sin(in * PI_F * 20.f * Meta)`

### Satch
M1: Threshold   
M2: L+R Gain   

Satch is a digital saturation algorithm that has quite a lot of gain and over the top feedback.

### Diode
M1: Threshold   
M2: L+R Gain (Post)   

Diode is a simple rectifier:


`in / (threshold + abs(in))`


### Fold
M1: Threshold   
M2: L+R Gain (Post)   

Fold is a wavefolder:

    `if (in > threshold || in < -threshold)`
    `{`
         `out = fabs(fabs(fmod(in - threshold, threshold * 4)) - threshold * 2) - threshold;`
    `}`


### OD

## External Feedback Path

Normally the feedback path only has a FIR cutoff filter in it. If you would like to experiment with putting analog filters or any other sort of modules in the feedback path, this is where to do it.

Left In -> Basic Delay but Mono -> Left Out -> YOUR FEEDBACK PATH HERE -> Right In -> Wet + Dry -> Right Out


### CV Out

The 6 CV outputs are divided into groups of 3 L and 3 R.

In synchronized modes, left side outputs follow L Time, and right side outputs follow R Time.

For any mode that uses "typical" oscillators, the following shapes are available:

* Sine
* Triangle
* Saw
* Ramp
* Square
* Band-limited Triangle
* Band-limited Saw
* Band-limited Square

Each can be set to bipolar or unipolar mode.

Each has an independent rate divider, by default the rate matches L Time or R Time (depending on which side).

## Sync

LFO ADJ: Unused.



## Sample & Hold

LFO ADJ: Slew rate.

This is a random source that is based on the ClockedNoise model in Mutable Instruments' Plaits.

## Track & Hold

LFO ADJ: Hold Probability

Track & Hold randomly holds the current value of whatever waveform is selected, then allows it through again.

## Oscillator

Audio rate modulators; CV outputs are 12-bit and low passed filter, so crunchy, but capable of fm etc.

LFO ADJ: Unused.

## Envelope Follower

LFO ADJ: Adjust Time*

Left side follows left audio input, and right side follows right audio input.

## TODO

Breakdown of FX modes / submodes & their controls
Breakdown of CV Out modes & their controls
LFO Edit Page
Options Page
Freeze
Sync
"Hidden" Commands
Troubleshooting / FAQ