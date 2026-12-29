# atao.dev — site vitrine

Site statique professionnel présentant les 16 applications et réalisations
d'atao.dev (sélection validée le 2026-12-29) : Ordik (dépôt Invanta), Cahier, VoxLab,
Pelec'h, Psychomot, Supervision de salles, Admissio, BoardScore AI, JusteDose,
Douce bulle, Résonances, L'Hôte, Loto Affichage, Genea, À table ! et
Defi-family. Filtres par univers (Métier, Éducation, Grand public,
Jeux & culture, Famille), sections Services, Méthode et Contact.

Pour ajouter ou modifier un projet, éditer `public/index.html` (section
« Réalisations »), puis pousser sur `main`. Images dans `public/img/`.

Déploiement : Cloudflare Workers Builds branché sur ce dépôt, projet
`atao-accueil`, commande de déploiement `npx wrangler deploy`, domaine
personnalisé `atao.dev` déclaré dans `wrangler.jsonc`.
