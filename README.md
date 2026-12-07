# Encarto : FERMÉ le 7 décembre 2026

Décision de Jeremy : Encarto est fermé. Toutes les pages redirigent vers https://pdfdemarches.fr/?src=encarto, e.js et ia.js ne font plus rien. Le code reste dans outils/ pour mémoire.

# Encarto

**La publicité qui se lit, sur des sites qu'on lit vraiment.**
Régie publicitaire en libre-service pour les sites web en français et en anglais.

[Site](https://encartoads.com/) · [Nos formats](https://encartoads.com/formats/) · [Espace annonceur](https://encartoads.com/compte/) · [Espace éditeur](https://encartoads.com/editeur/) · [English](#english)

---

## Comment ça marche

Encarto relie deux publics :

- **les annonceurs**, qui créent une annonce (titre, texte, image, lien) et paient à l'affichage, au prix qu'ils fixent ;
- **les éditeurs de sites**, qui collent une ligne de code et touchent 50 % des revenus.

Chaque annonce et chaque site sont vérifiés à la main avant toute diffusion.

## Les formats

Une même annonce s'affiche dans 4 formats. L'éditeur choisit ceux qu'il accepte, site par site.

| Format | Où | Prix |
|---|---|---|
| Encart dans l'article | Entre deux paragraphes, placé automatiquement | Prix fixé par l'annonceur |
| Emplacement au choix | Barre latérale, sous un outil, bas de page | Prix fixé par l'annonceur |
| Encart flottant | Petite barre en bas ou en haut de l'écran, fermable | Affichage compté double |
| Plein écran | Entre deux pages, jamais à la première, fermable | Affichage compté double |

Démonstration de chaque format : [encartoads.com/formats](https://encartoads.com/formats/)

## Pour les annonceurs

- Compte gratuit, sans mot de passe (code reçu par e-mail).
- Prix libre pour 1000 affichages, à partir de 1 €. Les clics ne sont pas facturés.
- Crédit à partir de 5 €, sans abonnement. La diffusion s'arrête quand le crédit est épuisé.
- Ciblage : tout le réseau, certains thèmes, ou certains sites choisis un par un.
- Statistiques en direct : affichages, clics, coût par clic.
- **Offre de lancement : 10 € de crédit offerts jusqu'au 31 janvier 2027.**

## Pour les éditeurs

Aucun minimum de taille ni de visites. Collez cette ligne une fois, juste avant `</body>` :

```html
<script async src="https://encartoads.com/e.js"></script>
```

Codes facultatifs :

```html
<!-- Un encart à l'endroit de votre choix (jusqu'à 3 par page) -->
<div data-encarto-place></div>

<!-- Aucune annonce sur cette page -->
<div data-encarto="off"></div>
```

Tout le reste se règle dans l'espace éditeur, à tout moment : nombre d'encarts par page, placement automatique ou manuel, encart flottant (en haut ou en bas), plein écran et sa fréquence.

**Gains** : 50 % des annonces payantes, 0,05 € les 1000 affichages sur les annonces d'Encarto, et 10 % de parrainage pendant 12 mois. Paiement PayPal dès 10 €, après 30 jours de vérification du trafic.

## Qualité et confiance

- Navigateur réel exigé, annonce visible au moins une seconde, un lecteur compté une fois par jour.
- Aucun cookie publicitaire, aucun pistage des lecteurs.
- Pas de son, pas de pop-up surprise. Contenus pour adultes et jeux d'argent refusés.

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| `index.html`, `formats/`, `parrainage/`, `mentions-legales/` | Pages publiques |
| `compte/`, `editeur/` | Espaces annonceur et éditeur |
| `en/` | Version anglaise (générée) |
| `e.js` | Script installé sur les sites : affiche les encarts et compte les affichages |
| `ia.js` | Assistant IA « Une question ? » |
| `outils/` | Générateurs des pages (`accueil.py`, `formats.py`, `build_en.py`, `tr.json`) et code du serveur (`fonction/index.ts`) |

Le serveur tourne sur Supabase (fonction `encarto`). Aucune clé ni aucun secret n'est stocké dans ce dépôt.

---

<a id="english"></a>

## English

**Ads that get read, right inside the article.** Encarto is a self-serve ad network for websites in English and French.

- **Advertisers** create an ad once and pay per impression at the price they set (from €1 per 1,000). Credit from €5, no subscription. **€10 free until January 31, 2027.**
- **Publishers** paste one line of code and earn 50% of the revenue. No minimum traffic. Payouts by PayPal from €10.
- **4 formats**: in-article, chosen slot (sidebar...), floating bar (top or bottom) and full screen between pages. Floating and full screen count double.

```html
<script async src="https://encartoads.com/e.js"></script>
```

[Website](https://encartoads.com/en/) · [Formats](https://encartoads.com/en/formats/) · [Advertise](https://encartoads.com/en/compte/) · [Publishers](https://encartoads.com/en/editeur/)

---

© Encarto. Tous droits réservés. [Mentions légales](https://encartoads.com/mentions-legales/)
