<img width="997" height="471" alt="image" src="https://github.com/user-attachments/assets/f4aaaf56-9aca-4700-b53c-03a2f2f8c353" />


A: Wrong. Gradients are computed by loss.backward(). Gradient tracking is on by default.

B: Wrong. Parameters keep their values and are updated by optimizer.step().

C: Wrong. optimizer.zero_grad() clears gradients.

D: Right. Model.train() It sets Dropout and BatchNorm to training behaviour.
