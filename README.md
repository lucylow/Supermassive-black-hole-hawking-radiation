# Supermassive-black-hole-hawking-radiation

 ## Black Hole Evaporation & Scale Explorer

**An interactive computational astrophysics laboratory for exploring supermassive black holes, Hawking radiation, black-hole thermodynamics, cosmic evolution, and the physics of extreme gravitational environments.**

![](https://github.com/lucylow/Supermassive-black-hole-hawking-radiation/blob/main/1.png?raw=true)

<p align="center">
  <img src="docs/assets/horizon-lab-banner.png" alt="Horizon Lab — Black Hole Evaporation and Scale Explorer" width="100%" />
</p>

<p align="center">
  <strong>Explore the event horizon. Investigate the physics. Model the invisible.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge" alt="Project status" />
  <img src="https://img.shields.io/badge/Platform-Web-6366F1?style=for-the-badge" alt="Platform" />
  <img src="https://img.shields.io/badge/Stack-React%20%7C%20TypeScript%20%7C%20Vite-06B6D4?style=for-the-badge" alt="Technology stack" />
  <img src="https://img.shields.io/badge/Data-Synthetic%20%2B%20Modelled-9333EA?style=for-the-badge" alt="Data types" />
</p>

---

# Table of Contents

1. [Project Overview](#1-project-overview)
2. [Scientific Motivation](#2-scientific-motivation)
3. [Project Goals](#3-project-goals)
4. [Core Capabilities](#4-core-capabilities)
5. [System Architecture](#5-system-architecture)
6. [Application Architecture](#6-application-architecture)
7. [Black-Hole Physics Engine](#7-black-hole-physics-engine)
8. [Hawking Radiation Laboratory](#8-hawking-radiation-laboratory)
9. [Supermassive Black-Hole Explorer](#9-supermassive-black-hole-explorer)
10. [Cosmology and Counterfactual Cosmos](#10-cosmology-and-counterfactual-cosmos)
11. [Binary Black-Hole Diagnostics](#11-binary-black-hole-diagnostics)
12. [Synthetic Population Generator](#12-synthetic-population-generator)
13. [Experiment Candidate Selector](#13-experiment-candidate-selector)
14. [Scenario Lab and Discovery Studio](#14-scenario-lab-and-discovery-studio)
15. [AI Tutor and AI Director](#15-ai-tutor-and-ai-director)
16. [Data Architecture](#16-data-architecture)
17. [Visualization and User Experience](#17-visualization-and-user-experience)
18. [Installation and Development](#18-installation-and-development)
19. [Testing, Validation, and Scientific Integrity](#19-testing-validation-and-scientific-integrity)
20. [Roadmap, Contributions, and References](#20-roadmap-contributions-and-references)

---

# 1. Project Overview

## 1.1 What is Horizon Lab?

Horizon Lab is an interactive astrophysics application designed to make some of the universe's most extreme physical phenomena easier to investigate.

The application focuses on the relationship between black-hole mass, event-horizon scale, Hawking temperature, radiated power, evaporation lifetime, and the broader cosmological environment.

Rather than presenting black holes as static educational illustrations, Horizon Lab treats them as computational objects with measurable parameters, modelled physical properties, and configurable experimental scenarios.

Users can change black-hole properties, inspect mathematical relationships, compare theoretical outcomes, generate synthetic populations, investigate binary systems, and explore simplified cosmological scenarios.

The platform combines:

- Interactive physics calculators.
- Black-hole scale exploration.
- Hawking radiation modelling.
- Scientific data visualization.
- Synthetic astrophysical populations.
- Binary merger diagnostics.
- Cosmological comparison tools.
- Scenario generation.
- Experiment candidate ranking.
- An educational AI Tutor.
- A guided discovery environment.
- Exportable experiment results.

## 1.2 The central research question

The central question behind Horizon Lab is:

**How do black-hole properties influence their thermodynamic behaviour, and how can computational models help us investigate phenomena that are difficult or impossible to observe directly?**

This question connects several areas of theoretical physics:

1. General relativity.
2. Quantum field theory in curved spacetime.
3. Black-hole thermodynamics.
4. Cosmology.
5. Gravitational-wave astrophysics.
6. Numerical modelling.
7. Scientific visualization.

## 1.3 Project philosophy

Horizon Lab follows three principles.

**Explore:** Let users change model parameters and observe how the results respond.

**Understand:** Connect every visualization to the mathematical relationships behind it.

**Distinguish:** Clearly separate theoretical predictions, idealized calculations, synthetic datasets, and actual astronomical observations.

The application is an educational and computational exploration environment. It is not an astronomical observatory, a quantum-gravity simulator, or a detector of Hawking radiation.

---

# 2. Scientific Motivation

## 2.1 Why black holes?

Black holes represent an unusual intersection of gravitational physics, thermodynamics, and quantum theory.

In classical general relativity, a sufficiently compact concentration of mass can produce an event horizon: a boundary beyond which outgoing signals cannot reach a distant observer.

Quantum field theory in curved spacetime predicts that black holes can have an associated thermal spectrum.

This prediction is known as Hawking radiation.

It introduces a remarkable connection between:

- Gravity.
- Quantum mechanics.
- Temperature.
- Entropy.
- Energy.
- Time.

## 2.2 Why supermassive black holes?

Supermassive black holes occupy the centres of many galaxies.

Their masses can be millions or billions of times the mass of the Sun.

Their enormous masses create event horizons with correspondingly enormous characteristic scales.

However, their Hawking temperatures are extraordinarily low.

For an idealized non-rotating, uncharged black hole, increasing mass decreases Hawking temperature.

This creates an important distinction:

A supermassive black hole can have a huge event horizon while having a very low theoretical Hawking temperature.

## 2.3 The mass-temperature relationship

For a Schwarzschild black hole:

\[
T_H = \frac{\hbar c^3}{8\pi G M k_B}
\]

Where:

| Symbol | Meaning |
|---|---|
| \(T_H\) | Hawking temperature |
| \(\hbar\) | Reduced Planck constant |
| \(c\) | Speed of light |
| \(G\) | Gravitational constant |
| \(M\) | Black-hole mass |
| \(k_B\) | Boltzmann constant |

The key relationship is:

\[
T_H \propto \frac{1}{M}
\]

As mass increases, Hawking temperature decreases.

## 2.4 The mass-radius relationship

The Schwarzschild radius is:

\[
r_s = \frac{2GM}{c^2}
\]

Therefore:

\[
r_s \propto M
\]

A black hole with twice the mass has twice the Schwarzschild radius under the same idealized assumptions.

## 2.5 The evaporation relationship

In the simplified idealized model:

\[
P_H =
\frac{\hbar c^6}{15360\pi G^2M^2}
\]

The corresponding evaporation timescale is:

\[
t_{\mathrm{evap}} =
\frac{5120\pi G^2M^3}{\hbar c^4}
\]

These equations illustrate three different mass dependencies:

| Quantity | Relationship to mass |
|---|---|
| Schwarzschild radius | \(M\) |
| Hawking temperature | \(M^{-1}\) |
| Hawking power | \(M^{-2}\) |
| Idealized evaporation lifetime | \(M^3\) |

These relationships are fundamental to the Horizon Lab exploration experience.

---

# 3. Project Goals

## 3.1 Primary goals

Horizon Lab was designed to:

- Make black-hole physics interactive.
- Demonstrate the mathematical relationships governing idealized black holes.
- Explore the theoretical consequences of Hawking radiation.
- Compare black holes across many orders of magnitude in mass.
- Present synthetic astrophysical populations.
- Provide configurable scientific experiments.
- Visualize simplified cosmological models.
- Investigate binary black-hole scenarios.
- Support self-directed scientific learning.
- Make computational outputs understandable and exportable.

## 3.2 Intended users

| User group | Intended use |
|---|---|
| Students | Explore foundational astrophysics |
| Educators | Demonstrate black-hole physics |
| Astronomy enthusiasts | Investigate theoretical relationships |
| Developers | Explore scientific application architecture |
| Researchers | Use the application as an educational modelling prototype |
| Science communicators | Explain complex physical relationships visually |

## 3.3 Non-goals

Horizon Lab does not claim to:

- Directly detect Hawking radiation.
- Reproduce a complete numerical-relativity simulation.
- Model every physical effect around rotating black holes.
- Replace professional astronomical analysis software.
- Predict the future of an individual astronomical black hole.
- Produce observational evidence from synthetic data.
- Resolve the black-hole information paradox.

These limitations are important to the interpretation of every result.

---

# 4. Core Capabilities

## 4.1 Feature overview

| Module | Main capability |
|---|---|
| Schwarzschild Explorer | Interactive black-hole mass and radius exploration |
| Hawking Calculator | Temperature, power, and lifetime estimates |
| CMB Comparator | Compare theoretical temperature with the cosmic microwave background |
| Learning Path | Guided scientific lessons |
| AI Tutor | Contextual educational explanations |
| AI Director | Guided discovery and experiment navigation |
| Scenario Lab | Configurable physical scenarios |
| Discovery Studio | Generate and compare scientific experiments |
| Population Generator | Generate synthetic black-hole populations |
| Counterfactual Cosmos | Compare simplified cosmological expansion models |
| Binary Diagnostics | Explore idealized binary black-hole systems |
| Candidate Selector | Rank experiment candidates using transparent scoring |
| Export Tools | Save and share experiment outputs |
| Interaction Traces | Review recorded application interactions |

## 4.2 Application experience

The application is organized around a scientific workflow:

```mermaid
flowchart TD
    A["Open Horizon Lab"] --> B["Choose a Research Module"]
    B --> C["Configure Physical Parameters"]
    C --> D["Run the Model"]
    D --> E["Inspect Calculated Results"]
    E --> F["Explore Visualizations"]
    F --> G["Compare Scenarios"]
    G --> H["Save or Export Results"]
    H --> I["Continue Scientific Discovery"]
```

## 4.3 Research workflow

Each module supports a similar pattern:

1. Select a scientific question.
2. Configure model inputs.
3. Run the calculation or scenario.
4. Inspect numerical outputs.
5. Examine visual relationships.
6. Compare against a reference or baseline.
7. Save the result.
8. Explain the result.

This structure helps users understand not just what a model produces, but why it produces it.

---

# 5. System Architecture

## 5.1 Architectural overview

Horizon Lab uses a modular frontend architecture.

The application separates:

- User-interface components.
- Scientific calculation logic.
- Model configuration.
- Synthetic datasets.
- Visualization components.
- Scenario management.
- Local persistence.
- Export functionality.
- Educational assistance.

The main architectural objective is to keep scientific logic separate from visual presentation.

```mermaid
flowchart TB
    USER["User"]
    APP["Horizon Lab Web Application"]

    USER --> APP

    subgraph PRESENTATION["Presentation Layer"]
        DASH["Research Dashboard"]
        EXPLORER["Black-Hole Explorer"]
        LAB["Hawking Radiation Lab"]
        COSMOS["Cosmology Explorer"]
        STUDIO["Discovery Studio"]
        TUTOR["AI Tutor"]
    end

    subgraph APPLICATION["Application Layer"]
        STATE["Application State"]
        SCENARIO["Scenario Management"]
        WORKFLOW["Research Workflow"]
        EXPORT["Export Services"]
        TRACE["Interaction Traces"]
    end

    subgraph DOMAIN["Scientific Domain Layer"]
        PHYSICS["Physics Calculators"]
        HAWKING["Hawking Model"]
        COSMO["Cosmology Model"]
        BINARY["Binary Diagnostics"]
        POP["Population Generator"]
        CANDIDATES["Candidate Scoring"]
    end

    subgraph DATA["Data Layer"]
        CONSTANTS["Physical Constants"]
        MOCK["Synthetic Datasets"]
        CONFIG["Model Configurations"]
        LOCAL["Local Experiment Storage"]
    end

    APP --> PRESENTATION
    PRESENTATION --> APPLICATION
    APPLICATION --> DOMAIN
    DOMAIN --> DATA
```

## 5.2 Design principles

### Separation of concerns

Scientific equations should not be duplicated across unrelated UI components.

A calculator should consume defined inputs and return defined outputs.

A chart should display model results rather than independently reimplement the underlying physics.

### Typed contracts

TypeScript interfaces provide explicit structures for application data.

This reduces ambiguity between:

- Physical quantities.
- Model parameters.
- Synthetic records.
- Experiment configurations.
- Calculated results.
- Visualization data.

### Reproducibility

Where deterministic generation is used, identical inputs and random seeds should produce reproducible synthetic scenarios.

### Transparency

Model assumptions and data provenance should remain accessible to users.

---

# 6. Application Architecture

## 6.1 Frontend technology

The application is built around:

- React.
- TypeScript.
- Vite.
- Component-based UI development.
- Client-side scientific calculations.
- Interactive data visualization.
- Local experiment persistence.

## 6.2 Component architecture

A conceptual component structure:

```mermaid
flowchart TD
    ROOT["Application Root"]
    ROOT --> LAYOUT["Application Layout"]
    LAYOUT --> NAV["Navigation"]
    LAYOUT --> MAIN["Main Content"]
    LAYOUT --> PANEL["Contextual Panels"]

    MAIN --> DASH["Dashboard"]
    MAIN --> BH["Black-Hole Explorer"]
    MAIN --> HAWK["Hawking Lab"]
    MAIN --> COS["Cosmology"]
    MAIN --> BIN["Binary Diagnostics"]
    MAIN --> DISC["Discovery Studio"]

    BH --> INPUT["Parameter Controls"]
    BH --> RESULT["Calculation Results"]
    BH --> VIS["Visualization"]

    HAWK --> INPUT2["Mass and Environment Inputs"]
    HAWK --> CALC["Physics Calculator"]
    HAWK --> CHART["Temperature and Power Charts"]

    DISC --> SCENARIO["Scenario Generator"]
    DISC --> COMPARE["Comparison Interface"]
    DISC --> EXPORT["Export Interface"]
```

## 6.3 Domain boundaries

The following boundaries keep the application maintainable:

| Layer | Responsibility |
|---|---|
| UI | Rendering and interaction |
| State | Current selections and user configuration |
| Domain | Scientific calculations |
| Data | Constants, synthetic records, and configuration |
| Services | Persistence and export |
| Visualization | Charts, diagrams, and scientific displays |

## 6.4 Example calculation contract

```ts
export interface BlackHoleParameters {
  massSolar: number;
  model: "schwarzschild";
}

export interface BlackHoleMetrics {
  schwarzschildRadiusMeters: number;
  hawkingTemperatureKelvin: number;
  hawkingPowerWatts: number;
  evaporationLifetimeSeconds: number;
}

export interface ScientificModelResult {
  inputs: BlackHoleParameters;
  outputs: BlackHoleMetrics;
  assumptions: string[];
  dataClassification: "THEORETICAL_MODEL";
}
```

The contract makes the distinction between input parameters and calculated quantities explicit.

---

# 7. Black-Hole Physics Engine

## 7.1 Overview

The physics engine is the mathematical foundation of Horizon Lab.

It provides the core calculations needed to investigate idealized Schwarzschild black holes.

The engine connects user-configured mass values to physical quantities.

## 7.2 Schwarzschild radius

The Schwarzschild radius is calculated using:

\[
r_s = \frac{2GM}{c^2}
\]

The application expresses mass in solar masses for user convenience and converts it into kilograms for calculation.

\[
M = M_{\odot} \times M_{\mathrm{solar}}
\]

Where:

\[
M_{\odot} \approx 1.98847 \times 10^{30}\ kg
\]

## 7.3 Hawking temperature

\[
T_H = \frac{\hbar c^3}{8\pi G M k_B}
\]

This calculation demonstrates the inverse relationship between mass and temperature.

## 7.4 Hawking power

For the simplified idealized model:

\[
P_H =
\frac{\hbar c^6}{15360\pi G^2M^2}
\]

This expression represents an idealized evaporation-power relationship.

Real black-hole emission calculations can involve additional effects, including particle species, greybody factors, spin, and environmental conditions.

## 7.5 Evaporation lifetime

\[
t_{\mathrm{evap}} =
\frac{5120\pi G^2M^3}{\hbar c^4}
\]

This expression is a simplified theoretical lifetime.

It should not be interpreted as a complete prediction for an astrophysical black hole in a realistic environment.

## 7.6 Calculation pipeline

```mermaid
flowchart TD
    A["User Enters Black-Hole Mass"]
    B["Validate Input"]
    C["Convert Solar Masses to Kilograms"]
    D["Calculate Schwarzschild Radius"]
    E["Calculate Hawking Temperature"]
    F["Calculate Idealized Hawking Power"]
    G["Calculate Idealized Evaporation Lifetime"]
    H["Format Scientific Notation"]
    I["Generate Result Object"]
    J["Render Dashboard and Charts"]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I --> J
```

## 7.7 Numerical safeguards

The physics layer should validate:

- Mass is finite.
- Mass is greater than zero.
- Inputs do not exceed supported numerical ranges.
- Outputs are finite.
- Unit conversions are explicit.
- Extremely large and small values are formatted safely.

## 7.8 Scientific notation

Because black-hole calculations can span many orders of magnitude, Horizon Lab uses scientific notation for appropriate outputs.

For example:

\[
1.25 \times 10^{-8}
\]

is more readable than a long decimal representation.

The interface should display units alongside every numerical result.

---

# 8. Hawking Radiation Laboratory

## 8.1 Purpose

The Hawking Radiation Laboratory is the central educational module.

It allows users to investigate the theoretical relationship between black-hole mass and thermal behaviour.

## 8.2 Key variables

The module investigates:

- Black-hole mass.
- Hawking temperature.
- Idealized radiated power.
- Idealized evaporation lifetime.
- Schwarzschild radius.
- Environmental temperature comparisons.

## 8.3 Interactive exploration

Users can change the black-hole mass and inspect how the model changes.

The interface connects numerical outputs with visual representations.

A mass increase produces:

- A larger Schwarzschild radius.
- A lower Hawking temperature.
- Lower idealized Hawking power.
- A longer idealized evaporation timescale.

## 8.4 Mass comparison

The laboratory can compare multiple example mass scales:

| Example object | Approximate mass scale |
|---|---:|
| Small theoretical black hole | Model-defined |
| Stellar-mass black hole | Several solar masses |
| Intermediate-mass black hole | Thousands of solar masses |
| Supermassive black hole | Millions to billions of solar masses |

These categories are explanatory examples, not observational classifications of every object.

## 8.5 CMB comparison

The cosmic microwave background has a present-day temperature of approximately:

\[
T_{\mathrm{CMB}} \approx 2.725\ K
\]

A comparison between Hawking temperature and the CMB provides an educational way to understand why the theoretical Hawking temperature of large astrophysical black holes is extraordinarily low.

The comparison is not a complete model of black-hole thermodynamics in a cosmological environment.

## 8.6 Laboratory data flow

```mermaid
flowchart LR
    MASS["Mass Control"]
    MODEL["Schwarzschild Model"]
    TEMP["Temperature"]
    POWER["Power"]
    LIFE["Lifetime"]
    RADIUS["Radius"]
    CHARTS["Scientific Charts"]
    SUMMARY["Interpretation Panel"]

    MASS --> MODEL
    MODEL --> TEMP
    MODEL --> POWER
    MODEL --> LIFE
    MODEL --> RADIUS

    TEMP --> CHARTS
    POWER --> CHARTS
    LIFE --> SUMMARY
    RADIUS --> SUMMARY
    CHARTS --> SUMMARY
```

## 8.7 Scientific limitation

Hawking radiation remains a theoretical prediction for astrophysical black holes; it has not been directly detected from an astrophysical black hole.

The laboratory therefore presents model calculations, not observational detections.

---

# 9. Supermassive Black-Hole Explorer

## 9.1 Purpose

The Supermassive Black-Hole Explorer provides a visual environment for investigating large black-hole masses and their characteristic scales.

The module emphasizes the relationship between mass, radius, temperature, and evaporation timescale.

## 9.2 Exploration dimensions

Users can explore:

- Mass on a logarithmic scale.
- Schwarzschild radius.
- Theoretical Hawking temperature.
- Idealized power.
- Idealized evaporation lifetime.
- Comparisons between selected scenarios.

## 9.3 Logarithmic scales

Black-hole mass spans a very large range.

A logarithmic axis makes it possible to compare values across many orders of magnitude.

For example:

\[
\log_{10}(M)
\]

allows a visual comparison between masses that would otherwise be difficult to display on a linear axis.

## 9.4 Visual interpretation

The explorer is designed to make the following patterns visible:

```mermaid
flowchart TD
    A["Increase Black-Hole Mass"]
    A --> B["Increase Schwarzschild Radius"]
    A --> C["Decrease Hawking Temperature"]
    A --> D["Decrease Idealized Hawking Power"]
    A --> E["Increase Idealized Evaporation Lifetime"]

    B --> F["Larger Characteristic Horizon Scale"]
    C --> G["Colder Theoretical Hawking Spectrum"]
    D --> H["Lower Idealized Emission Power"]
    E --> I["Longer Theoretical Timescale"]
```

## 9.5 Visual design principles

The explorer uses:

- A dark observatory-inspired environment.
- Clear numerical indicators.
- High-contrast scientific charts.
- Interactive parameter controls.
- Distinct units and labels.
- Responsive layouts.

The objective is to create an immersive experience without compromising numerical readability.

---

# 10. Cosmology and Counterfactual Cosmos

## 10.1 Overview

Counterfactual Cosmos is a simplified cosmology exploration module.

It provides an environment for comparing modelled expansion histories.

Users can explore how changes in cosmological parameters influence a simplified expansion-rate curve.

## 10.2 Hubble parameter

A common flat ΛCDM expression is:

\[
H(z) = H_0
\sqrt{
\Omega_m(1+z)^3 + \Omega_\Lambda
}
\]

Where:

| Symbol | Meaning |
|---|---|
| \(H(z)\) | Expansion rate at redshift \(z\) |
| \(H_0\) | Present-day Hubble parameter |
| \(\Omega_m\) | Matter density parameter |
| \(\Omega_\Lambda\) | Cosmological constant density parameter |
| \(z\) | Redshift |

This simplified expression assumes a flat matter-plus-cosmological-constant model and omits radiation.

## 10.3 Model comparison

Counterfactual Cosmos supports comparison between configured scenarios.

Examples include:

- Baseline expansion history.
- Increased matter density.
- Changed cosmological constant contribution.
- Alternative educational parameter configurations.

These scenarios are model comparisons, not discoveries about the actual universe.

## 10.4 Workflow

```mermaid
flowchart TD
    A["Select Cosmological Baseline"]
    B["Configure Model Parameters"]
    C["Generate Redshift Values"]
    D["Calculate H(z)"]
    E["Create Expansion Curve"]
    F["Compare Scenarios"]
    G["Inspect Differences"]
    H["Export Comparison"]

    A --> B --> C --> D --> E --> F --> G --> H
```

## 10.5 Interpretation

The module helps users understand how cosmological parameters influence the predicted expansion rate.

It does not replace a full cosmological inference pipeline.

---

# 11. Binary Black-Hole Diagnostics

## 11.1 Overview

Binary black-hole systems provide an opportunity to investigate the interaction of two compact gravitational objects.

Horizon Lab includes a simplified binary diagnostics module for comparing configured binary-system scenarios.

## 11.2 Example parameters

A binary scenario can contain:

- Primary mass.
- Secondary mass.
- Mass ratio.
- Total mass.
- Symmetric mass ratio.
- Separation parameter.
- Scenario label.

## 11.3 Mass ratio

The mass ratio can be represented as:

\[
q = \frac{m_2}{m_1}
\]

where:

\[
m_1 \geq m_2
\]

Therefore:

\[
0 < q \leq 1
\]

## 11.4 Total mass

\[
M_{\mathrm{total}} = m_1 + m_2
\]

## 11.5 Symmetric mass ratio

\[
\eta = \frac{m_1m_2}{(m_1+m_2)^2}
\]

This quantity is useful in descriptions of binary systems and gravitational-wave modelling.

## 11.6 Diagnostics workflow

```mermaid
flowchart TD
    A["Create Binary Scenario"]
    B["Enter Primary Mass"]
    C["Enter Secondary Mass"]
    D["Validate Mass Ordering"]
    E["Calculate Total Mass"]
    F["Calculate Mass Ratio"]
    G["Calculate Symmetric Mass Ratio"]
    H["Generate Diagnostic Summary"]
    I["Compare Binary Scenarios"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
    G --> H
    H --> I
```

## 11.7 Scientific boundaries

The binary diagnostics are not a complete numerical-relativity simulation.

They do not independently solve Einstein's field equations for a merger.

Where simplified assumptions are used, the interface should make them explicit.

---

# 12. Synthetic Population Generator

## 12.1 Purpose

The Synthetic Population Generator creates configurable populations of black-hole records.

It supports educational exploration of distributions and relationships between physical properties.

## 12.2 Why synthetic populations?

A synthetic population allows users to explore how a model behaves across many parameter combinations.

It can help demonstrate:

- Mass distributions.
- Radius distributions.
- Temperature distributions.
- Relationships between physical quantities.
- Scenario clustering.
- Outlier behaviour.
- Sensitivity to parameter choices.

Synthetic populations must not be mistaken for real astronomical catalogues.

## 12.3 Population record

A conceptual record may include:

```ts
interface SyntheticBlackHole {
  id: string;
  label: string;
  massSolar: number;
  schwarzschildRadiusMeters: number;
  hawkingTemperatureKelvin: number;
  hawkingPowerWatts: number;
  evaporationLifetimeSeconds: number;
  populationGroup: string;
  seed: number;
  dataClassification: "SYNTHETIC";
}
```

## 12.4 Generation pipeline

```mermaid
flowchart TD
    A["Population Configuration"]
    B["Choose Record Count"]
    C["Choose Mass Distribution"]
    D["Set Random Seed"]
    E["Generate Synthetic Masses"]
    F["Run Physics Calculations"]
    G["Attach Metadata"]
    H["Validate Records"]
    I["Build Population"]
    J["Visualize Distribution"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J
```

## 12.5 Distribution visualization

Potential visualizations include:

- Mass histogram.
- Radius distribution.
- Temperature versus mass.
- Power versus mass.
- Lifetime versus mass.
- Population group comparisons.

## 12.6 Reproducibility

A deterministic seed can be used to reproduce the same synthetic population.

The seed should be stored with the experiment configuration.

This makes it possible to reproduce a scenario without representing the resulting records as observations.

## 12.7 Data provenance

Every generated record should carry an explicit synthetic-data classification.

Recommended label:

`SYNTHETIC MODEL OUTPUT — NOT AN ASTRONOMICAL OBSERVATION`

---

# 13. Experiment Candidate Selector

## 13.1 Purpose

The Experiment Candidate Selector provides a transparent mechanism for ranking candidate experiment configurations.

It is intended as an educational decision-support tool.

## 13.2 Scoring approach

The candidate selector uses a reciprocal-distance scoring concept.

For a candidate with distance \(d\) from a configured target:

\[
S(d) = \frac{1}{1+d}
\]

A smaller distance produces a larger score.

This is a transparent heuristic, not Bayesian information gain.

## 13.3 Candidate workflow

```mermaid
flowchart TD
    A["Define Target Configuration"]
    B["Generate Candidate Experiments"]
    C["Calculate Candidate Distance"]
    D["Apply Reciprocal-Distance Score"]
    E["Sort Candidates"]
    F["Display Ranked Results"]
    G["Inspect Candidate Assumptions"]
    H["Select Candidate for Further Exploration"]

    A --> B --> C --> D --> E --> F --> G --> H
```

## 13.4 Why transparency matters

Users should be able to inspect:

- The target configuration.
- The distance calculation.
- The scoring function.
- The ranking.
- The assumptions.
- The limits of the heuristic.

A numerical score is not automatically evidence of scientific importance.

The candidate selector should not be described as an AI-discovered experiment or a validated optimal experimental-design system.

---

# 14. Scenario Lab and Discovery Studio

## 14.1 Scenario Lab

Scenario Lab provides a structured environment for configuring and comparing theoretical scenarios.

A scenario represents a set of model inputs and associated outputs.

Example scenario categories:

- Stellar-mass black hole.
- Supermassive black hole.
- Extreme-mass comparison.
- Hawking temperature comparison.
- CMB temperature comparison.
- Binary black-hole configuration.
- Cosmological expansion scenario.

## 14.2 Scenario lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Configured
    Configured --> Running
    Running --> Completed
    Running --> Failed
    Failed --> Configured
    Completed --> Saved
    Saved --> Compared
    Compared --> Exported
    Exported --> [*]
```

## 14.3 Scenario comparison

Users can compare two or more scenarios.

A comparison should include:

- Scenario name.
- Model type.
- Input parameters.
- Calculated values.
- Unit labels.
- Assumptions.
- Data classification.

## 14.4 Discovery Studio

Discovery Studio brings the research workflow together.

It provides a workspace for generating scenarios, examining results, and organizing discoveries.

The intended experience is:

1. Formulate a question.
2. Select a model.
3. Configure an experiment.
4. Generate results.
5. Compare alternatives.
6. Record observations.
7. Export the experiment.

## 14.5 Example research question

**How does increasing black-hole mass affect the relationship between Schwarzschild radius and Hawking temperature?**

The user can create several mass configurations and compare their calculated results.

The application then visualizes the relationship between mass, radius, and temperature.

---

# 15. AI Tutor and AI Director

## 15.1 AI Tutor

The AI Tutor is an educational explanation layer.

Its purpose is to help users understand the concepts and relationships represented in Horizon Lab.

Example questions:

- What is an event horizon?
- Why does Hawking temperature decrease as mass increases?
- What is the Schwarzschild radius?
- Why is Hawking radiation difficult to observe?
- What is the difference between a stellar-mass and supermassive black hole?
- What does the CMB comparison tell us?
- What assumptions are used in the evaporation calculation?

## 15.2 Tutor design principles

The tutor should:

- Explain equations in accessible language.
- Define unfamiliar scientific terms.
- Connect explanations to current model inputs.
- Distinguish theoretical predictions from observations.
- Avoid presenting synthetic data as real.
- Explain assumptions and limitations.
- Encourage users to test relationships in the application.

## 15.3 AI Tutor interaction flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Tutor Interface
    participant Context as Scientific Context
    participant Tutor as Explanation Engine
    participant Output as Response Renderer

    User->>UI: Ask scientific question
    UI->>Context: Retrieve relevant model context
    Context->>Tutor: Provide concepts and parameters
    Tutor->>Tutor: Compose explanation
    Tutor->>Output: Return educational response
    Output->>User: Display explanation
```

## 15.4 AI Director

AI Director provides guided navigation through the application.

It helps users discover relevant modules and construct an exploration sequence.

For example:

```mermaid
flowchart TD
    A["User Wants to Understand Hawking Radiation"]
    A --> B["Open Hawking Radiation Lab"]
    B --> C["Explore Mass-Temperature Relationship"]
    C --> D["Compare Different Mass Scales"]
    D --> E["Inspect CMB Temperature"]
    E --> F["Open Scenario Lab"]
    F --> G["Save and Compare Results"]
```

## 15.5 Educational guardrails

The tutor should never imply that:

- A theoretical calculation is a direct detection.
- A synthetic record represents a real black hole.
- A simplified model includes every astrophysical effect.
- A scenario score establishes scientific truth.
- A visualization is observational evidence.

---

# 16. Data Architecture

## 16.1 Data categories

Horizon Lab uses several conceptually distinct categories of data.

| Category | Description |
|---|---|
| Physical constants | Values used in scientific calculations |
| User inputs | Parameters entered by the user |
| Model outputs | Values calculated from physical models |
| Synthetic data | Generated records for educational exploration |
| Scenario metadata | Experiment configurations and labels |
| Interaction traces | Recorded application interactions |
| Saved experiments | User-created experiment records |

## 16.2 Data flow

```mermaid
flowchart TD
    INPUT["User Inputs"]
    CONFIG["Configuration"]
    ENGINE["Scientific Engine"]
    RESULTS["Calculated Results"]
    VIS["Visualization Layer"]
    STORAGE["Local Storage"]
    EXPORT["Export Service"]

    INPUT --> CONFIG
    CONFIG --> ENGINE
    ENGINE --> RESULTS
    RESULTS --> VIS
    RESULTS --> STORAGE
    STORAGE --> EXPORT
    RESULTS --> EXPORT
```

## 16.3 Data classification

Every scientific result should be interpretable in terms of its origin.

Recommended classifications:

| Classification | Meaning |
|---|---|
| `THEORETICAL_MODEL` | Calculated using a theoretical model |
| `SYNTHETIC` | Generated for exploration |
| `USER_CONFIGURED` | Created from user-selected parameters |
| `REFERENCE_CONSTANT` | A scientific constant or reference value |
| `OBSERVATIONAL` | Reserved for properly sourced observational records |

The presence of an `OBSERVATIONAL` classification must never be used without an actual traceable source.

## 16.4 Local persistence

The application includes local experiment storage.

Saved experiment records should preserve:

- Experiment identifier.
- Scenario name.
- Model type.
- Inputs.
- Outputs.
- Creation time.
- Assumptions.
- Data classification.
- Random seed, when applicable.

## 16.5 Example experiment object

```ts
interface ExperimentRecord {
  id: string;
  name: string;
  createdAt: string;

  modelType:
    | "SCHWARZSCHILD"
    | "HAWKING"
    | "COSMOLOGY"
    | "BINARY";

  parameters: Record<string, number | string | boolean>;

  results: Record<string, number | string>;

  assumptions: string[];

  dataClassification:
    | "THEORETICAL_MODEL"
    | "SYNTHETIC"
    | "USER_CONFIGURED";
}
```

## 16.6 Persistence principles

Local persistence should:

- Avoid unnecessary data duplication.
- Handle invalid or outdated stored records.
- Support clearing user-created experiment data.
- Preserve scientific metadata.
- Avoid silently converting synthetic records into observational records.

---

# 17. Visualization and User Experience

## 17.1 Visual identity

Horizon Lab uses a premium scientific-observatory visual language.

The interface is designed to feel like a modern computational astrophysics workstation.

The visual system prioritizes:

- Deep-space backgrounds.
- High-contrast typography.
- Scientific chart readability.
- Clear parameter controls.
- Subtle motion.
- Distinct data categories.
- Consistent information hierarchy.

## 17.2 Suggested design tokens

| Token | Suggested value | Purpose |
|---|---|---|
| Background | `#070B18` | Main application background |
| Surface | `#10182B` | Panels and cards |
| Elevated surface | `#17223A` | Interactive elements |
| Primary accent | `#7C6CFF` | Main actions |
| Secondary accent | `#36C9E8` | Scientific highlights |
| Warm accent | `#F5A65B` | Secondary data series |
| Success | `#39C98A` | Successful operations |
| Text primary | `#F4F6FF` | Main text |
| Text secondary | `#A7B1CA` | Supporting text |

These values form a suggested design system and can be adjusted to match the final implementation.

## 17.3 Dashboard design

The dashboard provides a high-level overview of the research environment.

It should surface:

- Current experiment.
- Recent scenarios.
- Key calculated quantities.
- Available modules.
- Scientific learning progress.
- Saved experiments.
- Discovery shortcuts.

## 17.4 Chart design

Scientific charts should prioritize accurate representation.

Every chart should provide:

- A descriptive title.
- X-axis label.
- Y-axis label.
- Units.
- Legend when needed.
- Appropriate numerical scaling.
- Clear tooltips.
- Data classification.
- A short interpretation.

## 17.5 Accessibility

The application should support:

- Keyboard navigation.
- Visible focus indicators.
- Sufficient color contrast.
- Descriptive labels.
- Screen-reader-friendly controls.
- Reduced-motion preferences.
- Responsive text.
- Non-color indicators for important states.

## 17.6 Responsive experience

The application is designed for desktop, tablet, and mobile screen sizes.

Desktop prioritizes multi-panel scientific exploration.

Tablet adapts the layout into stacked or reduced-column workspaces.

Mobile prioritizes the most important controls, numerical results, and visualizations.

---

# 18. Installation and Development

## 18.1 Requirements

Recommended development environment:

- Node.js.
- npm.
- Git.
- A modern browser.
- A code editor such as Visual Studio Code.

## 18.2 Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/horizon-lab-lovable.git

cd horizon-lab-lovable
```

Replace `YOUR_USERNAME` with the GitHub account or organization that hosts the repository.

## 18.3 Install dependencies

```bash
npm install
```

## 18.4 Start the development server

```bash
npm run dev
```

Vite will provide a local development URL in the terminal.

## 18.5 Production build

```bash
npm run build
```

## 18.6 Preview the production build

```bash
npm run preview
```

## 18.7 Suggested repository organization

```text
horizon-lab-lovable/
│
├── public/
│   ├── favicon.svg
│   └── assets/
│
├── docs/
│   ├── assets/
│   ├── architecture/
│   ├── scientific-models/
│   └── diagrams/
│
├── src/
│   ├── components/
│   │   ├── layout/
│   │   ├── dashboard/
│   │   ├── charts/
│   │   ├── controls/
│   │   └── visualization/
│   │
│   ├── features/
│   │   ├── black-hole-explorer/
│   │   ├── hawking-lab/
│   │   ├── cosmology/
│   │   ├── binary-diagnostics/
│   │   ├── population-generator/
│   │   ├── scenario-lab/
│   │   ├── discovery-studio/
│   │   └── ai-tutor/
│   │
│   ├── physics/
│   │   ├── constants/
│   │   ├── schwarzschild/
│   │   ├── hawking/
│   │   ├── cosmology/
│   │   └── binary/
│   │
│   ├── data/
│   │   ├── synthetic/
│   │   ├── examples/
│   │   └── schemas/
│   │
│   ├── services/
│   │   ├── storage/
│   │   ├── export/
│   │   └── experiments/
│   │
│   ├── hooks/
│   ├── types/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
│
├── tests/
│   ├── physics/
│   ├── features/
│   └── integration/
│
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

This is a conceptual organization guide. Actual file locations should match the repository's implemented structure.

## 18.8 Development workflow

```mermaid
flowchart LR
    A["Clone Repository"]
    B["Install Dependencies"]
    C["Start Vite"]
    D["Develop Components"]
    E["Run Tests"]
    F["Build Application"]
    G["Preview Build"]
    H["Deploy"]

    A --> B --> C --> D --> E --> F --> G --> H
```

---

# 19. Testing, Validation, and Scientific Integrity

## 19.1 Testing philosophy

Scientific software requires more than visual correctness.

A calculator can render a beautiful result while producing an incorrect numerical value.

Horizon Lab therefore treats mathematical validation as an important part of application quality.

## 19.2 Physics tests

Core physics calculations should be tested independently of the UI.

Recommended tests include:

- Schwarzschild radius increases linearly with mass.
- Hawking temperature decreases as mass increases.
- Idealized Hawking power decreases as mass increases.
- Idealized evaporation lifetime increases with mass.
- Zero and negative mass inputs are rejected.
- Non-finite inputs are rejected.
- Unit conversions are consistent.

## 19.3 Relationship tests

For two masses \(M\) and \(2M\):

\[
r_s(2M) = 2r_s(M)
\]

\[
T_H(2M) = \frac{1}{2}T_H(M)
\]

\[
P_H(2M) = \frac{1}{4}P_H(M)
\]

\[
t_{\mathrm{evap}}(2M) = 8t_{\mathrm{evap}}(M)
\]

These scaling relationships are especially useful for testing the model implementation.

## 19.4 Cosmology tests

Recommended tests:

- The baseline model returns finite values.
- Redshift inputs are validated.
- Expansion-rate calculations preserve expected units.
- Parameter changes affect the curve consistently.
- Invalid configurations produce understandable errors.

## 19.5 Synthetic data tests

Recommended tests:

- Record count matches the requested configuration.
- Generated masses remain within configured bounds.
- Identical seeds reproduce identical populations.
- Every record has a unique identifier.
- Every record carries synthetic-data metadata.
- Calculated values are finite and consistent with the physics engine.

## 19.6 Candidate selector tests

Recommended tests:

- Scores are finite for valid distances.
- Smaller distances produce larger scores.
- Ranking is deterministic for identical input.
- Candidate assumptions are accessible.
- The scoring method is identified as a heuristic.

## 19.7 Testing matrix

| Area | Validation target |
|---|---|
| Physics | Formula correctness |
| Units | Dimensional consistency |
| Inputs | Validation and error handling |
| Population | Determinism and metadata |
| Cosmology | Finite outputs and model behaviour |
| Binary diagnostics | Correct mass relationships |
| Candidate selector | Ranking consistency |
| Storage | Save and restore behaviour |
| Export | Output readability |
| UI | Interaction and responsive layout |
| Accessibility | Keyboard and contrast checks |

## 19.8 Example test pseudocode

```ts
describe("Schwarzschild model", () => {
  it("scales radius linearly with mass", () => {
    const first = calculateBlackHoleMetrics({
      massSolar: 10,
      model: "schwarzschild",
    });

    const second = calculateBlackHoleMetrics({
      massSolar: 20,
      model: "schwarzschild",
    });

    expect(
      second.schwarzschildRadiusMeters /
      first.schwarzschildRadiusMeters
    ).toBeCloseTo(2);
  });
});
```

The exact function and field names should match the implemented physics module.

## 19.9 Scientific integrity checklist

Before publishing a scientific visualization, verify:

- [ ] The equation is documented.
- [ ] Units are visible.
- [ ] Input assumptions are available.
- [ ] Output values are correctly labelled.
- [ ] Synthetic records are identified.
- [ ] Theoretical predictions are not called detections.
- [ ] Simplified models are identified as simplified.
- [ ] Charts use appropriate numerical scales.
- [ ] No observational claim is made without a traceable source.
- [ ] Limitations are accessible to the user.

---

# 20. Roadmap, Contributions, and References

## 20.1 Future development directions

Horizon Lab provides a foundation for additional scientific and educational modules.

Potential extensions include:

### Advanced black-hole models

- Kerr black-hole exploration.
- Rotational effects.
- Spin-dependent horizon properties.
- More complete thermodynamic comparisons.

### Improved Hawking radiation modelling

- Greybody-factor educational visualizations.
- Particle-species comparisons.
- More detailed emission assumptions.
- Environmental temperature scenarios.

### Advanced cosmology

- Radiation contribution to expansion.
- Curvature scenarios.
- Additional expansion-history comparisons.
- Distance-redshift exploration.

### Gravitational-wave education

- Inspiral waveform demonstrations.
- Chirp mass exploration.
- Frequency evolution.
- Simplified merger visualizations.

### Research reproducibility

- Shareable experiment configurations.
- Expanded export formats.
- Model version metadata.
- Dataset provenance manifests.
- Reproducible scenario bundles.

These are possible future directions, not claims that every extension is already implemented.

## 20.2 Contributing

Contributions are welcome from developers, educators, and people interested in computational astrophysics.

A useful contribution should include:

1. A clear description of the problem or feature.
2. The scientific or technical motivation.
3. Any equations or assumptions involved.
4. Changes to relevant TypeScript types.
5. Tests for new scientific calculations.
6. Documentation updates.
7. A clear distinction between synthetic and observational information.

### Suggested contribution workflow

```mermaid
flowchart TD
    A["Fork Repository"]
    B["Create Feature Branch"]
    C["Implement Change"]
    D["Add or Update Tests"]
    E["Update Documentation"]
    F["Run Validation"]
    G["Open Pull Request"]
    H["Review and Merge"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Branch naming

Examples:

```text
feature/kerr-black-hole-explorer
feature/advanced-hawking-model
feature/gravitational-wave-lab
fix/physics-unit-conversion
docs/scientific-assumptions
test/population-reproducibility
```

## 20.3 Scientific references

The following references provide foundational background for the scientific ideas explored in Horizon Lab.

### Black-hole physics and Hawking radiation

1. Hawking, S. W. (1975). *Particle Creation by Black Holes*. Communications in Mathematical Physics, 43, 199–220.  
   https://doi.org/10.1007/BF02345020

2. Bekenstein, J. D. (1973). *Black Holes and Entropy*. Physical Review D, 7, 2333–2346.  
   https://doi.org/10.1103/PhysRevD.7.2333

3. Wald, R. M. (1984). *General Relativity*. University of Chicago Press.

4. Carroll, S. M. (2004). *Spacetime and Geometry: An Introduction to General Relativity*. Addison-Wesley.

### Cosmology

5. Planck Collaboration (2020). *Planck 2018 results. VI. Cosmological parameters*. Astronomy & Astrophysics, 641, A6.  
   https://doi.org/10.1051/0004-6361/201833910

6. NASA. *Cosmic Microwave Background*.  
   https://science.nasa.gov/universe/cosmic-microwave-background/

### Gravitational waves

7. LIGO Scientific Collaboration and Virgo Collaboration. *Gravitational-wave observations and scientific results*.  
   https://www.ligo.org/

8. LIGO Laboratory. *What are gravitational waves?*  
   https://www.ligo.caltech.edu/page/what-are-gw

These references provide scientific context. The application should not imply that every cited paper or external dataset is directly integrated into its calculations.

## 20.4 Important scientific disclaimer

Horizon Lab is an educational computational modelling platform.

Its idealized black-hole calculations use simplified theoretical assumptions. Its synthetic populations and generated scenarios are not astronomical observations.

Hawking radiation from astrophysical black holes has not been directly detected.

The Schwarzschild formulas presented here assume a non-rotating, uncharged black hole. More complete astrophysical models can require additional physics, including rotation, particle species, greybody factors, and environmental effects.

The application is not intended to replace peer-reviewed research, professional simulation software, or observational analysis.

## 20.5 License

Choose and add a repository license before public distribution.

For example, an MIT License may be appropriate if the project owner wants to permit broad reuse, modification, and redistribution subject to its terms.

Do not claim an open-source license until the corresponding license file has been added to the repository.

---

# Final Project Summary

Horizon Lab brings together theoretical astrophysics, interactive computation, scientific visualization, and guided learning in a single web application.

Its central experience is built around a deceptively simple question:

**What happens when we change the mass of a black hole?**

That question opens the door to a much larger exploration of gravity, quantum theory, temperature, entropy, cosmology, and the extreme scales of the universe.

By combining mathematical models with interactive experiments, synthetic populations, comparison tools, and educational explanations, Horizon Lab provides an accessible environment for investigating the physics of black holes.

The project is designed to make abstract scientific relationships tangible without losing sight of the assumptions and limitations behind the models.

<p align="center">
  <strong>HORIZON LAB</strong><br/>
  <em>Explore the event horizon. Investigate the physics. Model the invisible.</em>
</p>

<p align="center">
  🌌 Black Holes · Hawking Radiation · Cosmology · Computational Astrophysics
</p>
