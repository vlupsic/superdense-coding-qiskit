# Parallel Superdense Coding (Qiskit)

Sending **two classical bits per qubit** with superdense coding, run in parallel across four entangled pairs. As a demo, Ana sends Boban a small ASCII image (48 bits). The bits travel through the quantum circuit and are reconstructed on the other side without errors.

## Protocol

1. **Entanglement**: each pair of qubits is prepared in the Bell state
   |B₀₀⟩ = (|00⟩ + |11⟩)/√2 with a Hadamard on the first qubit followed by a CNOT. Ana holds one qubit of each pair and Boban holds the other.
2. **Encoding**: Ana encodes two bits `(b0, b1)` by applying gates **only to her qubit**:

   | Bits | Gates | Resulting Bell state |
   |---|---|---|
   | 00 | I | (\|00⟩ + \|11⟩)/√2 |
   | 01 | X | (\|01⟩ + \|10⟩)/√2 |
   | 10 | Z | (\|00⟩ − \|11⟩)/√2 |
   | 11 | ZX | (\|01⟩ − \|10⟩)/√2 |

3. **Decoding**: Boban applies CNOT followed by H and measures both qubits, which recovers the two bits exactly.

## Parallel transmission

`prenos_bloka` builds one 8-qubit circuit with **4 Bell pairs**, so each circuit carries an 8-bit block. `paralelni_prenos` pads the message to a multiple of 8, splits it into blocks, runs each block on the `AerSimulator`, and reassembles the decoded bits. The image is converted to bits (`█` → 1, space → 0) before sending and rebuilt from the decoded bits at the end, so the result can be checked visually.

```
Ana's image (6×8) → 48 bits → 6 blocks × (4 Bell pairs → 8 bits) → Boban's image ✔
```

## Running

Open `superdense_coding.ipynb` in Jupyter or Colab. The first cell installs `qiskit`, `qiskit-aer`, `matplotlib` and `pylatexenc` (used to draw the circuits). The notebook (in Serbian) also explains the theory and draws the full circuit with labelled barriers for entanglement, encoding and decoding. `docs/presentation.pptx` is the presentation that accompanied the project.

---

Project for the *Quantum Computing* course at the School of Computing (RAF), Belgrade.
