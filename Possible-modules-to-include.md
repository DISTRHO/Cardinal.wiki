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
| [3HR]         	     | ✔️ GPL-3.0-or-later | Various interesting delay/filter/oscillator/cv utils |
| [AetrionModular]       | ✔️ GPL-3.0-or-later | Polyphonic cv/gate recorder/sequencer |
| [AlliewayAudio_Freebies]   | ✔️ GPL-3.0-or-later | 1:1 digital recreation of Mannequins 'Cold Mac' esoteric macro-utility |
| [az]			     | ✔️ GPL-3.0-or-later | Sequencer/Arpeggiator and slime mold visualizer |
| [Atelier][]                | ✔️ GPL-3.0-or-later | Highly requested, great sounding module. A fork of Plaits/Macro Oscillator |
| [Bark][]                   | ✔️ BSD-4-Clause     | Modulators, polyphonic S&H and utils. ❌ not actually BSD-4-Clause license, but some custom 4th clause that prohibits commercial use: problematic! |
| [computerscare][]          | ✔️ BSD-3-Clause     | Eclectic set of poly sequencers and utilities |
| [Count Modula][]           | ❌ GPL-3.0-only     |A lot of great tools for building/recreating synths in virtual. |
| [dBiz][]                   | ✔️ BSD-3-Clause     | "complete" system. many VCO and VCA. "west coast"? |
| [dbRackModules] 	     | ✔️ GPL-3.0-or-later | Polyphonic oscillators, scalers, randomizers, effects etc. Too many to cover  |
| [Delexander][]             | ❌ GPL-3.0-only     | A very unique tool for FM |
| [DHE-Modules][]            | ✔️ MIT              | "complete" system. very brightly colored (needs "work" for dark-mode)  |
| [Dintree]                  | ✔️ GPL-3.0-or-later | Artwork license issues, author doesn't want others to use its artwork in any way |
| [docb]                     | ✔️ GPL-3.0-or-later | Formula Editors, sequencers and unique sound generators |
| [Formula by Frank Buss]    | ✔️ BSD-2-Clause     | Versatile tool for combining CVs using a freely editable formula |
| [FrozenWasteland][]        | ❌ GPL-3.0-only     | Excellent LFOs, and fantastic tools for microtonal music |
| [Geodesics]                | ❌ GPL-3.0-only     | Great for creating generative music |
| [H4N4 Xen Quantizer][]     | ✔️ GPL-3.0-or-later | Provides microtonal quantization via Scala import. Needs a patch for async file dialogs. |
| [Holonic Systems][]        | ✔️ CC0-1.0          | ❌ Connects to Holon.ist iOS app and communicates over OSC. Not particularly useful for Cardinal |
| [iggy.labs][]              | ✔️ GPL-3.0-or-later | Poly wavetable osc, selector and cellular automata sequencer |
| [JA][]                     | ✔️ GPL-3.0-or-later | Large collection of very small (2HP) utility modules. ❌ includes GPL-3.0-only code so possible license conflict |
| [Kautenja PotatoChips][]   | ✔️ GPL3 or later    | Exposes many classic soundchips to the modular workflow |
| [Kilpatrick-Toolbox][]     | ✔️ GPL-3.0-or-later | ❌ Midi utilities and Quadraphonic decoders. Not particularly useful for Cardinal |
| [KRTPluginA] 		     | ✔️ MIT              | Many polyphonic audio and CV manipulators/manglers |
| [LOGinstruments][]         | ✔️ BSD-3-Clause     | Cable "labeler", noise gen, unpredictable signal generator, FFT visualizer |
| [Mental] 		     | ✔️ BSD-3-Clause     | Wide selection of CV and mixer utilities |
| [MicMusic] 		     | ✔️ MIT              | Simple distortion and Adder |
| [Milkrack] 		     | ✔️ LGPL             | The really cool Milkdrop Winamp oldschool visulisation in Rack |
| [modular80][]              | ✔️ GPL-3.0-or-later | Two noise/random modules plus "official port" of MTM Radio Music sample player! |
| [Mojo][]                   | ✔️ GPL-3.0-or-later | Set of animal themed noise/oscillator/distortion modules |
| [monome] 		     | ❌ GPL-2            | PRERELEASE modules of (some of) the Eurorack modules and control hardware manufactured by Monome |
| [noobhour] 		     | ✔️ BSD-3-Clause     | Attenuators and attenuverters |
| [ODDSound MTS-ESP][]       | ✔️ 0BSD             | ❌ Modules for using microtonal tuning. Uses midi and needs a master plugin for quantization, so would need work and possibly not doable or re-implementation needed. |
| [PdArray][]                | ✔️ MIT              | While it has infinite uses, nothing beats the fun of drawing your own waveform. |
| [Plurm][]                  | ✔️ GPL-3.0-or-later | S&H and Chording sequencer |
| [QuantalAudio][]           | ✔️ GPL-3.0-or-later | VCO and daisy chainable mixer strips |
| [RCM]		 	     | ✔️ GPL-2.0-or-later | Controllers and sequencers (piano roll!) |
| [rebel-tech][]             | ✔️ GPL-2.0-or-later | New cool set of modules with matching HW counterparts |
| [RJModules][]              | ✔️ MIT              | "complete" system of quirky experimental modules and utilities |
| [RPJ]		 	     | ✔️ GPL-3.0-or-later | Polyphonic filters, oscillators and more |
| [Sckitam][]                | ❌ GPL-3.0-only     | WDelay (WaveguideDelay) is the basic building block required for waveguide sound synthesis (physical modelling) |
| [Sculpt-O-Sound]	     | ✔️ GPL-3.0-or-later | Two vocoders |
| [Sequel Sequencers][]      | ✔️ GPL-3.0-or-later |  3 row 8 or 16 step sequencer |
| [Skrylar][]                | ❌ ???              | A great turing machine (in the eurorack sense) with all of its expanders - a cornerstone of my own patching technique. |
| [SLM][]                    | ✔️ GPL-3.0-or-later | Seems like a nice modulation/morphing tool, might need work to port to v2 |
| [Squinky Labs][]           | ❌ GPL-3.0-only     | Some of the best open-source oscillators and filters |
| [Starling Via][]     	     |✔️ MIT 	           | Incredibly deep modules that sadly too few took the time to learn, as reading the manual is NOT optional, but rewards you with many possibilities |
| [Stoermelder][]            | ❌ GPL-3.0-only     | Many utilities that should have been built-in features of the rack, such as GLUE, 8Face and µMap. |
| [Surge][]                  | ✔️ GPL-3.0-or-later | It's Surge! It needs no introduction!! It's so good. |
| [SynthKit] 		     | ✔️ CC0-1.0	   | Logic utilities, clock dividers and sequencers |
| [Trowasoft] 		     | ✔️ BSD-3-Clause   | Multiwave osc module & Cool Multiscope module + SEQ  and utilities in a pack. Fonts need license info and vetting.|

# Artwork Licenses

When * is used, it is meant as wildcard of all files, with potential exceptions mentioned afterwards.

| Filename | License | Additional notes |
| - | - | - |
| Atelier/*                       | ❌ Custom           | Copyright © Pyer 2020, permission to use has been requested but not yet received |
| dBiz/DOTMATRI.TTF               | ❌ Freeware         | comes from https://dionaea.com/information/fonts.php which says the font is "freeware". This is not a valid license, it is questionable if CC-BY and freeware are even allowed to mix. Must be replaced for use in cardinal |
| dBiz/Rounded_elegance.ttf       | ???                 | Details on https://www.dafont.com/rounded-elegance.font; Seems to be a fix of 3 other fonts - "Giorgio", "Abeat By Ky" and "Ukiji"; On the [comments](https://www.dafont.com/font-comment.php?file=rounded_elegance) the author says: "I inform everyone that this source is free for any type of use, whether private, public or commercial. Make a good use."; This is not a legally valid license. We need to check the other 3 fonts it is based on. |
| Dintree/*                       | ❌ Custom           | Requires permission for use, artwork license needs complete change |
| Dintree/fixedsys.ttf            | ❌ ???              | Unlicensed font, has been solved in [Dintree-Virtual#9](https://github.com/hires/Dintree-Virtual/pull/9) |

[3HR]: https://github.com/Geekachuqt/3HR
[AetrionModular]: https://github.com/aetrion-music/aetrion-modular
[Atelier]: https://github.com/Xenakios/Atelier
[AlliewayAudio_Freebies]: https://github.com/AlliewayAudio/AlliewayAudio_Freebies
[az]: https://github.com/azrrik/az-vcv
[Bark]: https://github.com/Coirt/Bark
[computerscare]: https://github.com/freddyz/computerscare-vcv-modules
[Count Modula]: https://github.com/countmodula
[dBiz]: https://github.com/dBiz/dBiz
[dbRackModules]: https://github.com/docb/dbRackModules
[Delexander]: https://github.com/Delexander/Volume1
[DHE-Modules]: https://github.com/dhemery/DHE-Modules/
[Dintree]: https://github.com/hires/Dintree-Virtual
[docb]: https://github.com/docb
[Formula by Frank Buss]: https://github.com/FrankBuss/FrankBussRackPlugin
[FrozenWasteland]: https://github.com/almostEric/FrozenWasteland
[Geodesics]: https://github.com/MarcBoule/Geodesics
[H4N4 Xen Quantizer]: https://github.com/hannakoppelaar/h4n4-modules
[Holonic Systems]: https://github.com/hdavid/VCVRack-Holon.ist
[iggy.labs]: https://github.com/isabelgk/IggyLabsModules
[JA]: https://github.com/JohannAsbjoernson/JA
[Kautenja PotatoChips]: https://github.com/Kautenja/PotatoChips
[Kilpatrick-Toolbox]: https://github.com/kilpatrickaudio/Kilpatrick-Toolbox
[KRTPluginA]: https://github.com/jackokring/KRTPluginA
[LOGinstruments]: https://github.com/LOGUNIVPM/LOGinstruments
[Mental]: https://github.com/Strum/Strums_Mental_VCV_Modules
[MicMusic]: https://github.com/very-cool-name/MicMusic-VCV
[Milkrack]: https://github.com/korfuri/Milkrack
[modular80]: https://github.com/cschol/modular80
[Mojo]: https://github.com/tomdasilva/Mojo
[monome]: https://github.com/Dewb/monome-rack
[noobhour]: https://github.com/NicolasNeubauer/noobhour_modules
[ODDSound MTS-ESP]: https://github.com/ODDSound/MTS-ESP-VCVRack
[PdArray]: https://github.com/mgunyho/PdArray
[Plurm]: https://github.com/terrytheplatypus/Plurm
[QuantalAudio]: https://github.com/sumpygump/quantal-audio
[RCM]: https://github.com/Rcomian/rcm-modules
[rebel-tech]: https://github.com/hemmer/rebel-tech-vcv
[RJModules]: https://github.com/Miserlou/RJModules/
[RPJ]: https://github.com/kockie69/RPJ
[Sckitam]: https://github.com/philippesalembier/SckitamVCV
[Sculpt-O-Sound]: https://github.com/josbouten/Sculpt-O-Sound
[Sequel Sequencers]: https://github.com/danieldavies99/sequel
[SLM]: https://github.com/salvolm84/SLM-vcv-rack
[Skrylar]: https://github.com/Skrylar/skylights-vcv
[Squinky Labs]: https://github.com/squinkylabs/SquinkyVCV-main
[Stoermelder]: https://github.com/stoermelder/vcvrack-packone
[Starling Via]: https://github.com/starlingcode/Via-for-Rack
[Surge]: https://github.com/surge-synthesizer/surge-rack/
[SynthKit]: https://github.com/SVModular/SynthKit
[Trowasoft]: https://github.com/j4s0n-c/trowaSoft-VCV
