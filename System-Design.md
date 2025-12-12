** Timing and Tempo Control

The timing module generates the beat rhythm by taking the user-selected BPM value and converting it into clock cycles that mark the start of each beat. These timing pulses are used by every major component of the DAW to keep the audio playback, sequencer, and display fully synchronized.

** Audio Sample Storage and Playback

Each drum sound (e.g., kick, snare, hi-hat) is stored in on-chip RAM using a single HEX file that contains all sound data at four different address locations. During playback, the audio module streams the appropriate sample data by reading from the correct address range in memory. On each beat, it receives a trigger signal from the sequencer indicating whether a particular drum sound should play.

** Sequencer

The system includes an eight-step sequencer controlled by a finite state machine. Each beat in the measure stores on/off values corresponding to each drum sound. When a beat pulse arrives, the sequencer checks its stored pattern and triggers the correct audio samples to play.

** VGA Display Interface

The VGA logic draws the visual interface, including the beat indicators, selected drum tracks, and tempo information. It updates continuously using the system clock and highlights the current beat with a sweeping line that moves across the measure in sync with the selected BPM. This provides the user with a real-time visual representation of the loop.

** Top-Level Control Using an FSM

A central finite state machine manages user interaction, playback control, mode transitions, and communication between modules. It determines when the system is idle, editing drum patterns, or actively playing back the loop.

