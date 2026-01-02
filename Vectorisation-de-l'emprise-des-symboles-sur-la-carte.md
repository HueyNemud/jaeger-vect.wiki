# A. Repérer et vectoriser les lieux ponctuels symbolisés sur l'atlas d’Allemagne de Jäger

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
 

3. Tous les **autres lieux ponctuels**

Cette meta-catégorie regroupe tous les lieux ponctuels représentant des constructions humaines : moulins et autres bâtiments de production,  hameaux et villages, justices, etc.
Elle contient une grande diversité de symboles dont les caractéristiques graphiques varient au sein d'une même feuille de l'atlas.

Quelques exemples de ces symboles ponctuels : 
<img width="50" height="70" alt="image" src="https://github.com/user-attachments/assets/2a3701ef-eea2-4bd1-8422-b5828c6a697c" />
<img width="60" height="100" alt="image" src="https://github.com/user-attachments/assets/b3181557-e709-4a11-b59f-8ca309f66373" />
<img width="58" height="50" alt="image" src="https://github.com/user-attachments/assets/d9640b74-5abe-4ad6-bfd4-c06062e79fe9" />

## 🎯 Le projet QGIS de vectorisation

Ouvrir dans QGIS le projet `vectorisation.qgz` pour initialiser l'interface de travail.

### 🧩 Interface de travail

📷 *Figure A.1 : interface QGIS de travail*

<img width="987" height="682" alt="image" src="https://github.com/user-attachments/assets/8c9dc5f4-8502-45ef-ad05-9a2a12064f2a" />

Le projet QGIS est composé de **trois principales couches de données** et d'un **plugin de vectorisation**.

#### Couches de données

Sur la figure : les encadrés **(1)**, **(2)** et **(3)**.

1. Couche vectorielle `Lieux`

Il s'agit de la couche de travail principale dans laquelle seront stockés les lieux ponctuels vectorisés.

Chaque lieu est représenté géométriquement par un **rectangle englobant son symbole**.
Les rectangles sont affichés avec une couleur différente selon le type de lieu : ville, bourg, ou autre.

Les données de cette couche sont hébergées sur la base de données en ligne Geohistoricaldata.
Une connexion internet est nécessaire pour l'afficher et intéragir avec.

2. Couche vectorielle `zones de saisie`

Cette couche non modifiable divise la feuille en cours de vectorisation en trois bandes verticales colorées.
Chaque bande est attribuée à un contributeur.
L'objectif est de vectoriser les lieux ponctuels situés **à l'intieur de sa zone attribuée**.

3. Groupe `Feuilles`

Ce groupe contient l'image non-géoréférencée des feuilles d'atlas à traiter.
La feuille n° XXXIX est actuellement active par défaut.

#### Plugin de vectorisation

Présent à droite de la zone cartographique principale de QGIS (encadré n°4à, le plugin `Jäger Vectorizer` affiche trois boutons : "Ville", "Bourg" et "Autre".

## 🎯 Principe général de la vecrtorisation

1. Chaque lieu ponctuel sur la carte doit être vectorisé en **dessinant un rectangle englobant son symbole**.
2. Le plugin `Jäger Vectorizer` permet d'activer avec un seul bouton l'outil QGIS pour dessiner des entités géographiques rectangulaires et d'affecter à ces entités le type correspondant au bouton.

## ✏️ Dessiner un nouveau rectangle

### 1️⃣ Choisir le type de lieu

Dans le **plugin à droite**, cliquer sur l’un des boutons :

* <img width="78" height="80" alt="Ville" src="https://github.com/user-attachments/assets/2705bba3-6cff-4bc1-a10f-49ee687a5f0a" />
* <img width="74" height="85" alt="Bourg" src="https://github.com/user-attachments/assets/784ce4b6-1bd5-41de-b7b5-58423470442c" />
* <img width="68" height="83" alt="Autre" src="https://github.com/user-attachments/assets/ceb47647-dd6d-41da-96e9-f1a3dfa31deb" />

➡️ Cela :

* active la **vectorisation**
* définit le **type** qui sera attribué aux nouveaux rectangles

### 2️⃣ Démarrer le dessin d'un rectangle

Sur la carte :

1. **Clic gauche** → fixe le point de départ du rectangle.
2. Déplacer ensuite la souris pour étendre la forme.

⚠️ Le rectangle doit :

* **englober entièrement le symbole du lieu**
* inclure une **petite marge** (ne pas coller trop serré au symbole)

### 3️⃣ Finaliser le rectangle

* **Clic droit** → fin du tracé
* Le rectangle est automatiquement :

  * ajouté à la couche `Lieux`
  * associé au type sélectionné (Ville / Bourg / Autre)


📷 *Figure A.2 – Tracé de rectangles sur des lieux*

![Capturevidodu2025-12-2621-44-53-ezgif com-optimize](https://github.com/user-attachments/assets/79363bec-b6f8-4de0-9868-a169fe083ea3)

### 4️⃣ Sauvegarder les données vers le serveur GeoHistoricalData

Cliquez sur le bouton `sauvegarder les données` (fig. 3:(1)) pour écrire la nouvelle entité dans la base de données Geohistoricaldata.

📷 *Figure A.3 – Bouton de sauvegarde des rectangles créés*

<img width="521" height="117" alt="image" src="https://github.com/user-attachments/assets/e11d84b0-2411-4d72-84b7-63a08774ebc1" />


---

## 🔁 Modifier le type d’un rectangle existant

1. Cliquer sur le bouton du **type souhaité** dans le plugin
2. Maintenir la touche **CTRL gauche**
3. **Cliquer sur le rectangle** à modifier
4. Sauvegarder les données pour écrire la modification dans la base de données Geohistoricaldata.

➡️ Le rectangle prend immédiatement le nouveau type.

📷 *Figure A.4 – Changement de type avec CTRL + clic*

![Capturevidodu2025-12-2621-51-50-ezgif com-optimize](https://github.com/user-attachments/assets/4459f94e-15f6-4f3d-995e-f1a6201be8c6)


##  Supprimer un rectangle existant

1. Activer l'outil de sélection d'entité de QGIS 
2. Cliquer sur le rectangle à supprimer. Il sera alors surligné en jaune pour montrer qu'il est bien sélectionné.
3. Presser la touche `del` ou cliquer sur l'outil `supprimer l'entité` pour détruire le rectangle.
4. Sauvegarder les données pour écrire la modification dans la base de données Geohistoricaldata.

📷 *Figure A.5 – Suppression de rectangles*

![Capturevidodu2025-12-2621-54-39-ezgif com-optimize](https://github.com/user-attachments/assets/041a28af-b538-485a-8021-d21b30507209)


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

* Sauvegarder régulièrement le projet QGIS 💾.

# B. Résolution de problèmes


## Le mode de saisie `Rectangle à partir de l'emprise` n'est pas actif lorsqu'un bouton du plugin est pressé

1. Activer la vue `Numérisation de formes` dans le menu `Vue ❯ Barres d'outils ❯ ☑ Numérisation de Formes`. Cela fera apparaitre une nouvelle barre d'outils sur l'interface de QGIS.
2. Cliquer sur un bouton du plugin pour activer la saisie
3. Utiliser le menu déroulant `⌄` sur la droite des boutons (1) puis (2) sur la figure B.1 pour (1) choisir `Numériser la forme` puis (2) `Rectangle à partir de l'emprise.

📷 Figure B.1 – Activer la saisie de rectangles à partir d'une emprise.

<img width="354" height="95" alt="image" src="https://github.com/user-attachments/assets/6697a25d-3754-47aa-aa13-b7eaef553b0f" />
