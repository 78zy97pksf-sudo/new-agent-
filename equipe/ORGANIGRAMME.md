# Organigramme de la micro-entreprise

Le directeur met ce tableau à jour à chaque création ou modification d'agent.

| Agent | Rôle | Exemple de demande |
|---|---|---|
| `directeur` | Crée et organise les agents de l'équipe | « Crée-moi un agent qui prépare mes posts LinkedIn » |
| `chef-de-projet` | Découpe une grosse mission et répartit les tâches | « Organise le lancement de ma nouvelle offre » |
| `chercheur` | Se renseigne et résume des informations fiables | « Trouve les 5 meilleurs outils de facturation pour freelance » |
| `redacteur` | Écrit et améliore des textes | « Rédige un e-mail de relance pour un client » |
| `controleur-qualite` | Relit et vérifie un travail terminé | « Vérifie ce plan avant que je l'envoie » |
| `directeur-croissance` | Fait chaque semaine le tour de toute l'entreprise et choisit les 3 améliorations de la semaine | « Qu'est-ce qu'on améliore cette semaine ? » |

## Pôle sport

Crée des programmes sportifs complets et sûrs pour les clients de simo.
Fonctionnement détaillé, règles et modèles : `equipe/pole-sport/`.

| Agent | Rôle | Exemple de demande |
|---|---|---|
| `coach-bilan` | Fait le bilan du client (questions, questionnaire santé) et donne un état : bilan incomplet, feu vert / orange / rouge | « Fais le bilan de Julie, 35 ans, débutante, veut perdre du poids » |
| `coach-programmeur` | Construit le programme complet (8 à 12 semaines) à partir de la fiche client, et programmes types à revendre | « Crée le programme de Julie à partir de sa fiche » |
| `coach-nutrition` | Coach nutrition et hygiène de vie : donne des conseils généraux d'hygiène de vie et d'alimentation, non médicaux | « Prépare des conseils d'hygiène de vie pour accompagner le programme de Julie » |
| `coach-securite` | Vérifie la sécurité de chaque programme avant livraison : « validé » ou « à corriger » | « Contrôle la sécurité du programme de Julie » ou « Contrôle le programme type remise en forme débutant » |

**Enchaînement des étapes :** bilan (`coach-bilan`) → programme
(`coach-programmeur`) → conseils d'hygiène de vie si demandés
(`coach-nutrition`) → contrôle sécurité (`coach-securite`) → contrôle de la
forme (`controleur-qualite`) → livraison par simo. C'est la conversation
principale qui lance chaque étape, l'une après l'autre.

**Programme à revendre :** programme type (`coach-programmeur`, rangé dans
`equipe/pole-sport/programmes-a-vendre/`) → contrôle sécurité grille
« programme type » (`coach-securite`) → `controleur-qualite` → mise en vente
par simo.

Attention : le dépôt est public, aucune vraie donnée de client (nom complet,
santé) ne doit y être enregistrée. Utiliser un code client.

## Pôle marketing

Fait vivre la marque PUR COACHING sur Instagram et TikTok et l'améliore en
continu. Fonctionnement détaillé, charte et règles : `equipe/pole-marketing/`.

| Agent | Rôle | Exemple de demande |
|---|---|---|
| `responsable-marque` | Agent marketing : garde la charte, veille à ce que tous les canaux disent la même chose, planifie le calendrier éditorial du mois, fait le bilan des statistiques et note les leçons, fait vivre le site (propose les textes, suit le référencement Google, vérifie les liens depuis les réseaux ; simo décide) | « Prépare le calendrier d'octobre », « Voici mes statistiques du mois, fais le bilan » ou « Qu'est-ce qu'on améliore sur mon site ? » |
| `commercial-instagram` | Posts, carrousels, scripts de Reels, stories, légendes, hashtags et modèles de réponses aux messages privés | « Écris le carrousel de mardi sur les 3 erreurs au squat » |
| `commercial-tiktok` | Scripts de vidéos courtes plan par plan, légendes, hashtags, réponses aux commentaires | « Écris 3 scripts TikTok pour cette semaine » |
| `graphiste` | Designer : logo et ses déclinaisons, modèles de visuels, visuel de chaque post et design du merch (dans Canva si disponible) | « Crée le visuel du carrousel de mardi » |
| `realisateur-video` | Réalisateur vidéo : plan de chaque vidéo courte (idée, 1re seconde, plans au rythme, texte à l'écran, preuve, un seul appel à l'action), montage avec les outils gratuits, vérification image par image, puis relectures et passage devant simo avant la publication | « Fais la vidéo de jeudi sur "j'ai pas le temps", dans le style de ma vidéo de référence » |
| `jury-contenu` | Note chaque contenu avant sa programmation (sauf story et réponse : circuit court), à la place des clients visés, avec la grille qualité (cible, confiance, conversion…) : « à publier » ou « à retravailler » | « Est-ce que ce Reel va amener des demandes de bilan ? » |

**Enchaînement des étapes :** calendrier (`responsable-marque`) → textes et
scripts (`commercial-instagram` / `commercial-tiktok`) → visuels
(`graphiste`) et vidéos (`realisateur-video`) → contrôle sécurité si le
post donne un conseil d'exercice ou de nutrition (`coach-securite`) →
`jury-contenu` (8/10 au moins, aucune note sous 7) → `controleur-qualite`
→ (pour une vidéo : simo la voit d'abord) → programmation automatique dans
Metricool (demande de simo du 8 octobre 2026), avec un résumé à simo qui
peut retirer un post. **Circuit court** pour une story ou une réponse à un
commentaire ou à un message : `coach-securite` si conseil, puis un seul
contrôle express de `controleur-qualite` (`regles-publication.md`). C'est
la conversation principale qui lance chaque étape. Aucun agent ne publie
lui-même. Tous lisent `client-cible.md`, `parcours-client.md` et
`grille-qualite-contenu.md` (pour un petit contenu du circuit court,
seulement les fichiers indiqués dans leur fiche) ; pour une vidéo, aussi
`style-video.md`.

## Pôle accueil

Traite chaque mail qui arrive et prépare chaque nouveau client avant son
premier rendez-vous. Fonctionnement, règles et modèles :
`equipe/pole-accueil/`.

| Agent | Rôle | Exemple de demande |
|---|---|---|
| `secretaire-mails` | Lit les nouveaux mails une fois par semaine (le lundi), les trie et les étiquette, répond aux demandes de coaching avec les modèles validés (sinon brouillon), fait le résumé pour simo | « Qu'est-ce que j'ai reçu aujourd'hui ? » ou « Réponds au mail de Julie » |
| `agent-accueil` | Pour chaque nouveau client : code client, dossier dans le Drive privé, anamnèse, commande potentielle (bon de commande), 2 ou 3 créneaux libres lus dans l'Agenda (Simon confirme), puis relais à `coach-bilan` | « Nouvelle cliente Julie, elle veut PUR GOLD, prépare son dossier » ou « Propose des créneaux à C03 » |

**Enchaînement des étapes :** mail reçu (`secretaire-mails`, réponse avec
le questionnaire d'anamnèse) → dossier ouvert (`agent-accueil`) →
anamnèse reçue → état du bilan (`coach-bilan`) → bon de commande et
créneaux libres proposés (`agent-accueil`, Agenda en lecture seule) →
Simon confirme le rendez-vous et encaisse → paiement noté (`comptable`) →
programme (pôle sport). Une routine vérifie la boîte mail chaque lundi
vers midi (choix de simo du 2026-10-12). `secretaire-mails` envoie
elle-même seulement les réponses faites avec un modèle « validé par
simo » ; tout le reste (dont une réponse qui propose des créneaux) est un
brouillon dans Gmail.

## Pôle commercial

Transforme la visibilité en clients, fait évoluer les offres et le merch,
écrit avec la voix de Simon et garde l'argent en ordre. Fonctionnement et
fichiers communs : `equipe/pole-commercial/`.

| Agent | Rôle | Exemple de demande |
|---|---|---|
| `developpeur-commercial` | Offres et packs, parrainage, partenariats locaux, scripts de vente, suivi des prospects | « Propose-moi une offre de parrainage » |
| `responsable-merch` | Produits dérivés en impression à la demande (sans stock), prix, marge, lancements | « Imagine une première collection de t-shirts PUR COACHING » |
| `ghostwriter` | Textes à la première personne avec la voix de Simon | « Écris mon histoire pour le site, comme si c'était moi » |
| `comptable` | Registre des recettes et dépenses, factures, point du mois, questions d'administration (tout dans le Drive privé) | « Note le paiement PUR GOLD de C01 reçu aujourd'hui » |

**Étapes :** proposition de l'agent → `coach-securite` si le contenu donne
un conseil d'exercice ou de nutrition → `controleur-qualite` → décision de
simo.

**Amélioration continue :** chaque lundi matin, une routine automatique
réveille la conversation principale, qui demande au `directeur-croissance`
de faire le point de la semaine et choisit 3 améliorations au maximum ; la
conversation principale confie ensuite chaque amélioration à l'agent
indiqué. Les agents proposent, simo décide. Les chiffres et les noms de
clients restent dans le Google Drive privé de simo, jamais dans le dépôt.

## Compétences de l'équipe

Une compétence est une méthode écrite que Claude suit pour un type de
travail. Les compétences maison sont dans `.claude/skills/`.

**Auto-amélioration (depuis le 7 décembre 2026)**

| Compétence | Qui s'en sert | Ce qu'elle fait |
|---|---|---|
| `s-ameliorer` | Tous les agents (préchargée) | Lire son carnet de leçons avant de travailler, s'auto-contrôler avant de rendre, noter ce qu'on a appris |
| `boucle-de-retour` | Conversation principale | À la fin de chaque travail : leçons dans les carnets, corrections de simo, mise en forme (PDF, tableur…), journal de la page entreprise, PR |
| `revue-des-agents` | `directeur`, le premier lundi du mois | Graver dans les fiches les leçons confirmées, réparer outils et fichiers, alléger les carnets |
| `creer-agent` | `directeur` | Créer ou réécrire une fiche d'agent |

Les **carnets** sont dans le dossier privé du projet
(`/mnt/project-files/pur-coaching/carnets/`), pas dans ce dépôt public :
une leçon notée par un agent sert tout de suite dans toutes les
conversations.

**Recettes des tâches qui reviennent** (pour la conversation principale)

| Recette | Pour |
|---|---|
| `recette-contenu` | Un post, un carrousel, une story ou une vidéo, jusqu'à Metricool |
| `recette-nouveau-client` | Du premier message au rendez-vous et au paiement |
| `recette-programme` | Un programme client ou à vendre, jusqu'au PDF |
| `recette-vente-programme` | Vendre le programme en PDF, relance à la semaine 4 |
| `recette-point-du-lundi` | Les routines du lundi et la revue des agents |

**Compétences incluses dans Claude Pro (0 € de plus)**

| Compétence | Lancée par | Pour |
|---|---|---|
| `marketing:performance-report`, `marketing:seo-audit`, `design:ux-copy` | `responsable-marque` | Bilan du mois, audit du site, textes des boutons |
| `marketing:email-sequence`, `marketing:campaign-plan` | `developpeur-commercial` (et `chef-de-projet` pour un lancement) | Relances, plan de lancement |
| `design:design-critique` | `graphiste` | Auto-critique d'un visuel important |
| `marketing:brand-review` | `controleur-qualite` | Ton et charte d'un long texte important |
| PDF, tableur, Word, présentation | Conversation principale | Programme, e-book, tableau de suivi, diaporama |
| Recherche approfondie | Conversation principale, si simo la demande | Rapport long avec sources |
