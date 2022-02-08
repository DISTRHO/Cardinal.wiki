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
| - | - | -|
| [AS][]              | ❌ ???              | Artwork license issues, might go proprietary, does not allow use outside VCVRack |
| [Axioma][]          | ✔️ GPL-3.0-or-later | Interesting modules and just released for v2 engine |
| [Befaco][]          | ✔️ GPL-3.0-or-later | An essential set, specially the kick synth |
| [Delexander][]      | ❌ GPL-3.0-only     | A very unique tool for FM |
| [FrozenWasteland][] | ❌ GPL-3.0-only     | Excellent LFOs, and fantastic tools for microtonal music | [Kautenja][] | ✔️ GPL3 or later | Exposes many classic soundchips to the modular workflow | 
| [ML_modules][]      | ✔️ BSD 3-clause     | Many useful utilities. The trigger buffer is invaluable for live performance. |
| [MockbaModular][]   | ✔️ MIT              | Lots of good oscillators |
| [MSM][]             | ✔️ MIT              | Treasure is an amazing oscillator full of surprises | 
| [PdArray][]         | ✔️ MIT              | While it has infinite uses, nothing beats the fun of drawing your own waveform. |
| [PurrSoftware][]    | ✔️ GPL-3.0-or-later | Meander is a unique tool, letting you improvise with a strong harmonic structure. Its spartan aesthetics conceal incredidble power. [Disclosure: we have infrequent friendly e-mail conversations with Ken] |
| [Skrylar][]         | ❌ ???              | A great turing machine (in the eurorack sense) with all of its expanders - a cornerstone of my own patching technique. |
| [Squinky Labs][]    | ❌ GPL-3.0-only     | Some of the best open-source oscillators and filters |
| [Starling Via][]    | ✔️ MIT              | Incredibly deep modules that sadly too few took the time to learn, as reading the manual is NOT optional, but rewards you with many possibilities |
| [Stoermelder][]     | ❌ GPL-3.0-only     | Many utilities that should have been built-in features of the rack, such as 8Face and µMap. |
| [Surge][]           | ✔️ GPL-3.0-or-later | It's Surge! It needs no introduction!! It's so good. | 
| [Voxglitch][]       | ✔️ BSD 3-clause      | A lot of instant satisfaction sample mangling tools | 

# Artwork Licenses

When * is used, it is meant as wildcard of all files, with potential exceptions mentioned afterwards.

Note: The "final" version of Cardinal MUST NOT be released with unclear licenses!  
So all uncertainties need to be resolved ASAP.

| Filename | License | Additional notes |
| - | - | - |
| AS/*                                    | ❌ Custom           | Copyright 2017, derivative works may not use the AS logo or panel graphics including custom component graphics (knobs, switches, screws, caps, etc.). Redistribution rights requested at [AS#60](https://github.com/AScustomWorks/AS/issues/60) |
| AS/saxmono.ttf                          | ❌ Custom           | You may download this font, circulate it and use it freely. You may not alter, rename, change copyrights or modify this font in any way. |
| AS/Segment7Standard.ttf                 | ✔️ OFL-1.1-RFN      | |
| Befaco/components/*                     | ✔️ CC-BY-NC-4.0     | |
| Befaco/panels/*                         | ❌ Custom           | Copyright © [Befaco](https://www.befaco.org/), permission to use has been requested but not yet received |

# Unsorted

Unsorted list of links yet to be fully checked license-wise

- https://grough.github.io/lilac-loop-vcv/
- https://github.com/Miserlou/RJModules/
- https://github.com/8Mode/8Mode-VCV_Modules - BSD-3-Clause
- https://github.com/algoritmarte/AlgoritmarteVCVPlugin - GPL-3.0-or-later
- https://github.com/catronomix/catro-modulo - BSD-3-Clause
- https://github.com/Coirt/Bark - BSD-4-Clause
- https://github.com/freddyz/computerscare-vcv-modules - BSD-3-Clause
- https://github.com/dBiz/dBiz - BSD-3-Clause
- https://github.com/dhemery/DHE-Modules/ - MIT
- https://github.com/hires/Dintree-Virtual - GPL-3.0-or-later
- https://github.com/jensschulze/GoodSheperd - GPL-3.0-or-later
- https://gitlab.com/hampton-harmonics/hampton-harmonics-modules - MIT
- https://github.com/hdavid/VCVRack-Holon.ist - CC0-1.0
- https://github.com/isabelgk/IggyLabsModules - GPL-3.0-or-later
- https://github.com/kilpatrickaudio/Kilpatrick-Toolbox - GPL-3.0-or-later
- https://github.com/janne808/kocmoc-rack-modules/ - GPL-3.0-or-later
- https://github.com/LOGUNIVPM/LOGinstruments - BSD-3-Clause
- https://github.com/martin-lueders/ML_modules - BSD-3-Clause
- https://github.com/MockbaTheBorg/MockbaModular - MIT
- https://github.com/cschol/modular80 - GPL-3.0-or-later
- https://github.com/tomdasilva/Mojo - GPL-3.0-or-later
- https://github.com/netboy3/MSM-vcvrack-plugin - MIT
- https://github.com/ODDSound/MTS-ESP-VCVRack - 0BSD
- https://github.com/RareBreeds/Orbits - GPL-3.0-or-later
- https://github.com/terrytheplatypus/Plurm - GPL-3.0-or-later
- https://github.com/knchaffin/Meander - GPL-3.0-or-later
- https://github.com/sumpygump/quantal-audio - GPL-3.0-or-later
- https://github.com/danieldavies99/sequel - GPL-3.0-or-later
- https://github.com/aptrn/stocaudio-modules - GPL-3.0-or-later
- https://gitlab.com/unlessgames/unless_modules - GPL-3.0-or-later
- https://github.com/hemmer/rebel-tech-vcv (repo has been made private, will be cool once it goes live again)

[Autinn]: https://github.com/NikolaiVChr/Autinn
[AS]: https://github.com/AScustomWorks/AS
[Axioma]: https://github.com/kauewerner/Axioma
[Befaco]: https://github.com/VCVRack/Befaco
[Delexander]: https://github.com/Delexander/Volume1
[FrozenWasteland]: https://github.com/almostEric/FrozenWasteland
[Kautenja]: https://github.com/Kautenja/PotatoChips
[ML_modules]: https://github.com/martin-lueders/ML_modules
[MockbaModular]: https://github.com/MockbaTheBorg/MockbaModular
[MSM]: https://github.com/netboy3/MSM-vcvrack-plugin
[NYSTHI]: https://github.com/nysthi/nysthi
[PdArray]: https://github.com/mgunyho/PdArray
[PurrSoftware]: https://github.com/knchaffin/Meander
[Skrylar]: https://github.com/Skrylar/skylights-vcv
[Squinky Labs]: https://github.com/squinkylabs/SquinkyVCV
[Starling Via]: https://github.com/starlingcode/Via-for-Rack
[Stoermelder]: https://github.com/stoermelder/vcvrack-packone
[Surge]: https://github.com/surge-synthesizer/surge-rack/
[Voxglitch]: https://github.com/clone45/voxglitch
