https://areweaudioyet.com/

https://rust.audio/

https://rust-audio.discourse.group/t/useful-links-for-dsp-and-audio-programming

https://github.com/chris-zen/hero-studio/wiki

# Communities

https://github.com/RustAudio

https://github.com/rust-dsp

# Projects/Libraries/Crates/Repositories

A Rust DSP library for audio: https://github.com/buosseph/rasp

https://docs.rs/biquad/latest/biquad/,
https://github.com/korken89/biquad-rs, uses http://mooooo.ooo/chebyshev-sine-approximation/

https://github.com/TurplePurtle/rust-vocoder

https://docs.rs/serde_osc/latest/serde_osc/, https://github.com/Wallacoloo/serde_osc

https://docs.rs/osc_address/latest/osc_address/, https://github.com/Wallacoloo/osc_address

Puredata/ZenGarden clone (WIP): https://github.com/NeoBirth/PureZen

https://crates.io/crates/twang

## Basic Signal Infrastructure

https://docs.rs/sample/latest/sample/index.html, https://github.com/RustAudio/sample

https://docs.rs/basic_dsp/latest/basic_dsp/

https://docs.rs/basic_dsp_vector/latest/basic_dsp_vector/, https://github.com/liebharc/basic_dsp

https://crates.io/crates/fon

## Playback/Recording

Cross-platform audio I/O library in pure Rust: https://github.com/tomaka/cpal

https://github.com/RustAudio/rust-jack

https://github.com/RustAudio/rust-portaudio

https://crates.io/crates/wavy

https://github.com/mrDIMAS/rg3d/tree/master/rg3d-sound

## Audio Files

WAV encoding and decoding: https://github.com/ruuda/hound

FLAC decoder: https://github.com/ruuda/claxon

Vorbis decoder: https://github.com/RustAudio/lewton

MP3 decoder: https://github.com/lieff/minimp3

All of the above + playback with `cpal`: https://github.com/tomaka/rodio

Pure Rust multimedia format demuxing, tag reading, and audio decoding library:
https://github.com/pdeljanov/Sonata

## Lock-free Queues

https://github.com/raphlinus/synthesizer-io/blob/master/synthesizer-io-core/src/queue.rs

https://github.com/crossbeam-rs/crossbeam/pull/338

## Sampling Rate Conversion

https://docs.rs/sample/latest/sample/interpolate/index.html

https://docs.rs/basic_dsp_vector/latest/basic_dsp_vector/trait.InterpolationOps.html

https://lrbalt.github.io/libsoxr-rs/libsoxr/, https://github.com/lrbalt/libsoxr-rs

https://docs.rs/samplerate/0.2.0/samplerate/samplerate/struct.Samplerate.html

https://github.com/suhr/resample

https://docs.rs/libresample/latest/libresample/struct.Resample.html

## FFT

https://github.com/termoshtt/fft-bench

## WebAssembly - WASM

https://github.com/the-drunk-coder/ruffbox

## Reverb

https://github.com/padenot/fdn-reverb

# Blog/Forum Posts:

Rust 2019: Rust Audio: https://www.reddit.com/r/rust/comments/aua2tb/rust_2019_rust_audio/

Fearless Low-Latency Audio Synthesis: https://synthesize.rs/nov-2018-talk/

Rust for C++ programmers: https://github.com/nrc/r4cppp

https://deterministic.space/high-performance-rust.html

https://coaxion.net/blog/2020/09/porting-ebu-r128-audio-loudness-analysis-from-c-to-rust/

https://coaxion.net/blog/2020/09/porting-ebu-r128-audio-loudness-analysis-from-c-to-rust-porting-details/

https://jneem.github.io/nnnoiseless/

Learn Rust the Dangerous Way: http://cliffle.com/p/dangerust/

# Papers

Will Crichton:
The Usability of Ownership
https://arxiv.org/abs/2011.06171

# Optimization

https://www.reidatcheson.com/hpc/architecture/performance/rust/c++/2019/10/19/measure-cache.html

https://gist.github.com/jFransham/369a86eff00e5f280ed25121454acec1

https://paulcavallaro.com/blog/common-systems-programming-optimizations-tricks/

https://parallel-rust-cpp.github.io/

https://nnethercote.github.io/perf-book/

Benchmarks for comparison with C libraries:

https://github.com/sharkdp/hyperfine

https://github.com/google/benchmark

# Using C Libraries

https://medium.com/dwelo-r-d/using-c-libraries-in-rust-13961948c72a

http://adventures.michaelfbryan.com/posts/how-not-to-riir/