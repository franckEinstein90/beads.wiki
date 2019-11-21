Programs are composed of connected beads. A bead can be either: 
* A [Brick](Brick)
* An [Atom](Atom)
* A [Binder](Binders)

All beads have a [Type Signatures](Type_Signature) - 


Testing
Testing Individual Beads
Each bead can be tested independentlyor with another group of beads. We'll be integrating unit tests directly into the system
Testing Groups of Beads
- Visualize your program flow, isolate groups of beads (test independently) zoom in and out of your program
- There will also be a way to attach logic to each beads so that beyond testing, you can prove mathematically (through correctness proofs and such) that a chunk of your program is correct
- Beads will connect to other beads via connectors, and will be typed so that each bead will only be able to connect to valid beads
- and much more.
