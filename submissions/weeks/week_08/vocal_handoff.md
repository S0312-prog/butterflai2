# Week 08 Vocal Handoff: Scoreboard 2, Ablation Catalog, and Anti-Gaming Diagnostics

```
HANDOFF
turns: 7
learns by: example-in-context
domain: point processes | level: 3 | milestone: 4 not yet | anchor: superposition
superposition | claim: yes | prior: incorrect | end: deployed | "the decaying exponential time kernel"
other deployed: history, time reversibility, mark, ground process, intensity surface, emission function, counting process, rate function, non-homogeneous Poisson process, time-rescaling theorem
other open: marked point process, mark distribution, unpredictable marks, circular density, von Mises distribution, wrapped Cauchy distribution, conditional intensity, self-exciting process, Hawkes process, Cox process, branching ratio, triggering kernel, marginal intensity

domain: statistical inference | level: 3 | milestone: 5 not yet | anchor: pre-registration
test set | claim: no | prior: none | end: introduced | no quote
pre-registration | claim: no | prior: none | end: introduced | no quote
other deployed: attribution, ablation, gauge freedom, selection function, randomization null, data leakage, generalization, leave-one-cycle-out cross-validation, partial pooling, latent variable, maximum likelihood, Kolmogorov-Smirnov statistic, leaderboard, overfitting, model selection, metric gaming
other open: bandwidth selection, degeneracy, nested model, opportunistic stopping leak

domain: solar cycle physics | level: 3 | milestone: 4 not yet | anchor: giant cell convection
other deployed: Carrington longitude, central meridian distance, hemispheric cycle, solar cycle, butterfly diagram, belt width, buoyancy threshold, Maunder minimum, sunspot area, Waldmeier effect, hemispheric decoupling
other open: active longitude, advection, giant cell convection, active nest, solar rotation period, corrected area, MSH, Joy's law, Hale's law

domain: machine learning | level: 3 | milestone: 4 not yet | anchor: generative model
hybrid model | claim: no | prior: none | end: deployed | "frozen parametric champion multiplied by a learned neural correction"
Fourier features | claim: no | prior: none | end: deployed | "i think fourier feature will win"
generative model | claim: no | prior: none | end: introduced | no quote
synthetic data | claim: yes | prior: none | end: introduced | no quote
other deployed: neural field, activation function, automatic differentiation, conditioning, FiLM
other open: feature engineering, multilayer perceptron, tensor, gradient descent, Adam optimizer, learning rate, epoch, initialization, validation set
```

---

### Pre-Coding Written Predictions & Verbal Commitments (`08a_train.ipynb`)

1. **Written Prediction 1 (Section 3 — Required Output 1)**:
   - *Winning Ablation Stage*: **L4 (`encode="fourier"`)** with a predicted gain of **+10 to +20 nats per hemicycle-year**.
   - *Brought Knob (`MY_KNOB`, Task 92)*: **`optimizer`** (`"adamw"` with weight decay vs `"adam"` baseline), pre-registered expected sign **`+`** (small positive).

2. **Verbal Commitment (Section 6 — Mesh Resolution)**:
   - *Direction & Mechanism*: A **coarse** quadrature mesh makes held-out log-likelihood scores look **better**, because narrow peaks in **sharp** models sit between grid nodes so the subtracted integral $-\iint \Lambda\,d\lambda\,ds$ underestimates the rate penalty.

3. **Written Prediction 2 (Section 7 — Required Output 2)**:
   - *Alignment Leak (`clock="all_data"`)*: Predicted magnitude **5 to 10 nats per hemicycle-year** on the leak ladder.

4. **Verbal Prediction (Section 8 — Independent Hemispheric Wings)**:
   - *Expected Defect*: Predicted that **placement of sunspots near the equator** will look wrong when North and South wings are sampled independently.
