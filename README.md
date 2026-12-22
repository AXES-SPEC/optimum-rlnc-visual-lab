# Optimum RLNC Visual Lab

An independent, community-built educational project that makes **Random Linear Network Coding (RLNC)** easier to understand through interactive visual experiments.

**Live demo:** https://axes-spec.github.io/optimum-rlnc-visual-lab/

## Current version: v3.0

The lab now includes:

- Four example source data blocks and an XOR coding example
- A network topology with one sender, two relay paths, and one receiver
- Relay availability toggles to simulate a relay-node failure
- Adjustable packet-loss rate and coded-packet count
- Random coded-packet generation using binary coefficient vectors
- Receiver-side Gaussian elimination over GF(2) to calculate matrix rank
- A decoding indicator showing when four independent equations have arrived
- A simplified comparison between uncoded block delivery and RLNC recovery

## Try it locally

The project is a standalone HTML page and requires no package installation or build step.

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.
3. Change the packet-loss rate, packet count, or relay availability.
4. Select **Run experiment** and inspect the packet journey, matrix rank, and recovery result.

## How the educational model works

The demonstration uses four source blocks represented as binary strings. Each coded packet is created from a non-zero binary coefficient vector. A coefficient of 1 includes a source block; a coefficient of 0 excludes it. Included blocks are combined with XOR.

The receiver calculates the rank of the received coefficient matrix using Gaussian elimination over **GF(2)**. A rank of 4 means the four source blocks can be reconstructed in this simplified model. The receiver needs independent equations, not merely a large packet count.

## Important limitations

This is a teaching model, not a faithful implementation or performance benchmark of Optimum's production network. It uses GF(2), simplified relay selection, and randomly simulated packet loss. Real systems may use different finite fields, packet formats, routing, scheduling, and recovery mechanisms.

## Roadmap

- [x] Explain source blocks, coefficients, and XOR coding
- [x] Simulate packet loss and calculate received-matrix rank
- [x] Show a sender, two relay paths, and a receiver
- [x] Simulate relay-node failures
- [x] Compare simplified uncoded delivery with RLNC recovery
- [ ] Add step-by-step packet animation across the topology
- [ ] Add configurable finite-field examples beyond GF(2)
- [ ] Add experiment history and exportable results
- [ ] Incorporate community and technical-review feedback

## Feedback and contributions

Suggestions, corrections, and educational improvements are welcome. Please open a GitHub issue and include the experiment settings and steps needed to reproduce any reported result.

## Disclaimer

This is an independent educational project inspired by topics associated with Optimum Network. It is not affiliated with, endorsed by, or an official implementation of Optimum Network. Simulated results are illustrative and must not be interpreted as measurements of Optimum's live network.

## Author

Created by **Ronnie** as a community learning and research contribution.
