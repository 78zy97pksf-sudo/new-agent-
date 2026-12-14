---
name: recette-programme
description: Recette pas à pas pour la conversation principale - créer un programme sportif PUR COACHING (pour un client ou un programme type à vendre), du bilan au PDF prêt à envoyer, avec les contrôles de sécurité et de qualité. À utiliser dès qu'il faut un programme, le corriger ou le livrer.
---

# Recette : un programme sportif

Le détail est dans `equipe/pole-sport/README.md`. Les règles de
`equipe/pole-sport/regles-securite.md` passent avant tout.

## Pour un client
1. **Bilan** — `coach-bilan`. On continue seulement avec un feu vert, ou
   orange (programme très léger, voir `regles-securite.md`).
2. **Programme** — `coach-programmeur`, à partir de la fiche client.
3. **Hygiène de vie**, seulement si simo le demande — `coach-nutrition`.
4. **Contrôle sécurité** — `coach-securite`. « À corriger » : retour à
   l'agent indiqué, puis nouveau contrôle.
5. **Contrôle de la forme** — `controleur-qualite`.
6. **Mise en forme** — toi, avec `anthropic-skills:pdf` (le programme) et,
   si utile, `anthropic-skills:xlsx` (le tableau de suivi semaine par
   semaine), aux couleurs et polices de la charte. Fichier nommé avec le
   code client, rangé hors du dépôt
   (`/mnt/project-files/pur-coaching/livrables/`).
7. **Livraison** — simo relit et l'envoie lui-même au client.

## Pour un programme type à vendre
1. `coach-programmeur` l'écrit dans
   `equipe/pole-sport/programmes-a-vendre/`, avec l'en-tête
   « Programme type ».
2. `coach-nutrition` si on veut l'inclure.
3. `coach-securite`, grille « programme type », puis `controleur-qualite`.
4. PDF avec `anthropic-skills:pdf`, rangé dans
   `/mnt/project-files/pur-coaching/programmes-a-vendre/`.
5. simo relit et décide de la mise en vente (recette
   `recette-vente-programme`).

## À la fin
Boucle de retour (`boucle-de-retour`) : les refus de `coach-securite`
deviennent des leçons dans le carnet de `coach-programmeur` ou de
`coach-nutrition`.
