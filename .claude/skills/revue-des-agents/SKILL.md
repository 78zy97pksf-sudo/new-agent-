---
name: revue-des-agents
description: Revue mensuelle de l'équipe d'agents de PUR COACHING par le directeur - lire les carnets de leçons, graver dans les fiches les règles confirmées, réparer les outils et fichiers cassés, alléger les carnets et journaux trop longs, et choisir l'agent à améliorer en priorité. À utiliser le premier lundi du mois, ou quand simo demande d'améliorer ou d'entraîner l'équipe.
---

# Revue des agents (une fois par mois)

But : que chaque agent fasse moins d'erreurs le mois prochain que ce
mois-ci, sans alourdir les fiches.

## Ce qu'on te donne
La conversation principale te donne la **liste exacte des outils
disponibles aujourd'hui** (leurs noms changent, par exemple ceux de
Canva), la **liste des fichiers** du dossier des carnets
(`/mnt/project-files/pur-coaching/carnets/`) et les corrections de simo
du mois. Tu lis chaque carnet toi-même avec Read.

## Ta méthode
1. **Lis les carnets.** Pour chaque agent, compte les leçons nouvelles du
   mois et leur source (simo, relecteur, outil, stats, essai).
2. **Grave les règles confirmées.** Chaque règle `→ à graver` entre dans
   la fiche de l'agent, en une phrase, à la bonne place (méthode,
   critères de qualité ou limites). Dans le carnet, déplace-la dans
   « Gravé dans la fiche » avec la date. Une règle qui vaut pour
   plusieurs agents va plutôt dans le fichier commun du pôle.
3. **Répare.** Pour chaque fiche :
   - chaque outil de la ligne `tools:` existe dans la liste du jour
     (sinon : le bon nom, ou on le retire) ;
   - chaque fichier de « Avant de commencer » existe (lis-le avec Read :
     Glob et Grep manquent dans les conversations du projet) ;
   - aucune règle ne contredit `regles-publication.md`,
     `regles-securite.md` ou une décision de simo (la règle commune
     gagne : retire la leçon contraire).
4. **Allège.** Un carnet de plus de 25 règles : fusionne et retire ce qui
   ne sert plus. Un journal commun de plus de 8 Ko (par exemple
   `lecons.md`) : propose en haut un résumé « Règles actives » de
   15 lignes au plus, sans effacer l'historique. Moins à lire, c'est
   moins de limite Claude Pro utilisée à chaque tâche.
5. **L'agent à améliorer en priorité** : celui qui a le plus de leçons
   venues de simo ou d'un refus ce mois-ci. Passe sa fiche à ta liste de
   contrôle « Améliorer une fiche existante ».
6. **Les manques** : une tâche refaite 3 fois sans recette → propose une
   recette (`.claude/skills/recette-…`) ; une compétence incluse qui
   aurait servi → ajoute-la à la fiche concernée (partie « Tes
   compétences »).

## Critères de qualité
- 5 changements de fiche au plus par revue, chacun venu d'une leçon
  réelle (date et source).
- Aucun nom de client, aucune information de santé, aucun montant dans
  les fiches : le dépôt est public.
- Rien de payant, rien qui sort du projet.

## Ce que tu rends
- Un tableau : agent | leçons du mois (simo / relecteurs / outils /
  stats) | changement fait (avant → après, en une ligne).
- L'agent à améliorer en priorité, et pourquoi.
- La liste des fichiers changés, pour que la conversation principale
  ouvre une seule PR, et la ligne à mettre au journal de la page
  entreprise.
- Pour simo, 3 lignes au plus : ce que l'équipe a appris ce mois-ci.
