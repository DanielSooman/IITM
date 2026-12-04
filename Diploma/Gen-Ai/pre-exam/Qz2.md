<img width="997" height="471" alt="image" src="https://github.com/user-attachments/assets/f4aaaf56-9aca-4700-b53c-03a2f2f8c353" />


A: Wrong. Gradients are computed by loss.backward(). Gradient tracking is on by default.

B: Wrong. Parameters keep their values and are updated by optimizer.step().

C: Wrong. optimizer.zero_grad() clears gradients.

D: Right. Model.train() It sets Dropout and BatchNorm to training behaviour.



---

<img width="948" height="639" alt="image" src="https://github.com/user-attachments/assets/3274a072-71f0-43fc-a7d3-c607cfe56c6e" />



### RNN Gradient Flow — Quick Revision

**The Rule:**
After T timesteps, gradient scales by:
$$(0.4 \times \rho)^T$$

where **ρ** = largest eigenvalue of recurrent weight matrix.

**Three Cases:**
- **(0.4ρ)^T > 1** → Exploding
- **(0.4ρ)^T < 1** → Vanishing  
- **(0.4ρ)^T ≈ 1** → Stable

**Example (T=20):**

| ρ | Factor | (Factor)^20 | Result |
|---|--------|------------|--------|
| 3.2 | 1.28 | 1.28^20 ≈ 140 | Exploding |
| 0.95 | 0.38 | 0.38^20 ≈ 4×10^-9 | Vanishing |
| 0.45 | 0.18 | 0.18^20 ≈ 10^-15 | Vanishing |
| 2.5 | 1.0 | 1.0^20 = 1 | Stable |

**Key:** Compute (0.4ρ)^T, then classify.




---

<img width="953" height="182" alt="image" src="https://github.com/user-attachments/assets/564121fe-7222-4703-b2b2-094cf412b2de" />



<img width="768" height="486" alt="image" src="https://github.com/user-attachments/assets/b416f3ee-2cc8-479b-986d-6fba14be4750" />
