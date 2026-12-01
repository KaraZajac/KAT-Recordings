# KAT Recordings

The recording library of [KAT](https://github.com/KaraZajac/KAT), the Keyfob Analysis Toolkit: recordings
of real car remotes and gate remotes, sent in by testers and collected from public sets, kept byte for byte
as they were recorded. [kat.karazajac.io/captures.html](https://kat.karazajac.io/captures.html) lists them
all with what KAT reads from each.

KAT includes this repository as a git submodule at `IMPORTS/`, pinned to one commit, and its tests decode
every file against what they pinned (`git clone --recurse-submodules https://github.com/KaraZajac/KAT`).
Firmware and memory images are in [KAT-Dumps](https://github.com/KaraZajac/KAT-Dumps).

## Folders

One folder per make, named like the make's page on the site (`make-<folder>.html`):

| Folder | Makes |
|---|---|
| [`kia-hyundai/`](kia-hyundai/) | Kia, Hyundai, Genesis |
| [`gm/`](gm/) | Chevrolet, Buick, GMC, Cadillac, Holden |
| [`ford/`](ford/) | Ford, Lincoln, Mercury |
| [`stellantis-us/`](stellantis-us/) | Chrysler, Dodge, Jeep, Ram |
| [`fiat/`](fiat/) | Fiat, Alfa Romeo, Lancia, Maserati |
| [`honda/`](honda/) | Honda, Acura |
| [`toyota/`](toyota/) | Toyota, Lexus, Scion |
| [`vag/`](vag/) | VW, Audi, Seat, Skoda, Porsche, Lamborghini |
| [`bmw/`](bmw/) | BMW, Mini |
| [`mercedes/`](mercedes/) | Mercedes-Benz |
| [`mazda/`](mazda/) | Mazda |
| [`mitsubishi/`](mitsubishi/) | Mitsubishi |
| [`nissan/`](nissan/) | Nissan, Infiniti, Datsun, Lada |
| [`subaru/`](subaru/) | Subaru |
| [`suzuki/`](suzuki/) | Suzuki |
| [`opel/`](opel/) | Opel, Vauxhall |
| [`psa/`](psa/) | Peugeot, Citroën, DS |
| [`renault/`](renault/) | Renault, Dacia |
| [`isuzu/`](isuzu/) | Isuzu |
| [`ldv/`](ldv/) | LDV, Maxus |
| [`land-rover/`](land-rover/) | Land Rover, Jaguar |
| [`volvo/`](volvo/) | Volvo |
| [`byd/`](byd/) | BYD |
| [`gates/`](gates/) | Gate, garage and home remotes |
| [`misc/`](misc/) | Mixed and synthetic files, and devices not identified |

In a folder:

- the files at the top are pinned by the tests KAT's CI runs (KAT's `testdata/imports_decodes.txt`);
- `more/` holds longer and many-press recordings, pinned by a slower test run before a KAT release
  (`testdata/imports_more_decodes.txt`);
- `iq/` holds IQ captures (below), pinned in `testdata/imports_iq_decodes.txt`.

## Names

`<year>_<make>_<model>_<what was pressed>.sub`, in lower case with `_` between words:
`2019_chrysler_pacifica_ul2_l2_t2_rs2_sd2_sd2_p2_t2.sub`. A range of model years is written
`2016_2025_…`. What the sender did not know is left out, not guessed: a remote known only by its
protocol keeps a name like `kia_v6_n2.sub`.

In the part after the model, `l` is lock, `u` or `ul` unlock, `t` trunk, `p` panic, `rs` remote start and
`sd` a sliding door, each followed by how many times it was pressed; `x50` is fifty presses of one
button.

## IQ captures

An IQ capture is the radio's own samples, kept zipped. The zip holds one IQ file (`.cs8`, `.cu8`,
`.cs16`, `.cf32`, or a PortaPack `.C8`/`.C16`) with its centre frequency and sample rate in its name
(`…_433920000Hz_2000000sps.cs8`), or in the PortaPack `.TXT` beside it. That is how KAT reads it:
unzip, then `kat --decode <file>`.

## Adding a recording

Put the file in its make's folder (`more/` for a long recording), named as above, and commit it here.
Then, in KAT: move the `IMPORTS` submodule to that commit, regenerate the pinned lists
(`KAT_UPDATE_GOLDEN=1 cargo test --release imports_decode_golden`, and with `-- --ignored` for
`imports_more_decode_golden`; `python3 scripts/site_data.py --iq-decodes` for IQ captures) and the site's
data (`python3 scripts/site_data.py`), and commit both. A new folder needs a group in KAT's
`docs/data/taxonomy.json`, or the site will not build.
