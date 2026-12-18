# Cahier des charges : Markdown Repo Publisher

> Nom provisoire : **Markdown Repo Publisher**, slug `markdown-repo-publisher`, préfixe de code `mrp_` / namespace `MRP\`.
> Le slug ne doit pas commencer par une marque (« WordPress », « GitHub »…), c'est une règle de wordpress.org.

---

## 1. Contexte et problème

Sur WordPress, mettre à jour, relire ou traduire un article oblige à :

- avoir un compte sur le site ;
- naviguer dans le back-office ;
- éditer le contenu dans Gutenberg, où le texte est mélangé avec la mise en forme.

Ces étapes freinent les contributeurs, surtout les relecteurs et les traducteurs ponctuels.

**Solution :** les articles sont écrits en **Markdown** dans un **dépôt GitHub** (public ou privé). Le plugin lit ce dépôt, transforme le Markdown en HTML et publie les articles sur WordPress. Quand un commit arrive sur le dépôt, un **webhook GitHub** prévient le site, qui met à jour les articles concernés.

Les droits (qui peut écrire, relire, traduire, publier) sont gérés **dans GitHub**. Aucun compte WordPress n'est créé pour les contributeurs.

---

## 2. Acteurs et autorisations

| Acteur | Où il agit | Ce qu'il peut faire |
|---|---|---|
| **Administrateur WP** | WordPress | Installe le plugin, configure le dépôt, le token et le webhook, lance une synchronisation manuelle. |
| **Éditeur WP** (optionnel) | WordPress | Lance une synchronisation manuelle, consulte le journal. Pas accès au token. |
| **Rédacteur** | GitHub | Écrit ou modifie des `.md` sur une branche et ouvre une Pull Request. |
| **Traducteur** | GitHub | Ajoute ou modifie les fichiers d'une langue (`content/en/…`). Peut être limité à son dossier via `CODEOWNERS`. |
| **Relecteur / mainteneur du contenu** | GitHub | Relit et fusionne les PR dans la branche publiée (ex. `main`). **Fusionner = publier.** |
| **Développeur du plugin** | Dépôt du plugin | Fait évoluer le code (souvent avec une IA) en suivant `CONTRIBUTING.md` et `AGENTS.md`. |

Côté WordPress :

- les réglages demandent la capacité `manage_options` ;
- la synchro manuelle demande une capacité dédiée `mrp_sync`, donnée à l'administrateur à l'activation (et à l'éditeur si on le décide) ;
- les articles synchronisés ont un **auteur WordPress par défaut**, choisi dans les réglages. Les auteurs Git (nom affiché dans les commits) peuvent être stockés en métadonnée pour un affichage « Contributeurs », sans créer de compte.

Côté GitHub (bonnes pratiques à documenter pour le client) :

- protéger la branche publiée et exiger une relecture avant fusion ;
- utiliser `CODEOWNERS` pour attribuer les dossiers de langue aux traducteurs ;
- utiliser un **token fine-grained en lecture seule** (`Contents: Read`) limité au seul dépôt de contenu.

---

## 3. Fonctionnalités

Priorités : **M** = Must (obligatoire pour l'oral), **S** = Should (important), **C** = Could (bonus).

### 3.1 Connexion au dépôt (M)
- Réglages : propriétaire, nom du dépôt, branche, dossier racine du contenu.
- Token GitHub pour les **dépôts privés**. Il peut être défini dans `wp-config.php` (`MRP_GITHUB_TOKEN`, recommandé) ou saisi dans les réglages, où il est stocké **chiffré** et jamais réaffiché en clair.
- Bouton **« Tester la connexion »** qui affiche le nombre de fichiers Markdown trouvés.

### 3.2 En-tête des fichiers (front matter) (M)
Chaque fichier commence par un bloc YAML qui reprend la plupart des réglages d'un article WordPress :

```markdown
---
title: "Mon article"
slug: mon-article
type: post                 # post | page
status: draft              # draft | publish | pending | private
date: 2026-12-18 10:00
template: full-width       # modèle de page (thème classique ou bloc)
categories: [Tutoriels]
tags: [git, markdown]
excerpt: "Résumé court de l'article."
lang: fr
translation_key: mon-article   # relie les traductions entre elles
featured_image: images/cover.png
comments: false
---

Le contenu en **Markdown** commence ici.
```

- Seul `title` est obligatoire. Les autres champs ont des valeurs par défaut configurables (ex. `status: draft` par défaut pour éviter une publication accidentelle).
- Un champ inconnu ou une valeur invalide n'empêche pas la synchro : il produit un **avertissement** dans le journal.
- La liste des champs est extensible par un filtre WordPress (voir 5.4).

### 3.3 Structure du dépôt (M, configurable en S)
Structure par défaut :

```
content/
├── fr/
│   ├── posts/mon-article.md
│   └── pages/a-propos.md
├── en/
│   └── posts/my-article.md
└── images/
    └── cover.png
```

- Par défaut, la langue et le type viennent du chemin (`{lang}/{type}/`). Le front matter peut les remplacer.
- (S) Le motif de chemin est configurable dans les réglages.

### 3.4 Synchronisation (M)
- **Manuelle :** bouton « Synchroniser maintenant ».
- Chaque fichier est relié à un article par des métadonnées :
  - `_mrp_source_path` : chemin du fichier dans le dépôt ;
  - `_mrp_source_sha` : empreinte Git du fichier. Si elle n'a pas changé, on ne refait rien.
- Fichier ajouté : création de l'article. Fichier modifié : mise à jour. Fichier supprimé : article mis **à la corbeille** (jamais supprimé définitivement).
- **Journal** des dernières synchros (date, fichiers traités, erreurs) visible dans l'admin.

### 3.5 Mise à jour automatique par webhook (M)
- Route REST : `POST /wp-json/mrp/v1/webhook`.
- Vérification de la signature `X-Hub-Signature-256` (HMAC SHA-256 avec un secret généré par le plugin et affiché dans les réglages pour être copié dans GitHub). Une requête sans signature valide reçoit une **401**.
- Événement `ping` : on répond OK. Événement `push` sur la branche configurée : on lit les listes `added`, `modified` et `removed` des commits et on ne traite que les `.md` concernés.
- GitHub attend une réponse en moins de 10 secondes. Le webhook **met donc le travail en file** (WP-Cron, événement unique) et répond tout de suite `202 Accepted`.

### 3.6 Traductions (M pour le minimum, C pour Polylang)
- (M) Chaque article stocke sa langue (`_mrp_lang`) et sa clé de traduction (`_mrp_translation_key`).
- (M) Les articles d'une même clé sont reliés : balises `<link rel="alternate" hreflang="…">` dans le `<head>`, et un **sélecteur de langue** (shortcode `[mrp_languages]`).
- (C) Si **Polylang** est actif, le plugin utilise son API pour déclarer les langues et les traductions.
- Aucun compte WordPress n'est nécessaire : un traducteur n'a besoin que d'un accès au dépôt.

### 3.7 Rendu agréable et accessible (M)
- Conversion Markdown → HTML conforme à CommonMark + GitHub Flavored Markdown (tableaux, listes de tâches, liens automatiques).
- Le `title` sert de `<h1>`. Les `#` du contenu sont **décalés d'un niveau** (`#` → `<h2>`) pour garder une hiérarchie de titres correcte.
- Image sans texte alternatif : avertissement dans le journal.
- Le HTML produit est filtré par `wp_kses_post()` (pas de script injecté depuis le dépôt).
- Pas de CSS imposé : le thème du site garde la main sur le style.

### 3.8 Images du dépôt (S)
- Dans un dépôt privé, les images ne sont pas accessibles publiquement. Les images en chemin relatif (`images/cover.png`) sont donc **importées dans la médiathèque**, une seule fois par empreinte, et les liens sont réécrits.
- `featured_image` devient l'image mise en avant.

### 3.9 Confort dans l'admin WordPress (S)
- Sur un article géré par Git : bandeau « Cet article est géré depuis GitHub, vos modifications ici seront écrasées » et lien **« Modifier sur GitHub »**.
- Colonne « Source Git » dans la liste des articles.

### 3.10 Hors périmètre (pour l'instant)
- Synchro dans l'autre sens (WordPress → GitHub).
- Multisite.
- Autres forges (GitLab, Gitea) : l'architecture le permet, mais ce n'est pas développé.
- Fonctionnalités payantes : aucune pour l'instant, mais l'architecture le prévoit (voir 5.4).

---

## 4. Contraintes non fonctionnelles

| Contrainte | Réponse |
|---|---|
| Publication sur wordpress.org | Licence **GPLv2 ou plus**, `readme.txt` au format officiel, aucun code obfusqué, aucun appel externe non documenté, passage de **Plugin Check** sans erreur. |
| Durée de vie (mises à jour WP, PHP, SQL) | Uniquement les API WordPress (articles, métas, options, HTTP API, REST API, cron) et **aucune table SQL perso ni requête SQL brute**. En-têtes `Requires at least` et `Requires PHP: 8.1`, tests sur PHP 8.1 à 8.5. |
| Portabilité vers un autre CMS | Le cœur métier (parsing, règles de synchro, client GitHub) ne dépend pas de WordPress. WordPress est un « adaptateur » (voir 5.1). |
| Sécurité | Nonces et vérifications de capacité sur toutes les actions admin. Données entrantes nettoyées (`sanitize_*`), sorties échappées (`esc_*`). Signature HMAC du webhook vérifiée avec `hash_equals()`. Token chiffré, jamais affiché. |
| Performance | Empreinte Git pour éviter les retraitements. Synchro en tâche de fond. Respect des limites de l'API GitHub (5000 requêtes/h avec un token). |
| Internationalisation | Tous les textes de l'interface passent par `__()` / `esc_html__()` avec le text domain `markdown-repo-publisher`. |
| Travail à plusieurs, avec IA | Structure de code prévisible, `CONTRIBUTING.md`, `AGENTS.md` (règles pour les assistants IA), standards de code vérifiés automatiquement. |
| Langue | Code, commentaires et `readme.txt` en anglais (exigence de wordpress.org et contributeurs internationaux). Documentation projet dans `docs/` en français. |

---

## 5. Architecture

### 5.1 Principe : un cœur indépendant et des adaptateurs

```
             ┌────────────────────────────────────────┐
             │              Core (pur PHP)              │
             │  FrontMatterParser · MarkdownRenderer    │
             │  Document (objet article neutre)         │
             │  SyncService (règles de synchro)         │
             └───────────▲──────────────────▲──────────┘
                         │ interfaces       │
        ┌────────────────┴───┐        ┌─────┴──────────────────┐
        │  Source (dépôt)    │        │  Destination (CMS)      │
        │  GitHubSource      │        │  WordPressPostRepository│
        │  (plus tard GitLab)│        │  (plus tard autre CMS)  │
        └────────────────────┘        └─────────────────────────┘
```

- `Core` ne contient **aucune fonction WordPress**. On peut donc le tester avec PHPUnit sans installer WordPress, et le réutiliser sur un autre CMS.
- Les appels HTTP passent par une interface `HttpClient`. L'implémentation WordPress utilise `wp_remote_get()`.

### 5.2 Arborescence

```
final_project_wordpress_plugins/
├── docs/                          ← documentation projet (FR)
│   ├── cahier-des-charges.md
│   ├── installation.md
│   ├── front-matter.md
│   └── architecture.md
└── markdown-repo-publisher/       ← le plugin (ce qui part sur wordpress.org)
    ├── markdown-repo-publisher.php    ← en-tête + démarrage
    ├── uninstall.php
    ├── readme.txt
    ├── composer.json
    ├── phpcs.xml.dist
    ├── phpunit.xml.dist
    ├── src/
    │   ├── Core/                      ← indépendant de WordPress
    │   ├── Source/GitHub/
    │   └── WordPress/                 ← adaptateurs : Admin, Rest, Cron, PostRepository…
    ├── languages/
    ├── vendor/                        ← dépendances Composer (incluses dans le zip final)
    └── tests/
        └── Unit/
```

### 5.3 Dépendances
- `league/commonmark` : Markdown → HTML (CommonMark + GFM). Licence BSD, compatible GPL.
- `symfony/yaml` : lecture du front matter. Licence MIT, compatible GPL.
- Dev uniquement : `phpunit/phpunit`, `wp-coding-standards/wpcs` (PHPCS).
- (S) Préfixer les dépendances avec **Strauss** pour éviter un conflit si un autre plugin charge une autre version de la même bibliothèque.

### 5.4 Extensibilité (future version payante)
Le plugin expose des **hooks WordPress** documentés. Une extension payante pourra être un **plugin séparé** qui s'y branche, sans modifier le plugin gratuit :

- `mrp_front_matter_fields` (filtre) : ajouter ou modifier des champs d'en-tête ;
- `mrp_rendered_html` (filtre) : modifier le HTML produit ;
- `mrp_before_sync_document` / `mrp_after_sync_document` (actions) ;
- `mrp_sources` (filtre) : ajouter une autre source (GitLab…).

### 5.5 Données stockées

| Type | Clé | Contenu |
|---|---|---|
| Option | `mrp_settings` | dépôt, branche, dossier, auteur par défaut, statut par défaut… |
| Option | `mrp_token` | token chiffré (si pas dans `wp-config.php`), `autoload = no` |
| Option | `mrp_webhook_secret` | secret HMAC |
| Option | `mrp_sync_log` | les 50 derniers événements |
| Post meta | `_mrp_source_path`, `_mrp_source_sha`, `_mrp_lang`, `_mrp_translation_key` | lien fichier ↔ article |

À la désinstallation, les options sont supprimées. **Les articles sont conservés** : ils appartiennent au site.

---

## 6. Qualité et preuves de viabilité

| Élément | Outil | Ce qu'il prouve |
|---|---|---|
| Standards de code WordPress | PHPCS + WPCS (`composer lint`) | Code lisible, sécurisé (échappement, nonces), homogène |
| Tests unitaires du cœur | PHPUnit (`composer test`) | Parsing, front matter et règles de synchro fonctionnent |
| Conformité wordpress.org | Plugin Check | Le plugin est publiable |
| Intégration continue | GitHub Actions (lint + tests sur PHP 8.1 → 8.5) | Rien ne casse à chaque commit |
| Historique | Commits atomiques + `CHANGELOG.md` | Projet suivi et maintenable |
| Démo reproductible | Dépôt de contenu exemple | N'importe qui peut tester |

> CI : les workflows GitHub Actions doivent être à la racine d'un dépôt. Idéalement, le plugin aura son **propre dépôt** plus tard. Pour le rendu, on peut ajouter le workflow à la racine du dépôt du cours.

---

## 7. Stratégie de test

1. **Site Local** (`plugin-test.local`) avec le dossier du plugin relié par une jonction Windows et `WP_DEBUG_LOG` actif.
2. **Plugins d'aide :** Plugin Check, Query Monitor.
3. **Dépôt GitHub de contenu de test, privé**, avec quelques articles FR/EN, un brouillon et une image.
4. **Tests unitaires** pour le cœur (sans WordPress).
5. **Webhook en local :** GitHub ne peut pas joindre `*.local`. Deux options :
   - exposer le site avec un tunnel (Live Links de Local, ngrok ou cloudflared) ;
   - simuler l'appel avec un script qui envoie un faux `push` signé (fourni dans `docs/`). Pratique pour la démo, sans dépendre d'Internet.
6. **Recette manuelle :** activer, désactiver et désinstaller le plugin. Changer la version de PHP dans Local. Tester avec un thème par défaut.

---

## 8. Étapes de réalisation (= commits)

Chaque étape se termine par un test dans Local, puis un commit. Les messages de commit suivent le format `type: description` (`feat`, `fix`, `docs`, `chore`, `test`, `refactor`).

| # | Étape | Priorité | Résultat vérifiable | Commit |
|---|---|---|---|---|
| 0 | Cahier des charges | M | Ce document | `docs: add project specification` |
| 1 | Squelette + outillage : en-tête, `readme.txt`, licence, Composer et autoload PSR-4, PHPCS, `.gitignore` | M | Le plugin s'active sans erreur, `composer lint` passe | `chore: scaffold plugin and tooling` |
| 2 | Démarrage : classe `Plugin`, activation (capacité, secret webhook), désactivation, `uninstall.php` | M | Activation, désactivation et suppression propres | `feat: plugin lifecycle` |
| 3 | Page de réglages (Settings API) + stockage chiffré du token | M | Réglages enregistrés, token masqué | `feat: settings page` |
| 4 | Client GitHub : lister les `.md` et lire un fichier, avec dépôt privé | M | « Tester la connexion » affiche le nombre de fichiers | `feat: github source` |
| 5 | Cœur : front matter + Markdown → HTML + tests unitaires | M | `composer test` passe | `feat: markdown and front matter parsing` |
| 6 | Synchro manuelle : création, mise à jour et corbeille des articles, statut, template, taxonomies, journal | M | Les articles du dépôt apparaissent dans WP | `feat: manual sync` |
| 7 | Webhook : route REST, signature HMAC, file WP-Cron, script de simulation | M | Un commit sur GitHub met l'article à jour | `feat: github webhook` |
| 8 | Traductions : langue, clé, `hreflang`, shortcode sélecteur | M | Passage FR ↔ EN sur le site | `feat: translations` |
| 9 | Documentation : `installation.md`, `front-matter.md`, `architecture.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CHANGELOG.md` | M | Une personne peut installer seule | `docs: installation and contribution guides` |
| 10 | Qualité : CI GitHub Actions, Plugin Check sans erreur, fichier `.pot` | S | Badge CI vert | `ci: lint and tests workflow` |
| 11 | Images relatives → médiathèque, image mise en avant | S | Image d'un dépôt privé affichée | `feat: import repository images` |
| 12 | Confort admin : bandeau « géré par Git », lien « Modifier sur GitHub », colonne | S | Visible dans la liste des articles | `feat: admin notices and source column` |
| 13 | Polylang, motif de chemin configurable, préfixage Strauss | C | — | un commit par point |

---

## 9. Scénario de démo pour l'oral (15 min)

1. **Problème et solution** (2 min) : pourquoi Git + Markdown, qui fait quoi (tableau des acteurs).
2. **Architecture** (3 min) : cœur indépendant, adaptateurs, hooks pour une future version payante.
3. **Démo en direct** (6 min) :
   1. Réglages : dépôt privé, token, « Tester la connexion ».
   2. Synchro manuelle : les articles apparaissent, dont un brouillon.
   3. Modifier un `.md` sur GitHub, puis voir l'article mis à jour via le webhook (ou le script de simulation).
   4. Ouvrir la traduction EN avec le sélecteur de langue.
4. **Qualité** (2 min) : tests unitaires, PHPCS, Plugin Check, CI.
5. **Limites et suite** (2 min) : synchro inverse, autres forges, version payante.
