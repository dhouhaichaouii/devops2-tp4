# TP4 — Réponses

**Nom Prénom :** À compléter

## Partie 1 — Dépôts npm

**Q1.** `npm-proxy` met en cache npmjs.org ; `npm-hosted` stocke nos paquets ; `npm-group` regroupe les deux. Les clients lisent via `npm-group`.

**Q2.** L'ordre donne priorité au dépôt listé en premier. `npm-hosted` doit précéder le proxy pour servir notre paquet interne avant un éventuel paquet public du même nom.

**Q3.** `deployer` limite les droits de publication ; `admin` reste réservé à l'administration. La lecture anonyme permet aux builds de télécharger les paquets sans identifiants.

## Partie 2 — Consommer via le group

**Q4.** Le proxy met en cache les dépendances téléchargées. Le lockfile ne change pas, car les versions et intégrités restent identiques.

**Q5.** Les paquets déjà en cache restent disponibles. Un paquet jamais mis en cache ne peut pas être téléchargé si npmjs.org est indisponible.

**Q6.** `.npmrc` indique le registre, sans secret. Le build lit anonymement ; il n'a pas besoin des identifiants de publication.

## Partie 3 — Paquet interne

**Q7.** `files` limite le contenu publié à `dist`. `publishConfig` cible `npm-hosted` ; sans lui, npm utiliserait le registre par défaut (`npm-group`).

**Q8.** Message observé : à recopier après publication. Nexus refuse la republication, car `npm-hosted` interdit le remplacement d'une version. Cela garantit que `0.1.0` garde le même contenu pour tous les lockfiles.

**Q9.** `0.2.0` marque l'ajout d'une fonctionnalité en version mineure. `0.1.1` serait un correctif ; `1.0.0` annoncerait une API stable.

**Q10.** `^0.2.0` accepte `>=0.2.0` et `<0.3.0`. `npm install` peut prendre `0.2.1`, mais pas `0.3.0`. `npm ci` installe la version exacte du lockfile.

**Q11.** `NPM_AUTH` reste dans le `.env` ignoré par Git. Si le jeton est publié, il faut le révoquer et le remplacer.

## Partie 4 — Image Docker

**Q12.** Registre : `localhost:8082` ; dépôt : `cours-frontend` ; tag : `1.0.0`. Le port 8082 sert à publier dans le hosted ; 8083 sert à tirer via le group.

**Q13.** Digest push : à recopier. Digest pull : à recopier. Ils doivent être identiques : le digest identifie le contenu, contrairement au tag qui peut changer.

**Q14.** `latest` est modifiable et ne précise pas la version. Un tag versionné rend le déploiement reproductible.

**Q15.** Docker autorise HTTP pour un registre local. Pour une équipe, il faut HTTPS avec un certificat de confiance.

## Partie 5 — Synthèse

**Q16.** L'image `cours-frontend:1.0.0` est construite une fois et stockée dans Nexus. Compose la déploie depuis le group sans la reconstruire. La CI devrait automatiser les tests et la publication des paquets ou images.
