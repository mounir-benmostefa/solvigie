<p align="center">
  <img src="images/banniere.png" alt="Solvigie : voir, prévoir, gérer, piloter" width="100%">
</p>

# Solvigie, la vigie des centrales solaires

Solvigie est une plateforme web qui aide à suivre une installation solaire. Elle repère les panneaux sales, prévoit la production, équilibre la consommation et pilote un panneau orientable. Elle est conçue pour se relier à un prototype Arduino.

**Projet de Licence 3 (Sciences pour l'Ingénieur, Énergie Électrique et Automatique), Université Jean Monnet, réalisé en binôme.**

## Aperçu

![Aperçu animé de la plateforme Solvigie](images/demo.gif)

https://github.com/user-attachments/assets/df76663e-5b80-498a-a758-8169b690b460

> Les images et la vidéo montrent le mode démonstration : les valeurs affichées sont simulées, y compris les résultats de détection. Le modèle d'IA fonctionne sur le serveur Python.

## Ce que fait la plateforme

### Voir : détecter les panneaux sales

À partir d'une photo, un modèle d'IA (Vision Transformer, ViT-B/16) classe le panneau comme propre ou poussiéreux. Précision obtenue en test : 87 %.

![Détection de la poussière sur des photos de panneaux](images/voir.png)

### Prévoir : anticiper la production

La plateforme utilise la météo et la qualité de l'air pour estimer la production sur 5 jours. Elle indique aussi si un nettoyage est utile, avec des règles expliquées à l'écran.

![Prévision de la puissance sur cinq jours](images/prevoir.png)

### Gérer : équilibrer production et consommation

Le simulateur calcule, heure par heure, l'énergie produite, consommée, achetée et vendue. On déplace un curseur et tout se recalcule.

![Simulation de la production et de la consommation d'une maison](images/gerer.png)

### Piloter : tester avant d'agir

Un jumeau numérique 3D suit la course du soleil. Par défaut, aucune commande n'est transmise au matériel : un envoi réel demande une confirmation explicite.

![Jumeau numérique 3D du panneau orientable](images/piloter.png)

## Architecture

```mermaid
flowchart LR
    C["Capteurs<br/>lumière, tension, courant,<br/>température, humidité, irradiation"] --> A["Arduino<br/>acquisition"]
    A -->|"liaison série ou MQTT"| P["Plateforme web<br/>suivi et jumeau 3D"]
    P <-->|"API"| I["Serveur Python<br/>modèles d'IA"]
    W["Météo et qualité de l'air"] --> P
    P -->|"commande confirmée"| M["Servomoteurs<br/>azimut et inclinaison"]
```

## Technologies

| Partie | Outils |
|---|---|
| Prototype | Arduino, capteurs, servomoteurs |
| Interface | HTML, CSS, JavaScript, D3.js, vue 3D |
| Serveur et IA | Python, FastAPI, Vision Transformer |
| Communication | Liaison série, MQTT, API REST |

## Équipe

- **[Mounir Benmostefa](https://github.com/mounir-benmostefa)** : conception des circuits du prototype, choix des capteurs et composants, entrées/sorties
- **Seif-eddine Abderrahmane NADIA** : binôme sur le projet

La plateforme a été développée à deux.

## Code source

Le code source est privé. Une démonstration est possible sur demande, via [LinkedIn](https://www.linkedin.com/in/mounir-benmostefa-4353bb257).

© 2026 Mounir Benmostefa et Seif-eddine Abderrahmane NADIA. Tous droits réservés.
