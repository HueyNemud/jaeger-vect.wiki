Cette page explique comment télécharger les ressources nécessaires et installer le plugin QGIS pour commencer la vectorisation des lieux ponctuels dans les feuilles de l'atlas.

## 1. Téléchargement des Ressources

Toutes les ressources se trouvent sur la page des releases de GitHub :

> Rendez-vous sur : [https://github.com/HueyNemud/jaeger-vect/releases/tag/v0.1](https://github.com/HueyNemud/jaeger-vect/releases/tag/v0.1)

### A. Projet QGIS et Feuilles d'Atlas

Il s'agit du projet principal contenant les données d'arrière-plan (les feuilles d'atlas scannées) et la configuration QGIS.

1.  **Téléchargez** le fichier : `source_code.zip`
2.  **Décompressez** l'archive `source_code.zip` dans votre dossier de travail principal.
    * Ceci créera le projet QGIS `vectorisation.qgz` et un dossier contenant les 4 feuilles scannées de l'atlas de Jäger.

### B. Plugin QGIS de Vectorisation

Ceci est l'outil spécifique qui vous aidera à vectoriser les lieux ponctuels.

1.  **Téléchargez** le fichier : `jaegervect-qgis-plugin.zip`
2.  **Attention : Ne décompressez PAS** cette archive. L'archive ZIP est le format requis pour l'installation du plugin QGIS.

## 2. Installation du Plugin QGIS

Cette étape doit être répétée à chaque fois qu'une nouvelle version du plugin est publiée. 

1.  **Ouvrez QGIS** en double-cliquant sur le fichier de projet : `vectorisation.qgz`
2.  Une fois le projet chargé dans QGIS, accédez au menu :
    * `Extension` $\rightarrow$ `Installer/Gérer les extensions`
3.  Dans la fenêtre qui apparaît :
    * Cliquez sur l'onglet **`Installer depuis un ZIP`**.
    * Naviguez jusqu'à l'emplacement où vous avez téléchargé le fichier `jaegervect-qgis-plugin.zip`.
    * **Sélectionnez** le fichier ZIP.
    * Cliquez sur le bouton **`Installer l'extension`**.


Le plugin est maintenant installé et prêt à être utilisé.

## 📝 Prochaine Étape : Démarrer la Vectorisation

Suivez le tutoriel ➡️ [[Vectorisation-de-l'emprise-des-symboles-sur-la-carte]]

