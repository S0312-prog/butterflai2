# Week 07 Vocal Handoff: Longitudinal Point Processes and the Rotating Aperture

```
HANDOFF
turns: 5
learns by: example-in-context
domain: point processes | level: 3 | milestone: 3 reached | anchor: circular density
marked point process | claim: no | prior: none | end: introduced | no quote
mark | claim: no | prior: none | end: introduced | no quote
mark distribution | claim: no | prior: none | end: introduced | no quote
ground process | claim: no | prior: none | end: introduced | no quote
unpredictable marks | claim: no | prior: none | end: unused | no quote
circular density | claim: no | prior: none | end: introduced | no quote
von Mises distribution | claim: no | prior: none | end: introduced | no quote
wrapped Cauchy distribution | claim: no | prior: none | end: unused | no quote
other deployed: history, time reversibility, intensity surface, emission function, counting process, rate function, non-homogeneous Poisson process, time-rescaling theorem
other open: conditional intensity, self-exciting process, Hawkes process, Cox process, branching ratio, triggering kernel, marginal intensity

domain: statistical inference | level: 3 | milestone: 3 reached | anchor: degeneracy
selection function | claim: no | prior: none | end: introduced | no quote
randomization null | claim: no | prior: none | end: introduced | no quote
bandwidth selection | claim: no | prior: none | end: introduced | no quote
other deployed: data leakage, ablation, generalization, leave-one-cycle-out cross-validation, partial pooling, latent variable, gauge freedom, maximum likelihood, Kolmogorov-Smirnov statistic, leaderboard, overfitting, model selection, metric gaming
other open: degeneracy, nested model, opportunistic stopping leak

domain: solar cycle physics | level: 3 | milestone: 3 reached | anchor: giant cell convection
Carrington longitude | claim: no | prior: none | end: introduced | no quote
central meridian distance | claim: no | prior: none | end: introduced | no quote
active longitude | claim: no | prior: none | end: introduced | no quote
advection | claim: no | prior: none | end: unused | no quote
giant cell convection | claim: no | prior: none | end: introduced | no quote
other deployed: belt width, buoyancy threshold, Maunder minimum, hemispheric cycle, solar cycle, sunspot area, butterfly diagram, Waldmeier effect, hemispheric decoupling
other open: active nest, solar rotation period, corrected area, MSH, Joy's law, Hale's law

domain: machine learning | level: 3 | milestone: 3 reached | anchor: feature engineering
feature engineering | claim: no | prior: none | end: unused | no quote
other deployed: neural field, activation function, automatic differentiation, conditioning, FiLM
other open: multilayer perceptron, tensor, gradient descent, Adam optimizer, learning rate, epoch, initialization, validation set
```

---

### Sections 3, 4, 7 & 12 Required Written Predictions (Locked Prior to Implementation)

1. **Prediction 1 (Co-Location Null, Section 3)**:
   - *Prediction*: **"it flattens the short lags"** (the apparent 3x clustering at short time lags collapses once scored against the aperture-preserving randomization null).
   - *Mechanism*: Two sunspot groups emerging days apart on the unseen far side of the Sun are carried across the East limb together into our line of sight as the Sun rotates, artificially registering in the catalogue as appearing on the same day. Preserving the rotating viewing window removes this observational selection artifact.

2. **Prediction 2 (Ratio of Telescope to Sun, Section 4)**:
   - *Prediction*: **1 : 1** (the visibility aperture and the Sun's intrinsic longitudinal preferences contribute equal information in nats per event).
   - *Mechanism*: Both the telescope's geometric line of sight and the physical magnetic processes on the rotating solar sphere contribute information toward predicting where sunspots emerge.

3. **Prediction 3 (Degeneracy / Nesting vs. Bookkeeping, Section 7)**:
   - *Prediction*: The degeneracy breaks toward **real physical nesting** (the Sun repeatedly producing new, distinct sunspot groups in the same location rotation after rotation).
   - *Observable to Decide*: Measure **positive and negative magnetic field strength/polarity** (via SDO/HMI magnetograms) to track flux emergence/bipole orientation (Hale's law), alongside tracking **sunspot radius/area evolution** (growth vs. monotonic decay) to distinguish newborn groups from surviving recurrences.

4. **Prediction 4 (Arrow of Time / Directional Asymmetry, Section 12)**:
   - *Prediction*: **$A > 0$** (the past predicts the future better than the future predicts the past; forward arrow of time).
   - *Mechanism*: Sunspots emerge through causal magnetic perturbation: the magnetic disturbance created by past spot emergence destabilizes the local environment and triggers future spot emergence forward in time.
