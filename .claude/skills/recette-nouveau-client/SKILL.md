---
name: recette-nouveau-client
description: Recette pas à pas pour la conversation principale - accueillir un nouveau client PUR COACHING, du premier message au premier rendez-vous et au paiement (secrétaire, agent d'accueil, coach-bilan, comptable). À utiliser dès qu'une personne s'intéresse au coaching, renvoie son anamnèse ou choisit une formule.
---

# Recette : un nouveau client

Le détail et les règles sont dans `equipe/pole-accueil/README.md` ; pour
PUR ONLINE et PUR ONLINE+, dans `equipe/pole-sport/coaching-distance.md`.
Les agents préparent, Simon décide et rencontre le client.

1. **Le message arrive** — `secretaire-mails` : étiquette, puis réponse
   avec un modèle validé (premier contact, ou premier contact à
   distance). Santé, plainte ou question imprévue : étiquette « À voir
   par Simon », jamais de réponse automatique.
2. **Le dossier** — `agent-accueil` : code client (C01…), dossier dans le
   Drive privé, étape « 1 Contact ».
3. **L'anamnèse revient** — `agent-accueil` la range, puis `coach-bilan`
   donne l'état : incomplet, vert, orange ou rouge. Rouge : on s'arrête,
   il faut l'accord écrit d'un médecin.
4. **La formule choisie** — `agent-accueil` prépare le bon de commande
   (prix de `equipe/pole-sport/mon-coaching.md` seulement).
5. **Le rendez-vous** — `agent-accueil` lit l'Agenda et propose 2 ou
   3 créneaux libres ; `secretaire-mails` les met dans un brouillon.
   Simon choisit, confirme et crée lui-même le rendez-vous.
6. **Le paiement** — Simon encaisse ; le `comptable` le note dans le
   Drive privé.
7. **Le programme** — recette `recette-programme`.
8. **Boucle de retour** (`boucle-de-retour`) : leçons, une ligne au
   journal de la page entreprise (code client seulement).

## À distance (PUR ONLINE, PUR ONLINE+)
Appel vidéo de bilan gratuit, feu final de `coach-bilan`, puis seulement
les conditions et le premier virement. 3 clients à distance au plus,
1 nouveau toutes les 2 semaines au plus, aucun pendant le blocus et les
examens.

## Jamais
Un nom complet, une information de santé ou un montant dans le dépôt ou
sur la page entreprise. Un rendez-vous fixé sans Simon.
