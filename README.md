# Modélisation en épidémiologie

## Application du modèle MSEIR à la rougeole

Master 2 Mathématiques et Applications  
Parcours Simulation Numérique pour la Santé (SNS)  
Université de Rennes

**Auteur :** Beining SAN

**Accès rapide au projet**

[📄 Rapport PDF](Rapport_de_projet_d_Epidem_SAN_Beining.pdf) |
[📊 Consulter le notebook en ligne](https://beiningsan.github.io/Modelisation-en-Epidemiologie/Projet-de-Epidem-Beining-SAN.html) |
[💻 Code source R Markdown](Projet%20de%20Epidem%20Beining%20SAN.Rmd)

## 1. Objectif du projet

L'objectif de ce projet est d'étudier deux extensions du modèle SIR et de les combiner dans un modèle MSEIR appliqué à la transmission de la rougeole.

Nous étudions notamment l'influence des taux de transmission et de guérison sur le nombre de reproduction de base et sur le pic épidémique.

## 2. Modèles étudiés

| Modèle | Description |
|--------|-------------|
| SEIR | Prise en compte de la période de latence |
| MSIR | Prise en compte de l'immunité maternelle |
| MSEIR | Combinaison des deux extensions avec dynamique démographique |

### Schéma compartimental du modèle MSEIR

<p align="center">
  <img src="images/schema_MSEIR.png" width="650" alt="Schéma compartimental du modèle MSEIR">
</p>

<p align="center">
  <em>Modèle MSEIR d'après Osman et al. (2019).</em>
</p>

## 3. Méthodes mathématiques et numériques

- Modélisation compartimentale
- Systèmes d'équations différentielles ordinaires
- Passage des effectifs aux proportions
- Calcul du nombre de reproduction de base
- Détermination du pic épidémique
- Résolution numérique par la méthode LSODA
- Analyse de sensibilité aux paramètres

Le nombre de reproduction de base du système en proportions est donné par :

$$
\mathcal{R}_0 =
\frac{\beta\delta}{(\delta+b)(\gamma+b)}
$$

## 4. Résultats principaux

### Évolution des compartiments

<p align="center">
  <img src="images/evolution_MSEIR.png" width="850" alt="Évolution des compartiments du modèle MSEIR">
</p>

<p align="center">
  <em>Évolution des effectifs (à gauche) et des proportions (à droite) du modèle MSEIR.</em>
</p>

### Comparaison des scénarios

| Scénario | R₀ | Proportion maximale d'individus infectieux | Temps du pic |
|----------|-----|-------------------------------------------|--------------|
| Référence | 16,6102 | 3,466 % | 613 |
| Diminution de β | 0,1661 | 0,100 % | 0 |
| Augmentation de γ | 0,7796 | 0,100 % | 0 |

Les simulations montrent qu'une diminution du taux de transmission ou une augmentation du taux de guérison entraîne une diminution de R₀.

Lorsque la population totale varie, le maximum de la proportion d'individus infectieux ne coïncide pas nécessairement avec celui de leur effectif.

## 5. Environnement de travail

- R
- RStudio
- R Markdown

### Packages utilisés

- deSolve
- knitr
- rmarkdown

## 6. Fichiers du projet

| Fichier | Description |
|---------|-------------|
| [Rapport PDF](Rapport_de_projet_d_Epidem_SAN_Beining.pdf) | Étude mathématique et analyse des résultats |
| [Notebook R Markdown](Projet%20de%20Epidem%20Beining%20SAN.Rmd) | Code source des simulations numériques |
| [Version HTML](https://beiningsan.github.io/Modelisation-en-Epidemiologie/Projet-de-Epidem-Beining-SAN.html) | Consultation en ligne des résultats et des graphiques |

## 7. Référence principale

Osman et al. (2019). *Simple MSEIR Model for Measles Transmission*. Asian Research Journal of Mathematics, 12(3), 1–11.
