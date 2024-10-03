# Guide d'utilisation des imprimantes 3D pour le Hackathon Open Waste

## Introduction

Ce guide vous aidera à préparer vos fichiers d'impression 3D pour les imprimantes utilisées dans le cadre du hackathon Open Waste. Vous apprendrez à modéliser, trancher et estimer le temps d'impression à l'aide de **PrusaSlicer**. Vos impressions seront ensuite confiées aux membres du FabLab de l'ICAM pour réalisation. Notez que vous ne pouvez pas avoir plus d'une impression en cours simultanément.

## Machines disponibles

Les imprimantes 3D disponibles pour ce hackathon sont :
- **Prusa Mini**
- **Prusa MK3**
- **Creality CR-10**
- **Creality Ender 3**

Chaque machine a ses spécificités, mais le logiciel de tranchage recommandé, **PrusaSlicer**, est compatible avec toutes.

---

## Étapes pour préparer votre impression 3D

### 1. Modélisation 3D

- **Logiciel de modélisation** : Avant de passer à l'étape d'impression, vous devez modéliser l'objet que vous souhaitez imprimer. Voici quelques logiciels recommandés :
  - **Tinkercad** (facile à utiliser, basé sur le web)
  - **Blender** (modélisation avancée)
  - **Fusion 360** (modélisation paramétrique pour des objets techniques)
  
- Exportez votre modèle au format **.STL**, qui est compatible avec la plupart des logiciels de tranchage, dont **PrusaSlicer**.

---

### 2. Tranchage avec PrusaSlicer

PrusaSlicer est un logiciel gratuit de tranchage qui vous permet de préparer votre fichier d'impression 3D. Voici comment l'utiliser pour générer le fichier nécessaire à l'impression.

#### 2.1 Installation de PrusaSlicer

- Téléchargez PrusaSlicer depuis le site officiel : [PrusaSlicer Download](https://www.prusa3d.com/page/prusaslicer_424/)
- Installez-le sur votre ordinateur en suivant les instructions fournies.

#### 2.2 Configuration des imprimantes

PrusaSlicer propose des profils prédéfinis pour les imprimantes Prusa. Voici comment configurer les imprimantes disponibles.

- **Prusa Mini et MK3** : 
  - Dans PrusaSlicer, allez dans **Configuration** > **Configuration de l’imprimante**.
  - Choisissez **Prusa Mini** ou **Prusa MK3** parmi les imprimantes par défaut.
  
- **Creality CR-10 et Ender 3** :
  - Ces machines ne sont pas incluses par défaut. Vous devez les ajouter manuellement.
  - Allez dans **Configuration** > **Ajouter/modifier une imprimante** et sélectionnez **Creality CR-10** ou **Ender 3** dans la liste des imprimantes.
  
  *Astuce : Les paramètres par défaut de PrusaSlicer pour ces imprimantes sont généralement corrects, mais vous pouvez consulter un membre du FabLab si vous avez des doutes.*

---

#### 2.3 Importer et préparer le fichier STL

1. **Importez votre fichier STL** : Allez dans **Fichier** > **Importer** et sélectionnez votre fichier STL.
2. **Vérifiez l'échelle** : Assurez-vous que votre modèle a les bonnes dimensions. Utilisez l'outil de redimensionnement si nécessaire.
3. **Positionnez l'objet** : Orientez votre objet pour qu'il soit imprimé de la manière la plus stable possible (par exemple, surface la plus large contre le plateau).

---

#### 2.4 Choisir les paramètres d'impression

Une fois votre modèle prêt, sélectionnez les paramètres d'impression :

- **Matériau** : Vérifiez auprès du FabLab le matériau utilisé (souvent du **PLA**). Sélectionnez **PLA** dans le menu déroulant des matériaux.
- **Qualité de l'impression** :
  - **Basse résolution (0.3 mm)** : rapide, mais moins détaillée.
  - **Haute résolution (0.1 mm)** : plus lente, mais plus détaillée.
  - **Standard (0.2 mm)** : bon compromis entre temps d’impression et qualité.
  
  *Note : Pour des pièces fonctionnelles ou des prototypes rapides, la résolution standard (0.2 mm) est souvent suffisante.*

- **Remplissage (Infill)** :
  - **10-20%** de remplissage est suffisant pour les objets décoratifs ou légers.
  - **30-50%** pour des pièces plus solides.
  
- **Supports** : Activez cette option si votre modèle contient des surplombs qui nécessitent un support.

---

#### 2.5 Estimation du temps d'impression

- Une fois que vous avez configuré tous les paramètres, cliquez sur le bouton **Trancher maintenant**.
- **PrusaSlicer** génère alors un aperçu de votre modèle tranché et vous donne une estimation du **temps d'impression**.
- **Important** : Notez le temps estimé et communiquez-le aux membres du FabLab lors de la soumission de votre fichier. Cela les aidera à planifier les impressions en fonction de la disponibilité des machines.

---

#### 2.6 Exportation du fichier d'impression

- Après avoir tranché votre modèle, cliquez sur **Exporter G-code** pour enregistrer le fichier.
- Ce fichier sera ensuite utilisé par les membres du FabLab pour lancer l'impression.

---

### 3. Soumission de votre impression

#### 3.1 Règles de soumission

- **Une seule impression à la fois** : Chaque participant ne peut avoir qu'une seule impression en cours à un moment donné.
- **Délai d'impression** : Estimez la durée de l'impression en fonction de la complexité et la taille de l'objet. Si votre impression dépasse les **4 heures**, il est conseillé de vérifier avec les membres du FabLab pour éviter les conflits de temps.

#### 3.2 Processus de soumission

1. **Envoyez votre fichier G-code** : Une fois votre fichier prêt, soumettez-le aux membres du FabLab via l'outil de soumission (voir les détails de soumission avec le FabLab). Incluez :
   - Votre fichier G-code.
   - Le **temps estimé** d'impression.
   - Le nom de l'imprimante que vous recommandez (Prusa Mini, MK3, Creality CR-10, Ender 3).
   
2. **Suivi de l'impression** : Les membres du FabLab vous informeront une fois que l'impression est terminée. En cas de problème, ils pourront vous contacter pour apporter des ajustements.

---

## Bonnes pratiques

- **Respectez les délais** : Prévoyez du temps pour d'éventuelles erreurs d'impression et optimisez votre modèle pour que l'impression soit efficace.
- **Préparez bien votre modèle** : Évitez les modèles trop complexes ou trop volumineux, surtout si vous n'avez pas encore beaucoup d'expérience avec l'impression 3D.
- **Communiquez avec le FabLab** : Ils sont là pour vous aider à réussir vos impressions, donc n'hésitez pas à poser des questions ou à leur demander des conseils avant de soumettre votre fichier.

---

## Conclusion

L'impression 3D est un outil puissant pour concrétiser vos idées pendant le hackathon. En suivant ce guide, vous serez capable de préparer efficacement vos fichiers et de tirer le meilleur parti des machines disponibles. Souvenez-vous de respecter les règles du FabLab et de bien planifier vos impressions pour garantir un flux de travail optimal.

Bon courage et que la créativité soit avec vous !
