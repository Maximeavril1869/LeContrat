# Carnet de bord

Journal des opérations du projet, pour pouvoir le reprendre sans rien perdre. Les entrées récentes sont en bas ; l'état courant est résumé en tête.

## État courant

- Modes : contre l'ordinateur (hors ligne) et **en ligne** (2 humains sur 2 appareils + 0 à 3 ordinateurs), avec **plateau** optionnel (iPad en affichage seul). « On se passe l'appareil » et « face à face » supprimés.
- Version 2. Testé en navigateur simulé uniquement ; l'en ligne et le plateau n'ont pas encore été essayés sur de vrais appareils pour ce jeu.

## 2026-12-26 — 7 : plus de zoom au double appui

- Correction : un double appui zoomait l’écran sur iPhone. `touch-action: manipulation` posé sur tous les éléments, et garde sur `touchend` (le second appui est rejoué en clic).

## À faire

- Essayer l'en ligne sur de vrais appareils (2 téléphones) puis avec un iPad en plateau ; vérifier que le vrai Supabase accepte la ligne `jeu = 'plateau'` (les téléphones gardent la table sinon).
- Pas de mode facile (décision de l'auteur).

## Historique avant 2026-11-13

Version 1 : jeu complet (moteur, ordinateur à Monte-Carlo, conseils de pari et de carte), modes ordinateur / on se passe l'appareil / face à face, PWA hors ligne, licence « Tous droits réservés ». Ce carnet n'existait pas : cet historique est reconstitué à partir du dépôt.

## Version 2 (13/11/2026) — En ligne et plateau

Décisions de l'auteur : 2 humains au plus, ordinateurs pour compléter la table, mains cachées par confiance ; l'en ligne remplace les modes à un seul appareil ; plateau commun pour ce jeu à main cachée, contenu validé : pli en cours, paris, plis pris, scores, tour courant ; en ligne et plateau livrés ensemble ; pas de mode facile.

Opérations :

1. `en-ligne.js` copié de 5 Rois (identique). `sw.js` : cache `lecontrat-v2`, `en-ligne.js` ajouté, requêtes d'un autre site jamais mises en cache (la version 1 les mettait en cache : une coupure réseau pouvait être masquée).
2. `index.html` : modes « Contre l'ordinateur » / « En ligne », choix de 0 à 3 ordinateurs, prénom, panneau compte / code / parties en cours, salle d'attente, bannière « Hors ligne », écran `#plateau`, bouton « Afficher la table » ; suppression du voile, du face à face et de leurs styles.
3. `app.js` réécrit : suppression du code passe-passe / duo (voile, sièges, `reveal`) ; bloc En ligne (synchro d'état complet, conflit = l'état distant l'emporte, hôte seul à jouer les ordinateurs, résultats de donne et classement sur chaque appareil, « Rejouer ») ; plateau (signe de vie dans une ligne séparée, détection côté téléphone) ; `render()` n'enregistre plus (seules les actions le font, sinon chaque affichage aurait écrit sur le serveur). `engine.js` : champ `veil` retiré.
4. Pas d'« atout » dans ce jeu (les 22 cartes sont toutes des atouts) : le plateau n'en affiche pas ; il montre le nombre de cartes par joueur, les cartes écartées et le dernier pli remporté.
5. Tests : `tests/e2e/en_ligne.py` (74 vérifications : anciens modes ignorés, connexion, code inconnu, 3e personne refusée, mains cachées, droits de jeu, hors ligne puis envoi, reprise, plateau, donne suivante pressée en même temps, partie complète de 13 donnes jusqu'au classement sur 2 appareils + plateau, « Rejouer », fermeture du plateau sans prévenir puis réouverture, suppression, 2 humains sans ordinateur, noms identiques, solo avec reprise, service worker).
6. Corrigé pendant les essais : le bouton « Afficher la table » dans la barre du haut faisait déborder le titre → déplacé sur sa propre ligne ; la boucle des ordinateurs est relancée si l'état est remplacé pendant son attente.

## 2026-11-29 — 5 : nouvelle identité visuelle « Néon » (mode sombre)

- Palette D : fond #12081F, surfaces #231238 / #2E1A4A, bordures #3A2260, texte #F5EEFF, texte secondaire #B9A6D6, accent #FF3EA5.
- Polices : Avenir Next, titres Didot (polices système d'iOS, aucune police chargée depuis le réseau : l'app reste locale et hors ligne).
- Couleurs : bloc `:root` de `index.html` (`--felt1`, `--gold`, `--cream`…).
- Le tapis bleu devient violet ; l'or devient le rose. Les faces de cartes ne changent pas.
- Vérifié par captures navigateur (390×844, mode sombre) : aucune erreur de script. Rendu réel sur iPhone / iPad Pro à valider par l'auteur.

## 2026-11-14 — livraison v3 : marge haute iPhone + correctif de cache
1. En-tête descendu sous la zone floutée d'iOS (iPhone, appli installée) : marge haute supplémentaire (même principe que 5 Rois v15, à valider sur l'appareil de l'auteur).
2. Cache : fichiers versionnés `?v=3` dans index.html et sw.js, installation du service worker avec `cache: 'reload'`, requêtes avec `cache: 'no-cache'`, réseau d'abord puis cache hors ligne. Version et nom du cache incrémentés ensemble.
3. Tests e2e OK.

## 2026-11-14 — Version 4 : en-tête sous la zone floutée d'iOS, cache
1. Alignement sur 5 Rois v15 (validé sur iPhone 16e) : barre d'état `apple-mobile-web-app-status-bar-style` = `default` ; marge haute 28 px sous la zone sûre, pour que le titre sorte de la zone floutée d'iOS (~75 pt).
2. `APP_VERSION` 4, cache `lecontrat-v4`, scripts `?v=4`.
3. Le réglage de barre d'état n'est lu qu'à l'installation : supprimer l'icône de l'écran d'accueil puis la rajouter depuis Safari.
4. Tests : e2e en ligne (74) OK.

## 2026-12-23 — 6 : correction du cache hors ligne

1. Cause : tous les jeux partagent la même adresse GitHub Pages, donc le même espace de caches. À l'activation, `sw.js` effaçait tous les caches sauf le sien, y compris ceux des autres applications, qui ne s'ouvraient alors plus hors ligne.
2. `sw.js` n'efface plus que les caches dont le nom commence par `lecontrat-v`.
3. `APP_VERSION` 6, cache `lecontrat-v6`, fichiers `?v=6`.
