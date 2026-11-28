# 🍷 Ma Cave à Vin — Gestion de Cave pour Home Assistant

Intégration personnalisée Home Assistant pour gérer sa cave à vin au quotidien : plan visuel des clayettes (avec gestion de la profondeur), synchronisation bidirectionnelle avec Vivino, multi-zones de stockage (armoire réfrigérée, étagère, cartons, extérieur) et suivi de consommation.

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)

## Fonctionnalités principales

- **Synchronisation Vivino (Import ou Bidirectionnelle)** : Scannez vos bouteilles dans l'application Vivino sur votre smartphone, ajoutez-les à *Ma Cave*, et retrouvez-les automatiquement dans l'onglet **À ranger (Unassigned)** de Home Assistant.
- **Plan visuel interactif des clayettes** : Représentation graphique par couleur de vin (rouge, blanc, rosé, effervescent, liquoreux), gestion de l'empilement en profondeur (1 à 6 couches), glisser-déposer sur PC et appui long sur mobile.
- **Multi-emplacements** : Configurez autant de zones que nécessaire (armoire réfrigérée, casiers en vrac, caisses de 6/12, cartons ou stockage externe).
- **Historique de dégustation** : Suivi chronologique des bouteilles bues, offertes ou sorties, sans obligation de notation.
- **Capteurs & Services Home Assistant** : Nombre total de bouteilles, taux de remplissage, compteurs par zone et statut de synchronisation Vivino.

## Installation via HACS

1. Ouvrez **HACS** dans Home Assistant.
2. Menu trois points (`⋮`) en haut à droite > **Dépôts personnalisés**.
3. Ajoutez `https://github.com/giom-hermes-agent/ha-wine-cellar` (catégorie **Intégration**).
4. Recherchez **Ma Cave à Vin**, cliquez sur **Télécharger**, puis redémarrez Home Assistant.

## Configuration

1. Allez dans **Paramètres > Appareils et services > Ajouter une intégration**.
2. Recherchez **Ma Cave à Vin** et validez.
3. Cliquez sur **Configurer** sur l'intégration créée pour renseigner :
   - **URL de la cave Vivino** : ex. `https://www.vivino.com/fr/cellars/XXXXXXX`
   - **Cookie de session Vivino** : valeur du cookie `_ruby-web_session` récupéré depuis votre navigateur (`F12` > *Application* / *Stockage* > *Cookies*).
   - **Mode** : `Import` (lecture seule depuis Vivino) ou `Synchronize` (bidirectionnel).
4. Ajoutez la carte sur votre tableau de bord Lovelace :

```yaml
type: custom:wine-cellar-card
title: Ma Cave à Vin
```

## Licence & Crédits

Licence MIT — Fork francophone maintenu par [@Giom-V](https://github.com/Giom-V) / [@giom-hermes-agent](https://github.com/giom-hermes-agent) à partir de `ha-wine-cellar`.
