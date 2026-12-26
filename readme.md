# Tier-1 Diamond iO Proof

## Statement

This repository contains a self-contained **Tier-1 Diamond iO** public obfuscated program `tier1_L6.dio` and a standalone, zero-secret reference evaluator `eval_diamond_io.py`.

*Tier-1 Scope:* Proves end-to-end algebraic correctness, trapdoor-free public matrix evaluation, and third-party post-quantum signature verification at compact lattice rank ($q = 2^{124}$, $m_P = 1408$) prior to scaling matrix dimensions to full cryptographic security parameters.

1. **Obfuscated Program `Obf(P)`:** `tier1_L6.dio` (`98.36 MB`, header `DMND0001`) is the compiled matrix-branching + `BGG+14` + `LWE` public bundle of a Conditional Post-Quantum `ISIS` Lattice Signer ($\mathbf{A}_{\text{pub}} \cdot \mathbf{z} \equiv \mathbf{h}(x) \pmod{65536}$) over $q = 2^{124}$ on $L = 6$ input bits ($64$ domain inputs). All lattice trapdoors, signing keys, smudging keys, and inner FHE keys were destroyed after compilation and do not exist in the artifact or evaluator.  Note: `Obf(P)' generated in 3.54s user 0.13s system 185% cpu 1.980 total.
2. **Keyless Evaluation `Eval(Obf(P), x)`:** `eval_diamond_io.py` evaluates `tier1_L6.dio` on any input $x \in \{0,1\}^6$ using **only standard $\bmod\, 2^{124}$ integer matrix multiplication, signed base-16 decomposition, and integer rounding** in plain Python + NumPy.
3. **Verification:**
   - **Authorized inputs ($\Phi(x) = 1$, $24$ of $64$):** Emit short lattice signatures $\mathbf{z}(x) \in \mathbb{Z}^{24}$ ($\max \lVert \mathbf{z} \rVert_\infty = 72 \ll 65536$) satisfying $\mathbf{A}_{\text{pub}} \cdot \mathbf{z}(x) \equiv \mathbf{h}(x) \pmod{65536}$.
   - **Unauthorized inputs ($\Phi(x) = 0$, $40$ of $64$):** Output the all-zero vector.
   - **Adversarial soundness:** Both `BGG+` wire-flip forgery (forcing $\Phi = 1$ on an unauthorized input) and direct `E[z]` ciphertext extraction fail terminal $K_G$ cancellation and produce uniform modular noise.


---

## References

- **Vitalik Buterin**, *"Obfuscation: building the final boss of cryptography (Part I)"* (June 29, 2026):  
  https://vitalik.eth.limo/general/2026/06/29/obfuscation1.html
- **Diamond iO** (*Cryptology ePrint Archive, Paper 2025/236*):  
  https://eprint.iacr.org/2025/236

---

## Repository Contents

- `README.md` — Proof statement and verification instructions.
- `tier1_L6.dio` — Public obfuscated matrix bundle (`DMND0001`, $L = 6$, $q = 2^{124}$, zero secrets).
- `eval_diamond_io.py` — Standalone third-party evaluator (Python 3 + `numpy` only).

---

## Verify

Requires Python 3 and `numpy` (`pip install numpy`):

```bash
python3 eval_diamond_io.py tier1_L6.dio
```

Expected output across all $64$ inputs 

- `24 / 24` authorized `ISIS` signatures verified ($\max \lVert \mathbf{z} \rVert_\infty = 72 \ll 65536$)
- `40 / 40` unauthorized inputs cleanly refused with zeros
- Adversarial wire-flip forgery defeated: `True`
- Adversarial direct `E[z]` extraction defeated: `True`

