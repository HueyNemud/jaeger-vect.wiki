# Repérer et vectoriser les lieux ponctuels symbolisés sur l'atlas d’Allemagne de Jäger

Ce guide explique comment vectoriser les **lieux** (villes, bourgs et autres lieux ponctuels) à partir des feuilles de l’**Atlas d’Allemagne de Jäger**, à l’aide du **plugin de vectorisation par rectangles** intégré au projet QGIS.

## Catégories de lieux à vectoriser

Dans la carte de Jäger, les lieux ponctuels, habités ou non, sont représentés par une gamme de symboles qui reprend les codes occidentaux de la cartographie à petite échelle des XVIII-XVIIIIe siècles.
Cette symbologie ne suffit cependant pas toujours à discriminer les lieux.
La graphie du toponyme gravé qui l'accompagne intervient également dans sa caractérisation.
On distingue trois grandes catégories de lieux ponctuels : 

1. **Les villes** sont représentées par une forme géométrique décrivant la "tache urbaine" cerclée de fortifications. Cette tache urbaine est normalement lavée en rouge, mais les omissions sont régulières.
La lettre d'une ville est **toujours en majuscules**.

Par exemple, la ville de Gerolstein :

<img width="530" height="159" alt="Ville de Gerolstein" src="https://github.com/user-attachments/assets/05ca9900-338d-4ee5-b5bf-f8201d031630" />


2. **Les bourgs** sont semblables aux villes, mais s'en distingue par leur **lettre en minuscules**.

Par exemple, le bourg de Pruym (aujourd'hui Prüm) : 

<img width="392" height="150" alt="image" src="https://github.com/user-attachments/assets/8880a334-3e10-4bd7-9fe7-a8e863830cfa" />
 

3. Tous les **autres lieux ponctuels humains**

Cette meta-catégorie regroupe tous les lieux ponctuels représentant des constructions humaines : moulins et autres bâtiments de production,  hameaux et villages, justices, etc.
Elle contient une grande diversité de symboles dont les caractéristiques graphiques varient au sein d'une même feuille de l'atlas.

Quelques exemples de ces symboles ponctuels : 
<img width="50" height="70" alt="image" src="https://github.com/user-attachments/assets/2a3701ef-eea2-4bd1-8422-b5828c6a697c" />
<img width="60" height="100" alt="image" src="https://github.com/user-attachments/assets/b3181557-e709-4a11-b59f-8ca309f66373" />
<img width="58" height="50" alt="image" src="https://github.com/user-attachments/assets/d9640b74-5abe-4ad6-bfd4-c06062e79fe9" />






L’objectif est de tracer **des rectangles englobants** autour des symboles de lieux visibles sur la carte historique, et de leur attribuer un **type**.

---

## 🎯 Principe général

* Chaque **lieu ponctuel** sur la carte est vectorisé par un **rectangle**
* Les rectangles sont stockés dans la couche **`Lieux`**
* Il existe **3 types de lieux** :

  * 🟥 **Ville**
  * 🟦 **Bourg**
  * ⚪ **Autre**
* Le **plugin à droite de l’écran** permet :

  * d’activer le dessin de rectangles
  * d’assigner ou modifier le type d’un rectangle existant

---

## 🧩 Interface de travail

### Éléments principaux de la GUI

* **Carte raster** : feuille scannée de l’Atlas de Jäger
* **Couche vectorielle** : `Lieux`
* **Plugin de vectorisation** (panneau droit) avec 3 boutons :

  * Ville
  * Bourg
  * Autre

📷 *Figure 1 – Vue générale du projet QGIS*
`[FIGURE À INSÉRER : vue d’ensemble du projet QGIS avec le plugin visible à droite]`

---

## 📂 La couche `Lieux`

La couche `Lieux` contient l’ensemble des rectangles vectorisés.

* Chaque entité = **1 lieu**
* Le type du lieu est stocké comme **attribut**
* Les rectangles sont affichés avec une **symbologie différente** selon le type

📷 *Figure 2 – Couche Lieux et catégories (Ville / Bourg / Autre)*
`[FIGURE À INSÉRER : panneau des couches avec Lieux dépliée]`

---

## ✏️ Dessiner un nouveau rectangle

### 1️⃣ Choisir le type de lieu

Dans le **plugin à droite**, cliquer sur l’un des boutons :

* 🟥 **Ville**
* 🟦 **Bourg**
* ⚪ **Autre**

➡️ Cela :

* active la **vectorisation**
* définit le **type** qui sera attribué aux nouveaux rectangles

📷 *Figure 3 – Boutons du plugin de vectorisation*
`[FIGURE À INSÉRER : zoom sur le plugin à droite avec les trois boutons]`

---

### 2️⃣ Démarrer le dessin du rectangle

Sur la carte :

1. **Clic droit** → point de départ du rectangle
2. Déplacer la souris pour ajuster la taille

⚠️ Le rectangle doit :

* **englober entièrement le symbole du lieu**
* inclure une **petite marge** (ne pas coller trop serré)

📷 *Figure 4 – Début du tracé du rectangle*
`[FIGURE À INSÉRER : rectangle en cours de dessin]`

---

### 3️⃣ Finaliser le rectangle

* **Clic gauche** → fin du tracé
* Le rectangle est automatiquement :

  * ajouté à la couche `Lieux`
  * associé au type sélectionné (Ville / Bourg / Autre)

📷 *Figure 5 – Rectangle finalisé autour d’un lieu*
`[FIGURE À INSÉRER : rectangle terminé autour d’un symbole]`

---

## 🔁 Modifier le type d’un rectangle existant

Il est possible de corriger ou changer le type d’un rectangle déjà créé.

### Procédure

1. Cliquer sur le bouton du **type souhaité** dans le plugin
2. Maintenir la touche **CTRL gauche**
3. **Cliquer sur le rectangle** à modifier

➡️ Le rectangle prend immédiatement le nouveau type.

📷 *Figure 6 – Changement de type avec CTRL + clic*
`[FIGURE À INSÉRER : rectangle sélectionné avec changement de couleur]`

---

## ✅ Bonnes pratiques de vectorisation

✔️ Toujours **englober entièrement** le symbole
✔️ Laisser une **marge homogène** autour des lieux
✔️ Être **cohérent** dans la taille des rectangles pour un même type
✔️ Vérifier le **type sélectionné** avant de dessiner
✔️ Corriger les erreurs immédiatement (CTRL + clic)

---

## 🚫 Erreurs courantes à éviter

❌ Rectangle trop petit (symbole coupé)
❌ Rectangle trop grand (englobe plusieurs lieux)
❌ Mauvais type sélectionné
❌ Oublier d’activer le bon bouton du plugin

---

## 💾 Sauvegarde

* Sauvegarder régulièrement le projet QGIS.
