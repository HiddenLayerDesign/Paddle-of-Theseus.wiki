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

## Glossary
* [Affordances](https://en.wikipedia.org/wiki/Affordance) - As appropriated by Don Norman for _The Design of Everyday Things_, The "action possibilities" of an object. For example, a door can be "opened" and "closed", a guitar can be "fretted" and "strummed", a volume knob can be "rotated". The paddle uses unrelated sensors to mimic the affordances of a guitar (or more specifically a fretless bass with a whammy bar). 
* [Configuration Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Configuration-Mode) - A mode that allows the user to edit configurations to their preferences. These settings are saved, and the user's latest changes are reflected in the way the instrument is configured in Instrument Mode.
* [DAW (Digital Audio Workstation)](https://en.wikipedia.org/wiki/Digital_audio_workstation) - a program or piece of hardware specialized towards the production of music. 
* Mode of Operation - One of the ways you can interact with the paddle. The two modes of operation are Instrument Mode and Configuration Mode, and the paddle is always in one or the other of these modes.
* [Instrument Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Instrument-Mode) - The standard mode of the paddle, wherein the user plays the instrument to generate MIDI messages to send to the MIDI sink.
* [MIDI (Music Instrument Digital Interface)](https://www.midi.org/) A digital music protocol that standardizes music-related messages to/from keyboards, instruments, interfaces, and DAWs no matter the company or creator.
* MIDI sink - any running software that accepts MIDI input- this could be a DAW , another MIDI-enabled instrument or keyboard, or an interface.
* [Skeuomorph](https://en.wikipedia.org/wiki/Skeuomorph) - Per Wikipedia, "a physical ornament or design on an object made to resemble another material or technique"
* Paddle of Theseus (or "Paddle") - this project.
* User - the person interacting with the Paddle.
* [Vibrato System](https://en.wikipedia.org/wiki/Vibrato_systems_for_guitar) - Another name for a Whammy Bar, which allows for temporary decreasing (and increasing in some systems) the pitch of vibrating strings by depressing a lever arm coming out from the guitar. 
* Serial Connection - A virtual connection between two controllers (such as the Paddle and your Computer, via USB-port) allowing for them to exchange information. Not every USB connection provides a serial connection.
* Sensor - A device that converts inputs to electrical signals. Sensors provide the affordances that the user has to create signals to send to the MIDI sink. Essentially, playing the Paddle is interacting with the various sensors.

## Status/ Roadmap
The Paddle has reached a point towards being a minimum-viable product, 
but is still in-development in both hardware and software. 

At this point, no formal roadmap exists. If interest develops, I am happy to slightly formalize development.

## Usage Guide
1. [Instrument Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Instrument-Mode)
2. [Configuration Concepts](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Paddle-Configuration-Concepts)
3. [Configuration Mode](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Configuration-Mode)