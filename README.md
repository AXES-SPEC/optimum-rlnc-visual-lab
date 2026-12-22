# Optimum RLNC Visual Lab

An independent, community-built educational project that helps make **Random Linear Network Coding (RLNC)** easier to understand through interactive visual demonstrations.

The lab explores how data blocks can be combined into coded packets, how packet loss affects transmission, and how a receiver can recover the original data when it receives enough independent coded packets.

> **Project status:** Early educational prototype. This project is not an official Optimum product, does not connect to the Optimum network, and does not reproduce Optimum's production implementation.

## What the prototype demonstrates

- Four example source data blocks
- Binary coding coefficients that indicate which blocks are included
- XOR-based packet combination
- A guided, step-by-step coding walkthrough
- Simulated packet transmission and packet loss
- A receiver-side rank check to illustrate whether enough independent packets arrived

## Try it locally

The project is a standalone HTML prototype and requires no package installation or build step.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Use the guided walkthrough to follow the coding example.
4. Adjust the packet-loss setting and run the transmission simulation.

## A note on the mathematics

The current walkthrough uses a deliberately simplified binary example over **GF(2)**. In this field, addition is XOR. The packet-loss simulator generates binary coefficient vectors and uses Gaussian elimination over GF(2) to calculate the rank of the received coding matrix.

This is intended to teach the core idea. Practical RLNC systems may use larger finite fields, different packet formats, and implementation details that are outside the scope of this prototype.

## Roadmap

- [x] Explain source blocks and coding coefficients
- [x] Demonstrate XOR-based coded payload generation
- [x] Simulate packet loss and received-matrix rank
- [ ] Animate packets moving from sender to receiver
- [ ] Add an interactive network-topology view
- [ ] Add a clearer decoding demonstration
- [ ] Compare educational GF(2) examples with larger finite-field examples
- [ ] Incorporate community and technical-review feedback

## Contributing and feedback

Questions, corrections, suggestions, and educational improvements are welcome. Please open a GitHub issue to report a problem or propose an improvement.

When reporting a simulation result, include the settings used and the steps needed to reproduce it.

## Disclaimer

This is an independent educational project inspired by topics associated with Optimum Network. It is not affiliated with, endorsed by, or an official implementation of Optimum Network. Simulated results are illustrative and must not be interpreted as measurements of Optimum's live network.

## Author

Created by **Ronnie** as a community learning and research contribution.
