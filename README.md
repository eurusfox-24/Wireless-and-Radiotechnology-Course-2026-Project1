# Frequency Component Isolation - Filter Design

## Course: Wireless and Radiotechnology Course 2026

### Overview
This repository contains the filter design assignment demonstrating how to isolate specific frequency components from a composite input signal.

### Input Signal
The composite input signal is a sum of four distinct sine waves:

`Input Signal = A1*sin(2*pi*100*t) + A2*sin(2*pi*200*t) + A3*sin(2*pi*300*t) + A4*sin(2*pi*400*t)`

### Filter Design Table
The following table outlines the appropriate filter types and theoretical cutoff frequencies required to isolate or reject the specified frequency components. The cutoff frequencies are designed to sit midway between the signal frequencies to provide optimal separation.

| Frequency Component | Filter Type | Cutoff Frequency/Frequencies |
| :--- | :--- | :--- |
| **100 Hz** | Low Pass Filter (LPF) | 150 Hz |
| **400 Hz** | High Pass Filter (HPF) | 350 Hz |
| **100 Hz and 200 Hz** | Low Pass Filter (LPF) | 250 Hz |
| **200 Hz** | Band Pass Filter (BPF) | 150 Hz and 250 Hz |
| **300 Hz** | Band Pass Filter (BPF) | 250 Hz and 350 Hz |
| **300 Hz and 400 Hz** | High Pass Filter (HPF) | 250 Hz |
| **200 Hz and 300 Hz** | Band Pass Filter (BPF) | 150 Hz and 350 Hz |
| **200 Hz, 300 Hz, and 400 Hz** | High Pass Filter (HPF) | 150 Hz |
| **100 Hz and 400 Hz** | Band Stop Filter (BSF) | 150 Hz and 350 Hz |

### Submission Details
This repository serves as the final submission for the filtering assignment.
