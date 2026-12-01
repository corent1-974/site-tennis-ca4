# Deux gestes, un projet de jeu — Tennis CA4

Site d'accompagnement EPS (cycle 4, classe de 4ᵉ) sur deux gestes du tennis : le service et le smash.

Projet de Corentin Bernier & Tom Agnan.

- Site en ligne : https://corent1-974.github.io/site-tennis-ca4/
- Tout le site tient dans un seul fichier : `index.html` (HTML + CSS + un peu de JavaScript).
- Hébergement : GitHub Pages, sur le compte GitHub de l'auteur. Le code appartient à ses auteurs
  et peut être déplacé chez n'importe quel autre hébergeur (Netlify, serveur de l'établissement…).

## Les mini-jeux (onglet Exercices)

- **Jeu 1 (service, 4 étapes)** : photos tirées de notre vidéo (`ETAPES_SERVICE` dans `index.html`).
- **Jeu 2 (service, niveau expert)** : 8 étapes à remettre dans l'ordre avec la description seule, sans photo
  ni titre (`ETAPES_SERVICE_EXPERT`).
- **Jeu 3 (smash, efficace ou pas)** : chaque situation est illustrée par un dessin simple (SVG), parce que nous
  n'avons pas filmé de gestes ratés. Les dessins sont décrits dans `SITUATIONS_SMASH` (champ `dessin`) et
  tracés par la fonction `dessin()`.

## Vidéos et photos (dossier `media/`)

- Toutes les vidéos et images viennent de nos propres vidéos. Les vidéos des pages sont en paysage (1280×720) :
  vidéo verticale au centre, fond flouté sur les côtés.
- `service-explication.mp4` (page Service) : vidéo commentée par Corentin (2 min 23, 6,6 Mo), avec arrêts sur
  image et ralentis calés sur la voix. Sous-titres dans `service-explication.vtt` (désactivés par défaut,
  activables dans le lecteur).
- `smash-explication.mp4` (page Smash) : vidéo commentée par Tom (1 min 43, 7,3 Mo, portrait 720×960) :
  comment on arrive au smash, puis les pieds, le bras libre et le point de contact, avec ralentis et arrêts sur
  image. Sous-titres incrustés dans l'image, filtre pour corriger les plans à contre-jour.
- `gestes.mp4` (accueil, 9 s) : un point joué en continu : service de profil puis de dos (changement de caméra),
  échange jusqu'à la balle haute, puis smash de Tom vu de près. Vitesse réelle, sans son, H.264.
  Une image d'affiche `*-poster.jpg` s'affiche avant la lecture de chaque vidéo.
  (`smash.mp4` est l'ancienne vidéo du smash, sans son, qui n'est plus utilisée.)
- `service-1-position.jpg` … `service-4-accompagnement.jpg` et `smash-1-placement.jpg` … `smash-4-transfert.jpg` :
  images fixes des étapes. Celles du service servent aussi au mini-jeu « remets les étapes dans l'ordre ».
  `service-carte.jpg` et `smash-carte.jpg` : cartes de l'accueil.
- Les vidéos ne se lancent pas toutes seules (lecture avec les contrôles, en boucle, sans son).

## Avant d'ajouter des photos ou des vidéos

- **Texte alternatif** : chaque image doit avoir une description (attribut `alt`). Dans les mini-jeux, elle est
  ajoutée automatiquement à partir du texte de la carte. Pour les autres images, écrire par exemple
  `<img src="service-1.jpg" alt="Joueur de profil au service, bras de lancer tendu">`.
- **Droit à l'image** : pour filmer ou photographier une personne, il faut son accord écrit, et pour un mineur
  celui de ses parents.
- **Droits d'auteur** : n'utiliser que vos propres photos ou des images dont la licence autorise la réutilisation.

## Conformité (vérifiée le 14 octobre 2026)

- Aucune donnée personnelle collectée, aucun cookie, aucun service tiers (polices hébergées dans `fonts/`).
- Seul enregistrement sur l'appareil : les cases cochées (`criteres-service`, `criteres-smash`), après une action
  de l'utilisateur, effaçables depuis la page Cookies : exempté de consentement (fonctionnalité demandée par l'utilisateur).
- Pages : mentions légales, confidentialité, cookies, conditions d'utilisation (liens en bas de page).
- Contrastes vérifiés (WCAG 2.1 AA) et test automatique axe-core sans erreur sur toutes les pages.
