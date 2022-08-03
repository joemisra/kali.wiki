# Kali is the Boss of Time

Kali does many things, but has two major sections.
* 32-bit 48000khz Stereo Time Domain FX Processor
* 6 x Bipolar 12-bit CV Outs + 2 x Clocks

Initially, the focus for Kali was this: These two sections are synchronized, with options for multiplying/dividing the respective rates relative to the "master" clocks. With this combination, it is possible to quickly produce very complex rhythmic, polyrhythmic, pulsing combinations of a modulated audio source and delay.

## Specs

Because of the generous SDRAM on the Daisy Patch Submodule, these delay lines have a maximum time of roughly 150 seconds per channel (we cap it at 10 seconds in most modes as that has proven to be a good general useful range, but this maximum can be changed).

# FX Modes
## Basic
### Basic & Ping-Pong
### Water (Modulated Delay)
### Fire (M/S Delay)

## Parvati (Grains)
### Chorus
### Parvati
### Knives
### Shards
### Splat

## Kali (Distortion)
### Sin
### Satch
### Diode
### Fold
### OD

## External Feedback Path

Normally the feedback path only has a FIR cutoff filter in it. If you would like to experiment with putting analog filters or any other sort of modules in the feedback path, this is where to do it.

Left In -> Basic Delay but Mono -> Left Out -> YOUR FEEDBACK PATH HERE -> Right In -> Wet + Dry -> Right Out

## TODO

Breakdown of FX modes / submodes & their controls
Breakdown of CV Out modes & their controls
LFO Edit Page
Options Page
Freeze
Sync
"Hidden" Commands
Troubleshooting / FAQ