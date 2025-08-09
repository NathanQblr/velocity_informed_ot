# Velocity-Informed Optimal Transport

## Quick Start & Installation

This repository provides a framework for learning velocity fields to solve optimal transport problems between probability distributions, with support for prior knowledge and regularization. The code is designed for research and experimentation in computational optimal transport, neural ODEs, and generative modeling.

**Main features:**
- Learn a correction velocity field using neural networks
- Integrate trajectories with RK4
- Bidirectional training and regularization
- Visualize results and metrics for several test cases

### Installation (with Poetry)

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/velocity_informed_ot.git
   cd velocity_informed_ot
   ```
2. Install dependencies with Poetry:
   ```bash
   poetry install
   ```
3. Activate the environment:
   ```bash
   poetry shell
   ```
4. Launch Jupyter Lab:
   ```bash
   poetry run jupyter lab
   ```

---

## Mathematical Problem and Numerical Choices

### 1. Mathematical Problem

The objective is to solve an **optimal transport** problem between two probability distributions \( p_0(x) \) and \( p_1(x) \) on \( \mathbb{R}^2 \), taking into account a prior velocity field \( v_{\text{prior}}(x) \).

We aim to estimate a correction velocity field \( v_{\text{ot}}(t, x) \) such that the density \( p(t, x) \) evolves according to the continuity equation:

\[
\frac{\partial p}{\partial t} + \nabla \cdot \left( (v_{\text{prior}}(x) + v_{\text{ot}}(t, x))\, p \right) = 0
\]

with initial and final conditions:

\[
p(0, x) = p_0(x), \qquad p(1, x) = p_1(x)
\]

The field \( v_{\text{ot}} \) must therefore "correct" the prior so that the particle trajectories connect \( p_0 \) to \( p_1 \).

### 2. Main Numerical Choices

- **Parameterization of \( v_{\text{ot}} \)**:  
  \( v_{\text{ot}}(t, x) \) is approximated by a neural network (MLP) taking time \( t \) and position \( x \) as input.

- **Trajectory Integration**:  
  Particle trajectories are integrated using the 4th order Runge-Kutta method (RK4) for better precision.

- **Loss Function**:  
  The loss combines:
  - A reconstruction error between the obtained final distribution and the target (using Maximum Mean Discrepancy, MMD).
  - A bidirectional term: ensuring consistency between forward trajectories (from \( p_0 \) to \( p_1 \)) and backward trajectories (from \( p_1 \) to \( p_0 \)).
  - Regularization on the norm of \( v_{\text{ot}} \) and its time derivative, computed on both forward and backward trajectories.

- **Early Stopping**:  
  Training stops automatically if the loss doesn't improve sufficiently, to prevent overfitting.

- **Testing and Visualization**:  
  Several cases are tested (translation, rotation, partial prior) to validate the method, with visualization of velocity fields and trajectories.

---

## Problème Mathématique et Choix Numériques

### 1. Problème Mathématique

L'objectif est de résoudre un problème de **transport optimal** entre deux distributions de probabilité \( p_0(x) \) et \( p_1(x) \) sur \( \mathbb{R}^2 \), en tenant compte d'un champ de vitesse prior \( v_{\text{prior}}(x) \).

On cherche à estimer un champ de vitesse de correction \( v_{\text{ot}}(t, x) \) tel que la densité \( p(t, x) \) évolue selon l'équation de continuité :

\[
\frac{\partial p}{\partial t} + \nabla \cdot \left( (v_{\text{prior}}(x) + v_{\text{ot}}(t, x))\, p \right) = 0
\]

avec les conditions initiale et finale :

\[
p(0, x) = p_0(x), \qquad p(1, x) = p_1(x)
\]

Le champ \( v_{\text{ot}} \) doit donc "corriger" le prior pour que la trajectoire des particules relie \( p_0 \) à \( p_1 \).

### 2. Choix Numériques Principaux

- **Paramétrisation de \( v_{\text{ot}} \)**:  
  \( v_{\text{ot}}(t, x) \) est approché par un réseau de neurones (MLP) prenant en entrée le temps \( t \) et la position \( x \).

- **Intégration des Trajectoires**:  
  Les trajectoires des particules sont intégrées par la méthode de Runge-Kutta d'ordre 4 (RK4) pour une meilleure précision.

- **Fonction de Perte**:  
  La perte combine :
  - Une erreur de reconstruction entre la distribution finale obtenue et la cible (via la Maximum Mean Discrepancy, MMD).
  - Un terme bidirectionnel : on impose que les trajectoires forward (de \( p_0 \) vers \( p_1 \)) et backward (de \( p_1 \) vers \( p_0 \)) soient cohérentes.
  - Une régularisation sur la norme de \( v_{\text{ot}} \) et sa dérivée temporelle, calculée sur les trajectoires forward et backward.

- **Early Stopping**:  
  L'entraînement s'arrête automatiquement si la perte ne s'améliore plus suffisamment, pour éviter le sur-apprentissage.

- **Tests et Visualisation**:  
  Plusieurs cas sont testés (translation, rotation, prior partiel) pour valider la méthode, avec visualisation des champs de vitesse et des trajectoires.
