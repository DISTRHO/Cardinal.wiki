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
| [3HR]                       | ✔️ GPL-3.0-or-later | Various interesting delay/filter/oscillator/cv utils |
| [4ms]                       | ✔️ GPL-3.0-or-later | Ports of the 4ms eurorack modules. Includes the MetaModule hub module. Requires C++20 (not currently possible) |
| [AetrionModular]            | ✔️ GPL-3.0-or-later | Polyphonic cv/gate recorder/sequencer |
| [Agave]                     | ✔️ CC0-1.0          | Filters and noise generator |
| [Ahornberg]                 | ✔️ GPL-3.0-or-later | Various utilities. *Equal Division* is useful for playing microtonal EDO scales |
| [Airwindows Suite for Rack] | ✔️ MIT              | All the 300+ Airwindows effects imported to VCV Rack as a single module. Numerous workhorses and specialty plugins alike.  |
| [Alikins]                   | ✔️ GPL-3.0-or-later | Handy CV utilities |
| [AlliewayAudio_Freebies]    | ✔️ GPL-3.0-or-later | 1:1 digital recreation of Mannequins 'Cold Mac' esoteric macro-utility |
| [alto777_LFSR]              | ✔️ BSD-3-Clause     | Mostly sequencers (Rack 1) |
| [AlteredStateMachines]      | ✔️ GPL-3.0-or-later | VCV ports of hardware modules |
| [Amenator]                  | ❌ GPL-3.0-only |  The Amenator VCV Rack plugin can be used to output an unlimited amount of variations of the Amen breakbeat.|
| [aridacity]                 | ✔️ BSD-3-Clause     | Clock Divider, Bit Crusher and Clip Limiter |
| [AuraAudio]                 | ✔️ MIT              | Visualizer |
| [az]                        | ✔️ GPL-3.0-or-later | Sequencer/Arpeggiator and slime mold visualizer |
| [Atelier]                   | ✔️ GPL-3.0-or-later | Highly requested, great sounding module. A fork of Plaits/Macro Oscillator |
| [Bark]                      | ❌ Custom-non-FOSS  | Modulators, polyphonic S&H and utils. ❌ not actually BSD-4-Clause license, but some custom 4th clause that prohibits commercial use: problematic! |
| [BlackNoiseModular]         | ✔️ GPL-3.0-or-later | Hardware clones. Modulation/CV. Polyphonic |
| [BGal256]                   | ✔️ GPL-3.0-or-later | Real time audio playback and recorder module with playback manipulation capabilities and two odd sequencers |
| [captvolt]                  | ✔️ GPL-3.0-or-later | Raw SID 6581/8580 chip emulation using ReSID engine. Problem: ReSID doesn't specify `-or-later`, so not a valid license? |
| [CatroBlanco]               | ✔️ BSD-3-Clause     | 7 blank panels that react to CV input |
| [Cella]                     | ✔️ GPL-3.0-or-later | Resonators, filter and bytebeat evaluator |
| [ChordController]           | ✔️ MIT              | Builds control voltages for a chord of up to six notes from one CV input (Rack 1) |
| [Coffee]                    | ✔️ GPL-3.0-or-later | Sequencers and utilities, some polyphonic |
| [Comfortzone]               | ✔️ GPL-3.0-or-later | Mainly a variety of oscillators, wavetable and granural sounds |
| [Count Modula]              | ❌ GPL-3.0-only     | A lot of great tools for building/recreating synths in virtual. |
| [cvly]                      | ✔️ GPL-3.0-or-later | Mostly polyphonic utilities. |
| [CYC]                       | ✔️ MIT              | Karplus-strong in a single module |
| [dbRackFormulaOne]          | ✔️ GPL-3.0-or-later | A script/formula evaluation module |
| [dbRackModules]             | ✔️ GPL-3.0-or-later | Polyphonic oscillators, scalers, randomizers, effects etc. Too many to cover. And all-pass filters! |
| [dbRackSequencer]           | ✔️ GPL-3.0-or-later | A collection of sequencers |
| [Delexander]                | ❌ GPL-3.0-only     | A very unique tool for FM |
| [Digital-Apothecary]        | ✔️ GPL-3.0-or-later | An assortment of somewhat (mostly) unconventional modules with a unique theme - still working on dark theme|
| [Dintree]                   | ✔️ GPL-3.0-or-later | Artwork license issues, author doesn't want others to use its artwork in any way |
| [Edge]                      | ✔️ GPL-3.0-or-later | Oscillator, wavetable crusher and haas effect panner |
| [Eightfold]                 | ✔️ GPL-3.0-or-later | Has an eight-voice algorithmic sequence generator |
| [Formula by Frank Buss]     | ✔️ BSD-2-Clause     | Versatile tool for combining CVs using a freely editable formula |
| [FrozenWasteland]           | ❌ GPL-3.0-only     | Excellent LFOs, and fantastic tools for microtonal music |
| [fv1-emu]                   | ✔️ GPL-3.0-or-later | Spin Semi FV-1 DSP chip emulator |
| [Geodesics]                 | ❌ GPL-3.0-only     | Great for creating generative music |
| [Holonic Systems]           | ✔️ CC0-1.0          | Contains Dumbwaiter, "an addressable 8 step sequencer and switch." ❌ Note: Connects to Holon.ist iOS app and communicates over OSC. Not particularly useful for Cardinal. |
| [ILovePerlin]               | ✔️ MIT              | adaption of NauModular Perin Noise module |
| [InfrasonicAudio]                | ✔️ GPL-3.0-or-later | Warp Core - Dual-algorithm phase distortion and phase modulation oscillator |
| [iggy.labs]                 | ✔️ GPL-3.0-or-later | Poly wavetable osc, selector and cellular automata sequencer |
| [JA]                        | ✔️ GPL-3.0-or-later | Large collection of very small (2HP) utility modules. ❌ includes GPL-3.0-only code so possible license conflict |
| [JLmod]                     | ✔️ GPL-3.0-or-later | Sequencer, poly "key split" and VCO |
| [KarateSnoopy]              | ✔️ MIT              | 2D grid sequencer  |
| [Kautenja PotatoChips]      | ✔️ GPL-3.0-or-later | Exposes many classic soundchips to the modular workflow |
| [KautenjaDSP-RackNES]       | ✔️ GPL-3.0-or-later | NES emulator with CV |
| [Kilpatrick-Toolbox]        | ✔️ GPL-3.0-or-later | Midi utilities and Quadraphonic decoders. Useful tool for making matrix enabled Quadraphonic and decoding vinyl Off a turntable in Real time | *request*
| [KoralFX]                   | ✔️ BSD-3-Clause     | Some utilities: clock/mixer/quantizer/preset-knobs/sequencer |
| [Kosmodules-Free]           | ✔️ Apache-2.0       | Offset Scale Fold (Rack 1) |
| [KRTPluginA]                | ✔️ MIT              | Many polyphonic audio and CV manipulators/manglers |
| [LOGinstruments]            | ✔️ BSD-3-Clause     | Cable "labeler", noise gen, unpredictable signal generator, FFT visualizer |
| [Mantra]                    | ✔️ GPL-3.0-or-later | Utilities and blanks (Rack 1) |
| [Mental]                    | ✔️ BSD-3-Clause     | Wide selection of CV and mixer utilities |
| [MicMusic]                  | ✔️ MIT              | Simple distortion and Adder |
| [Milkrack]                  | ✔️ LGPL             | The really cool Milkdrop Winamp oldschool visulisation in Rack |
| [moDllz]                    | ✔️ GPL-3.0-or-later | Polyphonic MIDI to CV with MPE mode |
| [modular80]                 | ✔️ GPL-3.0-or-later | Two noise/random modules plus "official port" of MTM Radio Music sample player! |
| [Moffenzeef]                | ✔️ GPL-3.0-or-later | Virtual implementations of Moffenzeef hardware modules |
| [Mojo]                      | ✔️ CC0-1.0          | Set of animal themed noise/oscillator/distortion modules |
| [monome]                    | ❌ GPL-2            | PRERELEASE modules of (some of) the Eurorack modules and control hardware manufactured by Monome |
| [MyLittleTools]             | ✔️ MIT              | Modifies favorites and tag browser/handling? (Rack 1) |
| [NocturnalEncoder]          | ✔️ BSD-3-Clause     | Decoders physical audio interfaces, like Expert Sleepers? |
| [noobhour]                  | ✔️ BSD-3-Clause     | Attenuators and attenuverters |
| [NoraCodes]                 | ✔️ ISC              | 555 like oscillators (Rack 1) |
| [NullPath]                  | ✔️ GPL-3.0-or-later | Small set of interesting modules with an emphasis on randomness |
| [ODDSound MTS-ESP]          | ✔️ 0BSD             | ❌ Modules for using microtonal tuning. Uses midi and needs a master plugin for quantization, so would need work and possibly not doable or re-implementation needed. |
| [Ohmer]                     | ✔️ BSD-3-Clause     | Clock generators/modulators, poly utilities, blanks |
| [OptikEcho]                 | ✔️ GPL-3.0-or-later | Emulates a polyphonic piano |
| [PatchableDevices]          | ✔️ GPL-3.0-or-later | Modules focused on "Patch Programmability" that changes behavior by self-patching |
| [pfzzz]                     | ✔️ GPL-3.0-or-later | Function generator (Rack 1) |
| [Plurm]                     | ✔️ GPL-3.0-or-later | S&H and Chording sequencer |
| [PostHuman]                 | ✔️ MIT              | 6-op polyphonic FM oscillator |
| [QuantalAudio]              | ✔️ GPL-3.0-or-later | VCO and daisy chainable mixer strips |
| [Questionable Modules]      | ✔️ GPL-3.0-or-later | Quirky utilities, sequencer and oscillator |
| [ReTunesFree]               | ✔️ GPL-3.0-or-later | Clock splitter, counters and patterns for four beats per bar (Rack 1) |
| [RJModules]                 | ✔️ MIT              | "complete" system of quirky experimental modules and utilities |
| [RPJ]                       | ✔️ GPL-3.0-or-later | Polyphonic filters (_Milkdrop visualiser with CV ins_ ****), oscillators and more |
| [RPJ Visualizer]            | ✔️ GPL-3.0-or-later | Psycho visualizer, shown in a separate display. Based on ProjectM, this module uses MilkDrop/Winamp presets. Very essential and an important legendary gfx legacy that should be preserved. As I see you have already experience with projectM, so you will like it! |
| [Sculpt-O-Sound]            | ✔️ GPL-3.0-or-later | Two vocoders |
| [Seaside]                   | ✔️ MIT              | Physical modeling of some indian instruments |
| [Sequel Sequencers]         | ✔️ GPL-3.0-or-later | 3 row 8 or 16 step sequencer |
| [Sha#Bang! Modules]         | ❌ GPL-3.0-only     | Nice collection of modules, including quantized probabilistic sequencers, percussion, LFO, etc |
| [SignalFlux]                | ✔️ GPL-3.0-or-later | Simple utilities |
| [Sickozell]                 | ✔️ GPL-3.0-or-later | Great loopers, sampler, player, drums, ... |
| [Skrylar]                   | ❌ ???              | A great turing machine (in the eurorack sense) with all of its expanders - a cornerstone of my own patching technique. |
| [SLM]                       | ✔️ GPL-3.0-or-later | Seems like a nice modulation/morphing tool, might need work to port to v2 |
| [Sparkette]                 | ✔️ GPL-3.0-or-later | Great RGB Matrix for visuals and other cool stuffs like Notes classifier |
| [Squinky Labs]              | ❌ GPL-3.0-only     | Some of the best open-source oscillators and filters |
| [Stalys]                    | ✔️ GPL-3.0-or-later | Mostly utilities based around logic and waveshaping |
| [StochasticTelegraph]       | ✔️ GPL-3.0-or-later | Modules with an emphasis on generative and self-regulating structure. Procedural programming module BASICally is very neat! |
| [StochKit]                  | ✔️ GPL-3.0-or-later | Granular VCOs and a kind of delay |
| [StudioSixPlusOne]          | ✔️ GPL-3.0-or-later | Mostly polyphonic utilities, filters and sequencers |
| [SynthKit]                  | ✔️ CC0-1.0          | Logic utilities, clock dividers and sequencers |
| [Submit]                    | ✔️ GPL-3.0-or-later | 22 modules designed for sound design, rhythm and live performance |
| [T's Musical Tools]         | ✔️ GPL-3.0-or-later | Contains a calendar module that generates signals based on date/time, plus utilities for working with polyphonic signals |
| [TercerBrazo]               | ✔️ GPL-3.0-or-later | Sega Genesis chip based synth (Rack 1) |
| [TriggerFish-Elements]      | ✔️ BSD-3-Clause     | Noise and oscillators |
| [Trowasoft]                 | ✔️ BSD-3-Clause     | Multiwave osc module & Cool Multiscope module + SEQ  and utilities in a pack. Fonts need license info and vetting.|
| [Truly]                     | ✔️ BSD-3-Clause     | Buttons |
| [Twin Slide]                | ✔️ GPL-3.0-or-later | Dual 303 bass modules based on Open303 |
| [vanTies]                   | ✔️ GPL-3.0-or-later | Eratosthenean additive oscillator, spectrum generator and Rational function oscillator |
| [VCV-Recorder]              | ✔️ GPL-3.0-or-later | Records stereo audio and video to a file |
| [VectorModular]             | ✔️ GPL-3.0-or-later | baseOsc (Braids-derived oscillator), baseTrigs (clock/divider trigger generator), 3i/9o (normalled signal multiple), soloMixer (3-channel CV/audio mixer with solo buttons) |
| [Vostok]                    | ✔️ GPL-3.0-or-later | Ports of the [Vostok Instruments](https://www.vostokinstruments.com/) modules to Rack.  |
| [WeldSplatter]              | ✔️ GPL-3.0-or-later | plugin focusing on 12-tone music |
| [wildergarden]              | ✔️ GPL-3.0-or-later | Unique sequencer using Pascal's triangle |
| [wiqid-anomalies]           | ✔️ GPL-3.0-or-later | Collection of chaotic attractor LFOs, utilities and Oscilloscope |

# Artwork Licenses

When * is used, it is meant as wildcard of all files, with potential exceptions mentioned afterwards.

| Filename | License | Additional notes |
| - | - | - |
| Atelier/*                       | ❌ Custom           | Copyright © Pyer 2020, permission to use has been requested but not yet received |
| Dintree/*                       | ❌ Custom           | Requires permission for use, artwork license needs complete change |
| Dintree/fixedsys.ttf            | ❌ ???              | Unlicensed font, has been solved in [Dintree-Virtual#9](https://github.com/hires/Dintree-Virtual/pull/9) |

[3HR]: https://github.com/Geekachuqt/3HR
[4ms]: https://github.com/4ms/4ms-vcv
[AetrionModular]: https://github.com/aetrion-music/aetrion-modular
[Agave]: https://github.com/jatinchowdhury18/Agave
[Ahornberg]: https://github.com/Ahornberg/Ahornberg-VCV-Modules
[Airwindows Suite for Rack]: https://github.com/baconpaul/airwin2rack
[Atelier]: https://github.com/Xenakios/Atelier
[Alikins]: https://github.com/alikins/Alikins-rack-plugins
[AlliewayAudio_Freebies]: https://github.com/AlliewayAudio/AlliewayAudio_Freebies
[AlteredStateMachines]: https://codeberg.org/alteredstatemachines/alteredstatemachines-vcv
[alto777_LFSR]: https://github.com/alto777/LFSR
[Amenator]: https://github.com/Genoil/amenland
[aridacity]: https://github.com/cubeleco/aridacityVCV
[AuraAudio]: https://github.com/emurray2/auraaudio-vcv-rack
[az]: https://github.com/azrrik/az-vcv
[Bark]: https://github.com/Coirt/Bark
[BlackNoiseModular]: https://github.com/BlackNoiseModular/VCV
[BGal256]: https://github.com/Shtrompel/BGal256
[captvolt]: https://github.com/cnvogelg/captvolt-vcv
[CatroBlanco]: https://github.com/catronomix/catro-blanco
[Cella]: https://github.com/victorkashirin/CellaVCV
[ChordController]: https://github.com/wilsontr/ChordController
[Coffee]: https://github.com/CoffeeVCV/CoffeeVCV/
[Comfortzone]: https://github.com/hampa/comfortzone
[Count Modula]: https://github.com/countmodula
[cvly]: https://github.com/Lyqst/cvly-modules
[CYC]: https://github.com/mrletourneau/strong_kar
[dbRackFormulaOne]: https://github.com/docb/dbRackFormulaOne
[dbRackModules]: https://github.com/docb/dbRackModules
[dbRackSequencer]: https://github.com/docb/dbRackSequencer
[Delexander]: https://github.com/Delexander/Volume1
[Digital-Apothecary]: https://github.com/evanedwardsgit/Digital-Apothecary
[Dintree]: https://github.com/hires/Dintree-Virtual
[Edge]: https://github.com/Edge-Modules/Edge
[Eightfold]: https://github.com/scanner-darkly/eightfold
[Formula by Frank Buss]: https://github.com/FrankBuss/FrankBussRackPlugin
[FrozenWasteland]: https://github.com/almostEric/FrozenWasteland
[fv1-emu]: https://github.com/eh2k/vcvrack-fv1-emu
[Geodesics]: https://github.com/MarcBoule/Geodesics
[Holonic Systems]: https://github.com/hdavid/VCVRack-Holon.ist
[InfrasonicAudio]: https://github.com/infrasonicaudio/Infrasonic-VCV
[ILovePerlin]: https://github.com/digitalhappens/ILovePerlin
[iggy.labs]: https://github.com/isabelgk/IggyLabsModules
[JA]: https://github.com/JohannAsbjoernson/JA
[JLmod]: https://github.com/JoakimLindbom/JLmod
[KarateSnoopy]: https://github.com/KarateSnoopy/vcv-karatesnoopy
[Kautenja PotatoChips]: https://github.com/Kautenja/PotatoChips
[KautenjaDSP-RackNES]: https://github.com/Kautenja/RackNES
[Kilpatrick-Toolbox]: https://github.com/kilpatrickaudio/Kilpatrick-Toolbox
[KoralFX]: https://github.com/koralfx/Koralfx-Modules
[Kosmodules-Free]: https://github.com/calvinkosmatka/Kosmodules-Free
[KRTPluginA]: https://github.com/jackokring/KRTPluginA
[LOGinstruments]: https://github.com/LOGUNIVPM/LOGinstruments
[Mantra]: https://github.com/giogramegna/mantra-master
[Mental]: https://github.com/Strum/Strums_Mental_VCV_Modules
[MicMusic]: https://github.com/very-cool-name/MicMusic-VCV
[Milkrack]: https://github.com/korfuri/Milkrack
[moDllz]: https://github.com/dllmusic/moDllz
[modular80]: https://github.com/cschol/modular80
[Moffenzeef]: https://github.com/moffenzeefmodular/Moffenzeef-VCV
[Mojo]: https://github.com/tomdasilva/Mojo
[monome]: https://github.com/Dewb/monome-rack
[MyLittleTools]: https://github.com/digitalhappens/MyLittleTools
[NocturnalEncoder]: https://github.com/djpeterso23662/NocturnalEncoder
[noobhour]: https://github.com/NicolasNeubauer/noobhour_modules
[NoraCodes]: https://github.com/NoraCodes/fives
[NullPath]: https://github.com/alefnull/NullPath
[ODDSound MTS-ESP]: https://github.com/ODDSound/MTS-ESP-VCVRack
[Ohmer]: https://github.com/DomiKamu/Ohmer
[OptikEcho]: https://github.com/gregh3285/OptikEcho
[PatchableDevices]: https://github.com/nullJaX/vcvrack-patchable-devices
[pfzzz]: https://github.com/pfzzz/rack-plugin
[Plurm]: https://github.com/terrytheplatypus/Plurm
[PostHuman]: https://github.com/rsmh9628/spider
[QuantalAudio]: https://github.com/sumpygump/quantal-audio
[Questionable Modules]: https://github.com/isivisi/questionablemodules
[ReTunesFree]: https://github.com/DominoMarama/ReTunesFree
[RCM]: https://github.com/Rcomian/rcm-modules
[RJModules]: https://github.com/Miserlou/RJModules/
[RPJ]: https://github.com/kockie69/RPJ
[RPJ Visualizer]: https://github.com/kockie69/Visualizer
[Sapphire]: https://github.com/cosinekitty/sapphire
[Sckitam]: https://github.com/philippesalembier/SckitamVCV
[Sculpt-O-Sound]: https://github.com/josbouten/Sculpt-O-Sound
[Seaside]: https://github.com/abluenautilus/SeasideModularVCV
[Sequel Sequencers]: https://github.com/danieldavies99/sequel
[Sha#Bang! Modules]: https://github.com/jeremymuller/Sha-Bang-Modules
[Sickozell]: https://github.com/sickozell/SickoCV
[SignalFlux]: https://github.com/signal-flux/Signal-Flux-VCV-Rack-Modules
[SLM]: https://github.com/salvolm84/SLM-vcv-rack
[Skrylar]: https://github.com/Skrylar/skylights-vcv
[Sparkette]: https://github.com/flarn2006/SparketteVCV
[Squinky Labs]: https://github.com/squinkylabs/SquinkyVCV-main
[Stalys]: https://github.com/denischevalier/StalysVCVPlugin
[StochasticTelegraph]: https://github.com/mahlenmorris/VCVRack
[StochKit]: https://github.com/smbddha/sb-StochKit
[StudioSixPlusOne]: https://github.com/StudioSixPlusOne/rack-modules
[SynthKit]: https://github.com/SVModular/SynthKit
[Submit]: https://github.com/submitaudio/submit-vcv-modules
[T's Musical Tools]: https://github.com/Jadael/TMT
[TercerBrazo]: https://github.com/diegodorado/TercerBrazo
[TriggerFish-Elements]: https://github.com/JTriggerFish/TriggerFish-VCV
[Trowasoft]: https://github.com/j4s0n-c/trowaSoft-VCV
[Truly]: https://github.com/travisat/Truly
[Twin Slide]: https://github.com/Eurikon/Twin-Slide/
[vanTies]: https://github.com/matthiassars/vanTies
[VCV-Recorder]: https://github.com/VCVRack/VCV-Recorder
[VectorModular]: https://github.com/vectormodular/VectorModular
[Vostok]: https://github.com/Vostok-Instruments/Vostok_VCVRack
[WeldSplatter]: https://github.com/pknodle/WeldSplatter
[wildergarden]: https://github.com/ArdenButterfield/wildergarden-vcv
[wiqid-anomalies]: https://github.com/wiqid/anomalies
