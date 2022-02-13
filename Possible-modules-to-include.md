For adding new modules, some restrictions apply:
1. code license must be `GPL-3.0-or-later` compatible (this means `GPL-3.0-only` is not allowed)
2. artwork must allow redistribution
3. licenses must use SPDX symbols when possible
4. when a license is uncertain, use ???
5. everything must be in alphabetical order
6. once a plugin is checked and added to cardinal, it gets removed from the list

# Code Licenses

First, let's filter by code license.
We can mention non-compatible plugins here as a way to know when something is good but incompatible.
Maybe at some point the authors change this, who knows.

| Plugin | License | One good reason to include it |
| - | - | - |
| [AS][]                    | ❌ ???              | Artwork license issues, might go proprietary, does not allow use outside VCVRack |
| [Atelier][]               | ✔️ GPL-3.0-or-later | Highly requested, great sounding module. A fork of Plaits/Macro Oscillator |
| [Axioma][]                | ✔️ GPL-3.0-or-later | Interesting modules and just released for v2 engine |
| [Befaco][]                | ✔️ GPL-3.0-or-later | An essential set, specially the kick synth |
| [Delexander][]            | ❌ GPL-3.0-only     | A very unique tool for FM |
| [FrozenWasteland][]       | ❌ GPL-3.0-only     | Excellent LFOs, and fantastic tools for microtonal music |
| [Kautenja][]              | ✔️ GPL3 or later    | Exposes many classic soundchips to the modular workflow |
| [Fundamental][]           | ✔️ GPL-3.0-or-later | We all know this one :) |
| [ML_modules][]            | ✔️ BSD 3-clause     | Many useful utilities. The trigger buffer is invaluable for live performance. Also recommended by Paul Davis |
| [MockbaModular][]         | ✔️ MIT              | Lots of good oscillators, also recommended by Paul Davis |
| [MSM][]                   | ✔️ MIT              | Treasure is an amazing oscillator full of surprises |
| [PdArray][]               | ✔️ MIT              | While it has infinite uses, nothing beats the fun of drawing your own waveform. |
| [PurrSoftware][]          | ✔️ GPL-3.0-or-later | Meander is a unique tool, letting you improvise with a strong harmonic structure. Its spartan aesthetics conceal incredidble power. [Disclosure: we have infrequent friendly e-mail conversations with Ken] |
| [Skrylar][]               | ❌ ???              | A great turing machine (in the eurorack sense) with all of its expanders - a cornerstone of my own patching technique. |
| [Squinky Labs][]          | ❌ GPL-3.0-only     | Some of the best open-source oscillators and filters |
| [Starling Via][]          | ✔️ MIT              | Incredibly deep modules that sadly too few took the time to learn, as reading the manual is NOT optional, but rewards you with many possibilities |
| [Stoermelder][]           | ❌ GPL-3.0-only     | Many utilities that should have been built-in features of the rack, such as 8Face and µMap. |
| [Surge][]                 | ✔️ GPL-3.0-or-later | It's Surge! It needs no introduction!! It's so good. |
| [Voxglitch][]             | ✔️ BSD 3-clause     | A lot of instant satisfaction sample mangling tools |

# Artwork Licenses

When * is used, it is meant as wildcard of all files, with potential exceptions mentioned afterwards.

| Filename | License | Additional notes |
| - | - | - |
| AS/*                    | ❌ Custom           | Copyright 2017, derivative works may not use the AS logo or panel graphics including custom component graphics (knobs, switches, screws, caps, etc.). Redistribution rights requested at [AS#60](https://github.com/AScustomWorks/AS/issues/60) |
| AS/saxmono.ttf          | ❌ Custom           | You may download this font, circulate it and use it freely. You may not alter, rename, change copyrights or modify this font in any way. |
| AS/Segment7Standard.ttf | ✔️ OFL-1.1-RFN      | |
| Atelier/*               | ❌ Custom           | Copyright © Pyer 2020, permission to use has been requested but not yet received |
| Befaco/components/*     | ✔️ CC-BY-NC-4.0     | |
| Befaco/panels/*         | ❌ Custom           | Copyright © [Befaco](https://www.befaco.org/), permission to use has been requested but not yet received |
| Fundamental/*           | ❌ CC-BY-NC-ND-4.0  | CC-ND without permission for runtime dark mode, panels need to be redone |

# Unsorted

Unsorted list of links yet to be fully checked license-wise
| Plugin | License |  One good reason to include it |
| - | - | - |
| [8Mode][]                  | ✔️ BSD-3-Clause     | Texas Instruments SN76477 emulator |
| [Aaron Static][]           | ✔️ MIT              | Chord and quantization plugins |
| [AlgoritmArte][]           | ✔️ GPL-3.0-or-later | Trigger and sequence generators. Cellular automata |
| [Bark][]                   | ✔️ BSD-4-Clause     | Modulators, polyphonic S&H and utils |
| [CatroModulo][]            | ✔️ BSD-3-Clause     | Multi lfo/atten/clock/sequencing/logic modules |
| [computerscare][]          | ✔️ BSD-3-Clause     | Eclectic set of poly sequencers and utilities |
| [dBiz][]                   | ✔️ BSD-3-Clause     | "complete" system. many VCO and VCA. "west coast"? |
| [DHE-Modules][]            | ✔️ MIT              | "complete" system. very brightly colored (needs "work" for dark-mode)  |
| [Dintree][]                | ✔️ GPL-3.0-or-later | Many CV-utilities |
| [GoodSheperd][]            | ✔️ GPL-3.0-or-later | Performance utilities, gates sequencers, triggers |
| [HamptonHarmonics][]       | ✔️ MIT              | Poly arpeggiator and sequencer |
| [hemmer/rebel-tech][]      |    ???              | (repo has been made private, will be cool once it goes live again) |
| [Holonic Systems][]        | ✔️ CC0-1.0          | ❌ Connects to Holon.ist iOS app and communicates over OSC. Not particularly useful for Cardinal |
| [iggy.labs][]              | ✔️ GPL-3.0-or-later | Poly wavetable osc, selector and cellular automata sequencer |
| [Kilpatrick-Toolbox][]     | ✔️ GPL-3.0-or-later | ❌ Midi utilities and Quadraphonic decoders. Not particularly useful for Cardinal |
| [kocmoc][]                 | ✔️ GPL-3.0-or-later | Effects and polyphonic filters|
| [LilacLoop][]              | ✔️ GPL-3.0-or-later | Stereo multi-track live looper |
| [LOGinstruments][]         | ✔️ BSD-3-Clause     | Cable "labeler", noise gen, unpredictable signal generator, FFT visualizer |
| [ML Modules][]             | ✔️ BSD-3-Clause     | Many types of multi switches, logic, clock and cv utilities |
| [modular80][]              | ✔️ GPL-3.0-or-later | Two noise/random modules plus "official port" of MTM Radio Music sample player! |
| [Mojo][]                   | ✔️ GPL-3.0-or-later | Set of animal themed noise/oscillator/distortion modules |
| [MSM][]                    | ✔️ MIT              | Many advanced variations of typical modules such as oscillators, lfo's and effects |
| [ODDSound MTS-ESP][]       | ✔️ 0BSD             | ❌ Modules for using microtonal quantization. Uses midi, so would need work and possibly not doable or re-implementation needed. |
| [Orbits][]                 | ✔️ GPL-3.0-or-later | Euclidian and Polyphonic Rhythm generators. Built in Dark Mode! |
| [Path Set][]               | ✔️ GPL-3.0-or-later | Random vclfo, tape delay, delayed shift register |
| [Plurm][]                  | ✔️ GPL-3.0-or-later | S&H and Chording sequencer |
| [PS-PurrSoftware][]        | ✔️ GPL-3.0-or-later | Big self-contained quantization and sequencing module for harmonic progressions |
| [QuantalAudio][]           | ✔️ GPL-3.0-or-later | VCO and daisy chainable mixer strips |
| [RJModules][]              | ✔️ MIT              | "complete" system of quirky experimental modules and utilities |
| [Sequel Sequencers][]      | ✔️ GPL-3.0-or-later |  3 row 8 or 16 step sequencer |
| [stocaudio][]              | ✔️ GPL-3.0-or-later | Poly versions of MTM Turing machine, VCV Pundamental Delay and a poly stereo spreader |
| [Substation Open Source][] | ✔️ BSD-3-Clause     | Substation "complete" system Open Source release  |
| [unless modules][]         | ✔️ GPL-3.0-or-later | Generative, game-inspired, sequencing/modulation modules |


[Autinn]: https://github.com/NikolaiVChr/Autinn
[AS]: https://github.com/AScustomWorks/AS
[Axioma]: https://github.com/kauewerner/Axioma
[Befaco]: https://github.com/VCVRack/Befaco
[Delexander]: https://github.com/Delexander/Volume1
[FrozenWasteland]: https://github.com/almostEric/FrozenWasteland
[Fundamental]: https://github.com/VCVRack/Fundamental
[Kautenja]: https://github.com/Kautenja/PotatoChips
[ML_modules]: https://github.com/martin-lueders/ML_modules
[MockbaModular]: https://github.com/MockbaTheBorg/MockbaModular
[MSM]: https://github.com/netboy3/MSM-vcvrack-plugin
[PdArray]: https://github.com/mgunyho/PdArray
[PurrSoftware]: https://github.com/knchaffin/Meander
[Skrylar]: https://github.com/Skrylar/skylights-vcv
[Squinky Labs]: https://github.com/squinkylabs/SquinkyVCV
[Starling Via]: https://github.com/starlingcode/Via-for-Rack
[Stoermelder]: https://github.com/stoermelder/vcvrack-packone
[Surge]: https://github.com/surge-synthesizer/surge-rack/
[Voxglitch]: https://github.com/clone45/voxglitch

[8Mode]: https://github.com/8Mode/8Mode-VCV_Modules
[Aaron Static]: https://github.com/aaronstatic/AaronStatic_modules
[AlgoritmArte]: https://github.com/algoritmarte/AlgoritmarteVCVPlugin
[Atelier]: https://github.com/Xenakios/Atelier
[Bark]: https://github.com/Coirt/Bark
[CatroModulo]: https://github.com/catronomix/catro-modulo
[computerscare]: https://github.com/freddyz/computerscare-vcv-modules
[dBiz]: https://github.com/dBiz/dBiz
[DHE-Modules]: https://github.com/dhemery/DHE-Modules/
[Dintree]: https://github.com/hires/Dintree-Virtual
[GoodSheperd]: https://github.com/jensschulze/GoodSheperd
[HamptonHarmonics]: https://gitlab.com/hampton-harmonics/hampton-harmonics-modules
[hemmer/rebel-tech]: https://github.com/hemmer/rebel-tech-vcv
[Holonic Systems]: https://github.com/hdavid/VCVRack-Holon.ist
[iggy.labs]: https://github.com/isabelgk/IggyLabsModules
[Kilpatrick-Toolbox]: https://github.com/kilpatrickaudio/Kilpatrick-Toolbox
[kocmoc]: https://github.com/janne808/kocmoc-rack-modules/
[LilacLoop]: https://github.com/grough/lilac-loop-vcv
[LOGinstruments]: https://github.com/LOGUNIVPM/LOGinstruments
[ML Modules]: https://github.com/martin-lueders/ML_modules
[modular80]: https://github.com/cschol/modular80
[Mojo]: https://github.com/tomdasilva/Mojo
[MSM]: https://github.com/netboy3/MSM-vcvrack-plugin
[ODDSound MTS-ESP]: https://github.com/ODDSound/MTS-ESP-VCVRack
[Orbits]: https://github.com/RareBreeds/Orbits
[Path Set]: https://github.com/patheros/PathSetModules
[Plurm]: https://github.com/terrytheplatypus/Plurm
[PS-PurrSoftware]: https://github.com/knchaffin/Meander
[QuantalAudio]: https://github.com/sumpygump/quantal-audio
[RJModules]: https://github.com/Miserlou/RJModules/
[Sequel Sequencers]: https://github.com/danieldavies99/sequel
[stocaudio]: https://github.com/aptrn/stocaudio-modules
[Substation Open Source]: https://gitlab.com/slimechild/substation-opensource
[unless modules]: https://gitlab.com/unlessgames/unless_modules
