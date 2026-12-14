---
name: boucle-de-retour
description: À faire par la conversation principale à la fin de chaque travail confié aux agents de PUR COACHING (post, vidéo, mail, client, programme, offre) - écrire les leçons dans les carnets des agents, ranger les corrections de simo, mettre en forme le livrable avec les compétences incluses dans Claude Pro (PDF, tableur, Word, présentation), noter l'action sur la page entreprise et regrouper les changements du dépôt dans une seule PR.
---

# Boucle de retour (fin de chaque travail)

Les agents ne peuvent pas se lancer entre eux, et plusieurs n'ont pas le
droit d'écrire. C'est donc toi, la conversation principale, qui fermes la
boucle. Quelques minutes, pas plus.

1. **Leçons des agents.** Chaque partie « Leçons » marquée « à noter par
   la conversation principale » va dans le carnet de l'agent concerné :
   `/mnt/project-files/pur-coaching/carnets/<nom>.md` (modèle dans la
   compétence `s-ameliorer`). Relis le fichier juste avant d'écrire ; si
   la règle existe déjà, ajoute 1 à « Vu ».
2. **Refus d'un relecteur.** Quand `coach-securite`, `jury-contenu` ou
   `controleur-qualite` dit « à corriger » ou « à retravailler », la
   leçon va dans le carnet de l'agent qui a fait le travail, même si le
   relecteur ne l'a pas écrite. Puis renvoie le travail à cet agent avec
   les corrections.
3. **Correction de simo.** Dès que simo corrige, refuse ou supprime un
   travail : une leçon « Source : simo » dans le carnet de l'agent qui
   l'a fait, avec les mots exacts de simo ; si elle vaut pour tout un
   pôle, aussi dans le fichier du pôle (`lecons.md`, `mon-coaching.md`,
   `voix-de-simon.md`).
4. **Outil manquant.** Un agent signale un outil en panne ou disparu :
   note-le dans son carnet (partie « Outils ») et corrige le nom dans sa
   fiche dans la prochaine PR (ou demande-le au `directeur`).
5. **Mise en forme du livrable** avec les compétences incluses (0 € de
   plus). Elles ont besoin d'outils que les agents n'ont pas : c'est toi
   qui les lances, à partir du texte final validé.

   | Besoin | Compétence | Travail de |
   |---|---|---|
   | Programme, guide, e-book, facture en PDF | `anthropic-skills:pdf` | coach-programmeur, coach-nutrition, ghostwriter, comptable |
   | Tableau de suivi, registre, calcul de marge | `anthropic-skills:xlsx` | coach-programmeur, comptable, responsable-merch |
   | Document Word | `anthropic-skills:docx` | redacteur, ghostwriter |
   | Diaporama (jury HEPL, partenaire, salle de sport) | `anthropic-skills:pptx` | redacteur, developpeur-commercial |
   | Recherche longue avec sources | `anthropic-skills:deep-research` | chercheur, seulement si simo demande une recherche approfondie (elle use beaucoup de limite) |
   | Nouvelle recette maison | `anthropic-skills:skill-creator` | directeur, quand une même tâche revient 3 fois sans recette |

   Charte : Montserrat, couleurs de `equipe/pole-marketing/charte-marque.md`.
   Un fichier qui contient des données d'un client ou de l'argent ne va
   jamais dans le dépôt : dossier privé du projet
   (`/mnt/project-files/pur-coaching/livrables/`, nommé avec le code
   client) ou Drive privé de simo. Si une compétence n'est pas trouvée,
   dis-le en une ligne et livre la version texte.
6. **Page entreprise.** Une ligne dans le `journal` de la page des agents
   (contrat dans la mémoire du projet, fiche « organigramme-interactif »).
   Codes clients seulement, pas de santé, pas de montant.
7. **Dépôt.** Les fichiers du dépôt changés (fiches, `lecons.md`…) partent
   dans une PR ; regroupe les petits changements pour que simo n'ait
   qu'un bouton vert « Merge » à presser. Les carnets ne passent pas par
   une PR : ils sont déjà enregistrés dans le dossier privé du projet.
