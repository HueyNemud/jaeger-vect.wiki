# Repérer et vectoriser les lieux ponctuels symbolisés sur l'atlas d’Allemagne de Jäger

Ce guide explique comment vectoriser les **lieux** (villes, bourgs et autres lieux ponctuels) à partir des feuilles de l’**Atlas d’Allemagne de Jäger**, à l’aide du **plugin de vectorisation par rectangles** intégré au projet QGIS.

L’objectif est de tracer **des rectangles englobants** autour des symboles de lieux visibles sur la carte, et de leur attribuer un **type**.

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

## 🎯 Le projet QGIS de vectorisation

Ouvrir dans QGIS le projet `vectorisation.qgz` pour initialiser l'interface de travail.

### 🧩 Interface de travail

Le projet QGIS est composé de **trois principales couches de données** et d'un **plugin de vectorisation**.

#### Couches de données

1. Couche vectorielle `Lieux`

Il s'agit de la couche de travail principale dans laquelle seront stockés les lieux ponctuels vectorisés.

Chaque lieu est représenté géométriquement par un **rectangle englobant son symbole**.
Les rectangles sont affichés avec une couleur différente selon le type de lieu : ville, bourg, ou autre.

Les données de cette couche sont hébergées sur la base de données en ligne Geohistoricaldata.
Une connexion internet est nécessaire pour l'afficher et intéragir avec.

2. Couche vectorielle `zones de saisie`

...

3. Groupe `Feuilles`

Ce groupe contient l'image non-géoréférencée de la feuille n°XXXIX de l'atlas.

#### Plugin de vectorisation

Présent à droite de la zone cartogrphique principale de QGIS, le plugin `Jäger Vectorizer` affiche trois boutons : "Ville", "Bourg" et "Autre"


## 🎯 Principe général de la vecrorisation

1. Chaque lieu ponctuel sur la carte doit être vectorisé en **dessinant un rectangle englobant le symbole**.
2. Le plugin Jäger Vectorizer permet d'activer avec un seul bouton l'outil QGIS pour dessiner des entités géographiques rectangulaires et d'affecter à ces entités le type correspondant au bouton.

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


### 4 Sauvegarder les données

Cliquez sur le bouton `sauvegarder les données` pour écrire la nouvelle entité dans la base de données Geohistoricaldata.

---

## 🔁 Modifier le type d’un rectangle existant

1. Cliquer sur le bouton du **type souhaité** dans le plugin
2. Maintenir la touche **CTRL gauche**
3. **Cliquer sur le rectangle** à modifier
4. Sauvegarder les données pour écrire la modification dans la base de données Geohistoricaldata.

➡️ Le rectangle prend immédiatement le nouveau type.

📷 *Figure 6 – Changement de type avec CTRL + clic*
`[FIGURE À INSÉRER : rectangle sélectionné avec changement de couleur]`


##  Supprimer un rectangle existant

1. Activer l'outil de sélection d'entité de QGIS 
2. Cliquer sur le rectangle à supprimer. Il sera alors surligné en jaune pour montrer qu'il est bien sélectionné.
3. Presser la touche `del` ou cliquer sur l'outil `supprimer l'entité` pour détruire le rectangle.
4. Sauvegarder les données pour écrire la modification dans la base de données Geohistoricaldata.


## ✅ Bonnes pratiques de vectorisation

✔️ Toujours **englober entièrement** le symbole

✔️ Être **cohérent** dans la taille des rectangles pour un même type

✔️ Vérifier le **type sélectionné** avant de dessiner

✔️ Corriger les erreurs immédiatement (CTRL + clic)

---

## 🚫 Erreurs courantes à éviter

❌ Rectangle trop petit (symbole coupé)
❌ Mauvais type sélectionné

---

## 💾 Sauvegarde

* Sauvegarder régulièrement le projet QGIS.
