# Probabilistic Model for Skin Type and Attractiveness

## Overview

This document outlines a function, P(F, A), designed to compute a probability based on two independent variables: a [Fitzpatrick](https://dermnetnz.org/topics/skin-phototype) skin type (F) and an attractiveness score based on [EAS](https://github.com/mfranco1/cms-nms) (A). The model is intentionally designed to be simple, transparent, and tunable.

The core principles of the function are:

- The probability output is directly proportional to the Fitzpatrick skin type (darker skin types yield higher probabilities).
- The probability output is inversely proportional to the attractiveness score (lower scores yield higher probabilities).
- The influence of each input can be adjusted via a weighting system.

## Mathematical Formulation

The final probability is determined by the weighted average of two independent component functions, one for skin type and one for attractiveness.

### The Combined Function

The complete probability function is defined as:

```
P(F, A) = w_f * ((F - 1) / 5) + w_a * ((10 - A) / 9)
```

### Input Parameters

| Variable | Description | Range |
|----------|-------------|-------|
| F | Fitzpatrick Skin Type. A classification number for skin color, where 1 is lightest and 6 is darkest. | [1, 6] |
| A | Attractiveness Score. A user-defined score. | [1, 10] |
| w_f | Fitzpatrick Weight. The weight for the skin type component. The sum (w_f+w_a) must equal 1. | [0, 1] |
| w_a | Attractiveness Weight. The weight for the attractiveness component. The sum (w_f+w_a) must equal 1. | [0, 1] |

### Component Derivation

#### Fitzpatrick Score Component: h(F)

The skin type component function normalizes the Fitzpatrick score F from its [1, 6] range to a probabilistic scale of [0, 1].

```
h(F) = (F - 1) / (6 - 1) = (F - 1) / 5
```

This ensures that as the Fitzpatrick score F increases (skin gets darker), the resulting value approaches 1.

#### Attractiveness Component: g(A)

The attractiveness component function first normalizes the score A from its original range of [1, 10] to [0, 1], and then inverts it:

```
g(A) = 1 - (A - 1) / 9 = (10 - A) / 9
```

This ensures that as the score A decreases, the resulting value approaches 1.

## Usage

### Example

**Inputs:**

- Fitzpatrick Skin Type (F): 5
- Attractiveness (A): 2
- Weights (w_f, w_a): 0.5, 0.5 (equal importance)

**Calculation Steps:**

```
P(5, 2) = 0.5 * ((5 - 1) / 5) + 0.5 * ((10 - 2) / 9)
P(5, 2) = 0.5 * (4 / 5) + 0.5 * (8 / 9)
P(5, 2) = 0.5(0.8) + 0.5(0.888...)
P(5, 2) ≈ 0.4 + 0.444 = 0.844
```
Resulting probability is ```0.844```

### Implementation Example (JavaScript)

```javascript
/**
 * Calculates a probability based on Fitzpatrick skin type and attractiveness.
 *
 * @param {number} fitzpatrickType - A score from 1 to 6.
 * @param {number} attractiveness - A score from 1 to 10.
 * @param {object} weights - An object with wf and wa properties (summing to 1).
 * @returns {number} The calculated probability (0-1).
 */
function calculateProbability({ fitzpatrickType, attractiveness, weights }) {
  // 1. Calculate the skin type component
  const fitzpatrickComponent = weights.wf * ((fitzpatrickType - 1) / 5);

  // 2. Calculate the attractiveness component
  const attractivenessComponent = weights.wa * ((10 - attractiveness) / 9);
  
  // 3. Sum the components for the final probability
  const P = fitzpatrickComponent + attractivenessComponent;

  // Clamp the value between 0 and 1 to handle any floating point inaccuracies
  return Math.max(0, Math.min(1, P));
}

// Example usage:
const result = calculateProbability({
  fitzpatrickType: 5,
  attractiveness: 2,
  weights: { wf: 0.5, wa: 0.5 }
});

console.log(result); // ~0.844
```

## Further Considerations

The linear mappings used in the component functions provide a straightforward and predictable model. For more nuanced behavior, these could be replaced with non-linear functions (e.g., exponential, logarithmic, or sigmoid curves) to model scenarios with diminishing returns or sharp transitions. For instance, modifying the skin type component to h(F) = ((F-1)/5)^k would allow for controlling the sensitivity to changes in skin type.

## License

Distributed under the Unlicense License. See ```LICENSE``` for more information.
