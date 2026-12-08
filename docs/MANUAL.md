# πMenT 0.3.2 — manual

πMenT has four pages. Every knob has its own Q-Link: touching a knob brings up its bank, A or B. Buttons are set on screen.

πMenT opens on the INIT preset, a simple sound to start from.

## OSC / MIX

![OSC / MIX page](images/osc.png)

**OSC 1 and OSC 2**

- WAVE picks the waveform from a list.
- Touch the five lights to set OCTAVE 1; OCTAVE 2 has its own knob.
- SEMITONE and DETUNE offset oscillator 2; TUNE tunes the instrument.
- PULSE WIDTH affects two waveforms only: it sets the width of PULSE and the amount of movement of PWM.

![Waveform list](images/wave-menu.png)

**WHEELS, GLIDE and velocity**

- BEND sets the pitch wheel range, MOD the amount of vibrato from the modulation wheel.
- MODE picks the glide type, TIME its duration. AUTO only glides on tied notes; GLISSANDO moves in semitones.
- VEL TO AMP and VEL TO FILTER set how much playing harder changes the sound.

![Glide modes](images/glide-menu.png)

**MIX**

- OVERDRIVE pushes the signal into the filter.
- UNISON stacks all four voices on the same note and spreads them in stereo. The value shown is the detune amount. It works in MONO, in DUO and with the arpeggiator, but has no effect with four voices.

## FILTER / ENV

![FILTER / ENV page](images/filter.png)

**LFO**

- The top button picks the shape (list on the PLAY page); SYNC locks RATE to the tempo.
- TO FILTER and TO PITCH send the LFO to the cutoff and the pitch, in either direction.
- FADE IN brings the effect in gradually.

**FILTER**

- LP, BP or HP. CUTOFF sets the cutoff; SEPARATION spreads the two halves of the filter.
- ENVELOPE sets the filter envelope amount, in either direction. KEY TRACK follows the keyboard.

**ENVELOPES AND TRIGGERING**

- One row for volume (AMP), one for the filter (FILTER). You can also drag both at the bottom of the screen.
- When the filter SUSTAIN is at zero, its RELEASE becomes DELAY: the envelope starts after that delay.
- TRIGGER: SINGLE keeps the running envelope on tied notes; MULTI restarts it on every note.
- VOICES: MONO, DUO (one note per oscillator) or four voices.
- ARP starts the arpeggiator.

**LATCH**

- With the arpeggiator, the notes keep playing after release.
- Without it, the note is held: ideal for drones. A new key replaces it, and turning LATCH off releases it. LATCH also holds two notes in DUO and a chord with four voices.

## HARMONICS

![HARMONICS, oscillator 1](images/harmonics.png)

Pick OSC 1 or OSC 2, then draw the 24 harmonics with a finger. You hear the result when WAVE is set to HARMONICS.

- SAW, SQUARE and ORGAN are starting points. RAND randomises, CLEAR erases, COPY copies to the other oscillator. All except COPY switch the oscillator to HARMONICS.
- LEVEL and the main data wheel set the framed column. Choose it by touch or with HARMONIC.
- In bank A, the Q-Links set eight harmonics at once: the group of the chosen column.

![HARMONICS, oscillator 2](images/harmonics-osc2.png)

## PLAY

![PLAY page](images/play.png)

A larger view of the LFO, the voices, the glide and the arpeggiator.

**LFO shapes**

![LFO shapes](images/lfo-menu.png)

FILTER ENV uses the filter envelope, KEYBOARD follows the note played, RANDOM picks random values.

**Arpeggiator**

![Arpeggiator modes](images/arp-menu.png)

- RATE: speed, always locked to the tempo.
- OCTAVES: range.
- GATE: note length.
- SWING: delay of every other step.
