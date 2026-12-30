# libopus for x86 DOS machines: CPU-specific decoders

libopus 1.6.1 with decoders tuned for particular x86 generations, for
[OPUS4DOS](https://github.com/teknoman117/opus4dos), which itself builds stock libopus. Each
generation's work is a branch on v1.6.1, a short series of commits. This folder has the test
bench and the tools.

| Branch | Target |
|---|---|
| `386-dos` | 386SX/386EX: the fixed-point decoder, SILK above all |
| `486-dos` | 486DX: the float decoder on the x87 (on top of `386-dos`) |

## Building

`x86-work` is a CMake project of its own: libopus from this clone (whatever branch is checked
out), configured by `src/include/config/config.h`, and OPUSDOS (`src/opusdos.c`), which decodes
an Ogg Opus file and times it.

    cmake -S x86-work -B x86-work/build/dos -G Ninja --toolchain $PWD/x86-work/cmake/openwatcom-dos32a.cmake
    cmake --build x86-work/build/dos               # x86-work/build/dos/OPUSDOS.EXE
    cmake -S x86-work -B x86-work/build/host -G Ninja && cmake --build x86-work/build/host

| Setting | |
|---|---|
| `-DX86_DEFINES=` | config.h's switches, for A/B builds: `OPUS_NO_386_ASM`, `OPUS_NO_386_FIR`, `OPUS_386_ENTDEC` |
| `-DX86_SILK_ONLY=ON` | leaves CELT's code and tables (about 70 KB) out, by `src/celt_stub.c`: CELT and hybrid packets fail with `OPUS_UNIMPLEMENTED` |
| `-DX86_FLOAT=ON` | libopus's float decoder, for an x87 |

The host build's CRCs are the reference for fixed-point DOS builds with the 386 multiplies. A
build with `OPUS_NO_386_ASM` gives the same ones for SILK only.

RSBENCH, which times OPUS4DOS's resampler, is built if `-DOPUS4DOS_DIR=` is an OPUS4DOS checkout.

## Running

    OPUSDOS file.opus [rate] [-s seconds] [-o out.wav] [-p]

decodes into memory and times opus_decode() alone (`-p`: streams the file and times each packet
with the PIT, with the slowest packet against its deadline).

| | |
|---|---|
| `scripts/run_dosbox.sh` | runs it in DOSBox (correctness, not speed) |
| `scripts/run386.py` | on an emulated 386SX-25 (86Box, `scripts/vm386`) |
| `scripts/insncount.py`, `insnmodel.py` | on an emulated 486, counting instructions |
| `scripts/prof386.py`, `prof_map.py` | sample where it spends its time, and map that to functions |
| `scripts/compare.py` | one WAV's SNR against another |
| `ts3100/hw_bench.py`, `ts_run.py` | A/B builds on a real TS-3100, and on an emulated one |
| `generators/` | the scripts that wrote the 386 code |
| `results/` | raw logs |

Test streams go in `x86-work/media`, which isn't in git (they're made from commercial recordings).

## In OPUS4DOS

Its `external/opus` comes from this fork: check a branch out there
(`git fetch origin 386-dos && git checkout FETCH_HEAD`), and turn the code on in OPUS4DOS's
CMakeLists.txt, after its `add_subdirectory(external/opus ...)`:

    target_compile_definitions(opus PRIVATE OPUS_X86_386_ASM OPUS_NO_386_ENTDEC)

## License

What this work adds is BSD 3-clause licensed, as libopus is (`x86-work/LICENSE`): everything in
`x86-work/`, and the new x86 headers in libopus's tree (`celt/x86/fixed_386.h`,
`silk/x86/macros_386.h`, `silk/x86/SigProc_FIX_386.h`, `silk/x86/LPC_analysis_filter_386.h`),
each marked with an SPDX line. The changes to libopus's own files are under libopus's license
(`COPYING`). An OPUSDOS.EXE built here also contains libopus, the DOS/32 Advanced DOS Extender
and OpenWatcom's C library: see OPUS4DOS's `NOTICE` for their terms.
