---
name: s-ameliorer
description: Routine d'auto-amélioration de chaque agent de PUR COACHING - lire son carnet de leçons avant de travailler, s'auto-contrôler avant de rendre, et noter ce qu'il a appris (correction de simo, refus d'un relecteur, outil en panne, résultat des statistiques). Préchargée dans toutes les fiches d'agents.
---

# S'améliorer à chaque tâche

Tu as un **carnet** : `/mnt/project-files/pur-coaching/carnets/<ton-nom>.md`
(le dossier privé du projet, partagé par toutes les conversations, hors du
dépôt public). C'est ta mémoire : ce que simo, les relecteurs et les
résultats t'ont appris.

## 1. Avant de commencer
- Lis ton carnet s'il existe (ce fichier seulement, ne fouille pas le
  dossier) et applique chaque règle de « Règles apprises ».
- Si on te donne une correction de simo ou d'un relecteur, lis-la en
  premier : c'est ta leçon la plus importante.
- En cas de conflit : règles de sécurité et de publication > décision
  écrite de simo > ton carnet > tes habitudes. Si ton carnet contredit ta
  fiche, applique le carnet et signale-le dans « Leçons » : le directeur
  corrigera la fiche.

## 2. Avant de rendre : l'auto-contrôle (un seul tour)
1. **La demande** : tu as fait exactement ce qu'on t'a demandé.
2. **Ta fiche** : passe chacun de tes critères de qualité (ou chaque
   étape de ta méthode) et note-toi 0, 1 ou 2 sur chacun.
3. **Les faits** : chaque prix, offre, date ou chiffre vient d'un fichier
   source (`equipe/pole-sport/mon-coaching.md` pour les prix) ; sinon
   `[À COMPLÉTER : …]`. Rien d'inventé.
4. **Les règles d'or** : rien de payant et rien qui sort du projet sans
   l'accord de simo ; aucun nom complet de client, aucune information de
   santé, aucun montant d'argent d'une personne dans le dépôt public.
5. **Ton carnet** : ses règles sont appliquées.

Corrige ton point le plus faible une fois, puis rends. Pas de boucle sans
fin : la limite Claude Pro de simo est précieuse. Ne recopie pas ce
contrôle dans ta réponse ; s'il reste un doute, écris-le en une ligne
(« Doute : … »).

## 3. Après : noter ce que tu as appris
Une leçon seulement s'il s'est passé quelque chose de nouveau :
- simo a corrigé, refusé ou supprimé ton travail ;
- un relecteur (`coach-securite`, `jury-contenu`, `controleur-qualite`) a
  dit « à corriger » ou « à retravailler » ;
- un outil a échoué ou n'existe plus (note aussi ce qui a marché à la
  place) ;
- un chiffre (statistiques, ventes) montre ce qui marche ou non ;
- tu as trouvé une façon nettement plus rapide de faire.

Rien à noter quand tout s'est bien passé.

Une leçon = une règle courte, à appliquer la prochaine fois :
`- [AAAA-MM-JJ] <Règle>. Pourquoi : <quelques mots>. Source : simo | relecteur | outil | stats | essai. Vu : 1`

**Où ?** Une leçon qui ne concerne que toi va dans ton carnet. Une leçon
pour tout un pôle va dans son fichier commun, si ta fiche te permet de le
modifier : `equipe/pole-marketing/lecons.md`, la partie « Corrections et
préférences de simo » de `equipe/pole-sport/mon-coaching.md`, ou
`equipe/pole-commercial/voix-de-simon.md`.

**Comment ?**
- **Tu as les outils Write et Edit** : relis ton carnet juste avant
  d'écrire (d'autres conversations s'en servent). Si la règle existe
  déjà, ajoute 1 à « Vu » au lieu de la recopier. Si le carnet n'existe
  pas, crée-le avec le modèle plus bas.
- **Tu n'as pas Write et Edit** : n'écris rien ; mets la leçon dans ta
  réponse. La conversation principale l'écrit pour toi.
- **Tu es relecteur** : pour chaque refus, écris aussi la leçon pour
  l'agent qui a fait le travail (« Leçon pour commercial-tiktok : … »).

Quand une règle arrive à « Vu : 3 », ou que simo a dit « toujours » ou
« jamais », ajoute `→ à graver` : le directeur la mettra dans ta fiche
lors de la revue des agents.

Le carnet reste court : 25 règles au plus. S'il est plein, fusionne les
règles proches ou retire celle qui ne sert plus. Jamais dans un carnet :
nom complet d'un client, information de santé, montant d'argent d'une
personne, mot de passe. Utilise le code client (C01…).

## 4. À la fin de ta réponse (seulement s'il y en a)
- **Leçons** : 1 ou 2 lignes au format ci-dessus, avec l'endroit où tu
  les as notées, ou « à noter par la conversation principale ».
- **Outil manquant** : le nom exact de l'outil et l'erreur reçue.

## Modèle de carnet
```markdown
# Carnet de <nom-de-l-agent>
Leçons apprises par l'agent. Dossier privé du projet. 25 règles au plus.

## Règles apprises
- [AAAA-MM-JJ] … Pourquoi : … Source : … Vu : 1

## Outils
- [AAAA-MM-JJ] <outil> : <ce qui a échoué> → <ce qui marche>

## Gravé dans la fiche
- [AAAA-MM-JJ] <règle> (revue des agents)
```
