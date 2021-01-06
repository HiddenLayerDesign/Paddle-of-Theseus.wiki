# Paddle of Theseus
_"A skeuomorphic MIDI instrument with the affordances of a fretless bass with a whammy bar!"_

## Creators
* [Chase E Stewart](https://chasestewart.co) for [Hidden Layer Design](https://hiddenlayerdesign.com): Electronics, Software, Electrical Prototyping, Algorithms
* Eric Atencio: Mechanical design and prototyping, instrument body prototyping

Special Thanks
* Spencer Arrasmith
* Luke Padilla

## Overview
This project implements a bass-guitar-like skeuomorphic MIDI instrument out of a standard rowing paddle (or arbitrary instrument body) and sensors. The Teensy microcontroller takes in human inputs via sensor values and interprets them to provide MIDI output to an external MIDI sink.

The paddle has two modes of operation, [Instrument Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Instrument-Mode) and [Configuration Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Configuration-Mode). These modes can be toggled by the user on the paddle itself. However, using the configuration mode to change configurations beyond the default will require a serial connection over USB to the paddle at this stage in development. 

## Status/ Roadmap
The Paddle has reached a point towards being a minimum-viable product, 
but is still in-development in both hardware and software. 

At this point, no formal roadmap exists. If interest develops, I am happy to slightly formalize development.

## Usage Guide
1. [Instrument Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Instrument-Mode)
2. [Configuration Concepts](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Paddle-Configuration-Concepts)
3. [Configuration Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Configuration-Mode)
4. [Glossary](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Glossary)