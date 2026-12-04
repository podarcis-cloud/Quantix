# QUANTIX — Audit de diffusion (R537, 4 décembre 2026)

But : mesurer l'écart entre le jeu actuel (site statique GitHub Pages, iPhone d'abord) et une application diffusable et
professionnelle. **Rien n'est décidé ici** : état, risque, recommandation et effort par rubrique, puis les décisions
qui reviennent à Simon.

Légende du risque : **Élevé** = bloque une diffusion publique ou un store · **Moyen** = visible par les joueurs ou
coûteux plus tard · **Faible** = finition.

## 1. État par rubrique

| Rubrique | État (R537) | Risque | Recommandation | Effort |
|---|---|---|---|---|
| Stabilité du code | Boucle d'images protégée (une exception ne fige plus le jeu), voile « Réessayer », journal local des 12 dernières erreurs (`QXERR.liste()`). 144 niveaux chargés et lancés sans erreur JS (Chromium). Perte du contexte WebGL des ferrofluides gérée (repli 2D, reprise). | Moyen | Tester sur 2–3 iPhone réels (ancien et récent) ; montrer le journal d'erreurs dans le panneau de diagnostic. | 1 j |
| Stabilité iPhone (mémoire) | R536 créait ≈ 1 500 canevas à chaque changement de niveau (atlas de particules recuits) : cause plausible des plantages sur iPhone (limite de mémoire des canevas de Safari). R537 : maîtres d'atlas en cache, ≈ 130 canevas par niveau (−90 %). Écouteurs, canevas du DOM et mémoire JS stables sur 60 changements de niveau. | Moyen | Vérifier sur iPhone le parcours Magnétisme → Faille → Fluides (là où ça plantait). | 0,5 j |
| Performance | Blocage au changement de niveau (CPU ×4) : 2,2 s → 0,8 s. Démarrage : 63 requêtes, 4,2 Mo non compressés (≈ 2,2 Mo de JS, ≈ 0,6 Mo une fois gzip par Pages). L'atlas des nervures (620 Ko) n'est plus chargé avec l'accueil. | Moyen | Charger `qxanciens.js` (340 Ko) et les 12 images du sélecteur (1,2 Mo) seulement à l'entrée en jeu / sur la carte ; supprimer le doublon `ferro4` (visuals.js / qxanciens.js). | 1–2 j |
| Hors ligne / PWA | Manifeste complété (id, catégories), balises iOS (écran d'accueil, barre d'état noire, titre). **Service worker prêt mais NON publié** (commit local séparé) : cache versionné par le build, réseau d'abord pour la page, coupe-circuit `?sw=0`, mise à jour R537→R538 testée (jamais l'ancienne version), bandeau « Hors ligne ». | Moyen | Publier le service worker après un essai sur iPhone (installer sur l'écran d'accueil, mode avion, mise à jour). | 0,5 j |
| Accessibilité | `lang` à jour (FR/EN), tous les boutons ont un nom. Cibles tactiles portées à 44 px sans changer le dessin (boutons ronds du jeu, interrupteurs). Restent : curseurs de volume (22 px de haut), boutons texte des Paramètres (37 px), libellés ARIA seulement en français, réglage système « réduire les animations » non lu (choix R296 : seule l'option du jeu compte). Petit texte du build (9 px, contraste 3:1). | Faible | Libellés ARIA traduits ; lire `prefers-reduced-motion` au premier lancement pour pré-cocher l'option. | 0,5 j |
| Données et consentement | Panneau « Ce que collecte Quantix » (voir, comprendre, effacer) présent. Envoi réseau des parties **seulement après un Oui explicite** (`quantix.runs.consent2 = 'yes'`). Journal d'événements gardé localement avant réponse. | Moyen | Rédiger une **politique de confidentialité** (page publique, obligatoire pour les stores) : données, finalité, durée, contact, droit d'effacement côté serveur (Worker Cloudflare). | 0,5 j + relecture |
| Polices (RGPD) | Google Fonts chargées depuis Google : l'adresse IP du joueur part chez Google sans consentement (jugement LG München, 2022). Hors ligne, les polices manquent sans service worker. | Moyen | Héberger les 3 polices dans le site (licence OFL, quelques centaines de Ko) : plus de requête tierce, hors ligne complet. | 0,5 j |
| Mentions légales | Aucune page « À propos / mentions » (éditeur, contact, hébergeur). Écran de fin avec remerciements et crédits. | Moyen | Page « À propos » : éditeur, contact, hébergeur, version, crédits, licences. | 0,5 j |
| Licences | Code sous licence MIT (dépôt public : tout le monde peut réutiliser le jeu, y compris commercialement). Polices : OFL (OK). `lame.min.js` (Quantone) : LGPL. **Samples et rendus audio, images des mondes : provenance non documentée.** | Élevé | Inventaire des sources (samples, packs, images générées) avec leur licence ; vérifier que la licence MIT voulue s'applique aussi aux images et aux sons. | 1 j |
| Nom / marque | « QUANTIX » : nom très utilisé (logiciels, entreprises). Non vérifié. | Élevé (si store ou commerce) | Recherche d'antériorité (EUIPO, App Store, Google Play) avant toute communication. | 0,5 j |
| Icône et captures de store | Icônes 180/192/512 PNG opaques (OK pour iOS ; pas de variante « maskable » Android). Aucune capture d'écran de store, image de partage 1200×630 présente. | Faible | Icône maskable ; 5 captures 6,7" et 6,1" ; courte vidéo. | 1 j |
| Version | Un seul repère `BUILD` (R537) tamponné partout par `tools/stamp.sh` (y compris les chargements à la demande et le service worker). Pas de numéro de version public (1.0…). | Faible | Numéro public lisible (ex. 0.9 bêta) à côté du build. | 0,1 j |
| Collecte de plantages | Journal local seulement (12 dernières erreurs), jamais envoyé. Le journal d'événements contient un type `er` (erreur script) envoyé seulement avec le consentement. | Moyen | Joindre le journal QXERR au rapport « Copier le diagnostic » ; décider si les erreurs partent avec le consentement existant. | 0,5 j |
| Tests sur appareils | Tous les tests sont en Chromium (Playwright, 390×844, GPU logiciel). **Aucun test automatisé sur Safari iOS réel.** Fluidité iPhone non mesurée ici. | Élevé | Session de tests guidée sur iPhone (liste : Recommencer en Magnétisme, appel/Siri pendant la musique, verrouillage, 30 niveaux d'affilée, hors ligne). | 0,5 j |
| Publication du site | Le site publié contient aussi `docs/` (notes internes, stratégie, monétisation), `tools/`, `worker/`, `admin.html`. | Moyen | Exclure `docs/`, `tools/` et `worker/` du site publié (le workflow peut les retirer de `_site`) — à décider : certains liens d'aperçu y pointent peut-être. | 0,1 j |
| Taille du zip | 22,2 Mo compressé, 28,2 Mo décompressé (R532 : 27,8 Mo décompressé, donc pas +5 Mo : le 27,8 était la taille décompressée). Le zip du jeu contient aussi `studio/` et `tools/` (≈ 4,7 Mo), déjà livrés par `QUANTONE.zip`. `assets/audio/w2/r12.mp3` (296 Ko) n'est lu par aucun code. | Faible | Revenir à `tools/make-zip.sh` (jeu sans studio/tools) ; décider du sort de `r12.mp3`. | 0,1 j |

## 2. Décisions pour Simon (courtes, par priorité)

1. **Service worker (hors ligne)** : prêt et testé en local, mis de côté dans un commit non publié. Le publier après un essai sur ton iPhone ? (Reco : oui.)
2. **Licences des sons et des images** : d'où viennent les samples, les packs et les illustrations ? Sans cet inventaire, pas de store ni de diffusion large.
3. **Nom « QUANTIX »** : lancer une recherche d'antériorité avant d'en parler publiquement ?
4. **Politique de confidentialité + page « À propos »** : je peux rédiger un brouillon à relire.
5. **Polices Google** : les héberger dans le site (vie privée et hors ligne) ? (Reco : oui, aucun changement visible.)
6. **Docs internes publiées sur Pages** (`docs/`, `tools/`, stratégie, monétisation) : les retirer du site public ?
7. **Licence MIT du dépôt public** : voulue pour le code ET les contenus (niveaux, images, sons) ?
8. **Problèmes de conception relevés par les tests** (existaient avant R537) : niveaux 28 et 29 se réussissent sans tapis, la solution de référence du niveau 51 ne prend pas le noyau, niveaux 110, 117, 118 et 119 sans solution de référence (non vérifiables par les outils) : à revoir un jour ?
9. **Réglage système « réduire les animations »** : le lire au premier lancement (choix R296 à revoir) ?
