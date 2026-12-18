# BKS CHR — Livraison « finition commerciale, esthétique et SEO » (17/12/2026)

## Verdicts

| Décision | Verdict | Condition |
|---|---|---|
| Recette avec Ahmed | **GO conditionnel** | Deux préalables avant de lui ouvrir l’accès : (1) publier cette branche sur un aperçu Lovable (aujourd’hui aucune URL de préproduction ne porte ce code) ; (2) appliquer `BKS-CASSELIN-20-STAGED.sql` sur une base de recette, ou en production avec le GO DG. Sans (2), les cartes affichent l’ancienne remise de 10 % et le bandeau −20 % reste masqué. |
| Ouverture commerciale | **NO-GO** | Sept prérequis bloquants, détaillés au § 8 : grille de livraison, CGV et `published`, audit tarifaire sur les 1 080 références réelles, base HT confirmée, 96 titres, DNS Resend et redirections d’authentification, Stripe. |

## 1. Point de départ vérifié

- Dépôt `aelhamri-art/chr-b8f3b36c`. Le dernier commit synchronisé par Lovable est `b9993c3`, tête de `claude/bks-p0-stabilisation`. `main` est en retard ; `5c6f332` n’est qu’un repère historique.
- Branche livrée : `claude/bks-chr-commercial-seo-b099wj`, partie de `b9993c3`. Le code est au commit `83eacc8`, ce rapport au commit suivant. Les travaux admin ne sont pas touchés : `/aximus` et `/os` passent le test de routage de production sur le worker construit.
- **Non vérifié : bks-chr.com, www et les aperçus Lovable.** L’accès réseau à ces hôtes et à la base Supabase a été refusé pour cette session. Toute la recette a donc tourné sur le worker de production construit localement (`vite build`, puis `wrangler dev`), avec des doublures locales de Supabase, Stripe et de la messagerie.
- Captures « avant » prises sur `b9993c3` : `recette-bks/avant/`. Captures « après » prises sur le worker construit : `recette-bks/apres/`. Chaque jeu couvre l’accueil, une liste, une fiche et le panier, à 390 et 1 440 px, en vue écran et pleine page.

## 2. Failles dans les hypothèses du mandat

1. **« Accueil → … → paiement → confirmation » n’est pas réalisable aujourd’hui.** Deux raisons :
   - aucun tarif de livraison n’existe (BKS ne détient pas le stock) ;
   - Stripe n’est branché que sur des commandes issues d’un devis officiel accepté (`bks_stripe_due`).

   Afficher un paiement immédiat obligerait soit à inventer les frais de port, soit à encaisser un montant faux. Le parcours livré est donc : panier → compte → adresse de livraison et récapitulatif → « Envoyer ma commande pour confirmation ». Le serveur fige alors les prix. BKS confirme ensuite la livraison, et le client règle en ligne depuis cette confirmation. **Proposition :** une grille de livraison par zone et par tranche de poids ou de volume, fournie par Ahmed. Elle permettra le paiement direct sans reprise graphique, car l’étape « Règlement » existe déjà.
2. **« −20 % sur tout le catalogue » ne se vérifie pas sur ce que je pouvais lire.** Le contrôle porte sur l’extraction (586 références, prix « non validés »). La production compte 1 080 références selon la recette admin du 16/12. Le chiffre exact exige de lancer `BKS-CASSELIN-20-AUDIT.sql` sur la base réelle.
3. **Référence de comparaison.** Le prix barré, libellé « Prix catalogue fournisseur HT », est le tarif Casselin 2026 (`catalog_price_minor`, transfert vérifié). Il n’est justifiable que si ce tarif est bien un prix public HT. L’extraction ne dit ni HT ni TTC ; seule la recette admin dit HT. Ahmed doit le confirmer par écrit, sinon le prix barré doit être retiré.

## 3. Ce qui est livré, par section du mandat

**§2 Premier écran.**
- En haut, un bandeau rouge « Casselin −20 % » qui ouvre `/catalogue?offre=casselin`. Il n’apparaît que si le serveur renvoie réellement une remise de 2 000 points de base.
- Un titre court, puis la recherche « Rechercher un équipement ou une référence », le panier et le compte.
- De vrais produits, avec prix HT remisé et bouton « Ajouter », visibles dès le premier écran à 1 440, 390 et 320 px.
- Métiers dans l’ordre Restaurant → Pizzeria → Fast-food → Boulangerie-pâtisserie → Bar et café → Hôtel. L’ordre est le même dans les puces, les cartes de l’accueil, le sélecteur de projet et `/metier/:id`. « Tout le catalogue » reste toujours proposé.
- Les blocs « engagements » et « clôture » sont retirés de l’accueil.

**§3 Offre exacte.**
- Le prix fait autorité côté serveur, dans la projection `storefront_catalog` et dans l’instantané de `request_storefront_quote`.
- Le navigateur n’affiche une remise que si prix = arrondi(référence × (10 000 − remise) / 10 000).
- La carte montre le badge et le prix barré qualifié. La fiche montre l’économie en €. Le panier et le récapitulatif montrent la ventilation : prix catalogue, remise −20 %, total HT remisé.
- Un prix absent ou invalide donne « Prix sur devis », sans achat à 0 € et sans `Offer` chiffrée dans les données structurées.
- La politique Casselin est préparée en SQL : application, garde anti-cumul (10 % refusé, étoiles forcées à 0), expiration automatique et retour arrière exact. Le test PostgreSQL isolé est entièrement PASS. Un fournisseur futur garde sa propre politique, et les devis déjà émis gardent leur montant.

**§4 Leviers de vente.**
- Cartes : deux critères tirés des données source (capacité et diamètre, litres et puissance/alimentation, dimensions de plaque…). Les dimensions de chambre ne sont plus prises pour l’encombrement.
- Recherche par référence, nom et famille. Le retour d’une fiche conserve les filtres (dans l’URL) et la position.
- Après un ajout : « Continuer mes achats » ou « Voir le panier (n) », sans fenêtre modale, avec fermeture par Échap.
- Le panier se transforme en projet sans ressaisie.
- Fiche : livraison et conditions, barre d’achat fixe sur mobile.
- Pop-up : une seule fois par session, après trois familles consultées. Il se ferme au clavier et au toucher, et n’apparaît jamais sur le panier, la commande, le paiement ou le compte.
- Ni compte à rebours, ni faux stock, ni faux avis. L’« objectif 24 h » interne n’est plus affiché au client.

**§5 Parcours.**
- La commande est enregistrée comme devis (`storefront_quote`) avec l’adresse de livraison. La référence est donnée au client, le texte est honnête (« aucun débit »), et un retour arrière ne crée pas de doublon.
- Projet : Maroc / Afrique de l’Ouest / Europe (France incluse) / Ailleurs, puis pays, ville, métier obligatoire, liste reprise du panier et contact. Une note explique quand arrive le devis (transport et taxes chiffrés hors de France). Aucune offre de prise de mesures n’est proposée.
- Paiement :
  - succès affiché seulement après confirmation serveur ;
  - annulation : message utile, commande toujours due, reprise sans doublon ;
  - échec : « Paiement non confirmé ».
- Les retours Stripe et les liens de confirmation par e-mail visent encore `/chr/index.html` (adresse déjà autorisée côté authentification). La page bascule alors d’elle-même vers l’URL stable.

**§6 SEO et mesure.**
- URL stables, rendues par le serveur : `/`, `/catalogue`, `/produit/:handle`, `/metier/:id`, pages légales. Chacune porte titre, H1, canonique, `Product`/`Offer` (même prix HT que la page, sans avis ni note), fil d’Ariane, sitemap et robots.
- Les anciens liens `#/…` et `?bks_route=` sont redirigés.
- Ne sont pas indexés : panier, commande, compte, connexion, paiement, devis, formulaire de financement et combinaisons de filtres.
- Tant que `BKS_SEO_INDEXABLE=true` et `BKS_PUBLIC_ORIGIN=https://bks-chr.com` ne sont pas posés et que la requête ne vient pas de ce domaine, tout le site répond `noindex` et `Disallow: /`. Les préviews ne sont donc jamais indexées.
- Repli d’urgence : `BKS_NATIVE_ROUTES=false` rétablit l’ancien affichage en iframe.
- Mesure : `dataLayer` uniquement, sans aucun appel réseau. Événements suivis : `view_promotion`, `search`, `select_item`, `view_item`, `add_to_cart`, `begin_checkout`, `generate_lead` (commande et projet), `purchase` (dédoublonné par identifiant) et `project_prompt_*`. Les e-mails et numéros de téléphone sont écartés.

## 4. Contrôle tarifaire intégral (extraction disponible)

Fichiers : `docs/bks/controle/BKS-CASSELIN-20-CONTROLE-EXTRACTION.md` et `.csv`. Règle appliquée : arrondi au centime, demi-centime vers le haut.

| Indicateur | Nombre |
|---|---:|
| Références Casselin | 586 |
| Actives | 586 |
| Tarifées | 586 |
| Correctement remisées −20 % | 586 |
| Sans prix → « Prix sur devis » | 0 |
| En anomalie | 0 |
| Prix public à 0 € | 0 |
| Titres à corriger (extraction concaténée) | 96 |

Totaux : 1 105 970,00 € de référence ; 884 776,00 € remisés ; économie de 221 194,00 € (20,0000 %).

**Limite :** ce sont 586 références de l’extraction, pas les 1 080 de la production. Le chiffre opposable viendra de `BKS-CASSELIN-20-AUDIT.sql` lancé sur la base (lecture seule), ou de `node scripts/bks-casselin-audit.mjs --projected <export>`.

## 5. Recette A–I — 53/53 contrôles OK

Conditions : script `tests/bks-recette-a-i.cjs`, rejoué sur le worker construit (`wrangler dev`), le 17/12/2026. Preuves : `recette-bks/preuves-a-i/` (captures et `resultats.json`).

« Réel » signifie : navigateur Chromium réel, code de production construit, serveur réel. Les données, l’authentification, Stripe et la messagerie sont des doublures.

| Scénario | Résultat | Réel | Simulé |
|---|---|---|---|
| A — saisie de la référence exacte CFRPE435, puis ajout (390 et 1 440 px) | 10/10 | Recherche, 1er résultat exact, panneau d’ajout, Échap, événements `search` et `add_to_cart` | Catalogue (doublure) |
| B — Pizzeria, deux fours comparés, filtres retrouvés | 8/8 | Ordre des métiers, 3 entrées métier (12 à 15 produits), 2 critères par carte, retour de fiche (URL et position identiques), deux fiches comparées | Catalogue |
| C — Fast-food, quantité passée à 3 | 6/6 | 717,60 € dans le panier = dans le récapitulatif = dans l’instantané serveur ; ventilation de la remise ; adresse transmise ; `begin_checkout` puis `generate_lead` | Base et accusés de réception (doublure ; types réels `quote_received` et `admin_request_received` non sollicités) |
| D — compte créé depuis le panier | 3/3 | Lien sur le domaine du site, atterrissage sur `/compte` (URL stable), panier retrouvé sur le même appareil, ouverture depuis une session neuve | Envoi de l’e-mail et vérification GoTrue |
| E — annulation ou échec du paiement | 6/6 | Retour arrière sans seconde commande, écrans d’annulation, de succès en attente, d’échec et de succès confirmé ; une seule session Stripe | **Stripe entièrement simulé** (disponibilité, page, webhook) |
| F — Dakar, puis Maroc, Europe et ailleurs | 8/8 | Sélecteur, reprise du panier, pays, ville, métier et références dans la demande, 5 demandes visibles dans l’espace client | Réception dans l’admin BKS (API locale) |
| G — sans prix, ancien devis, futur fournisseur | 3/3 | « Prix sur devis » sans `Offer` chiffrée ; futur fournisseur à 450,00 € sans badge ; ancien devis inchangé (test PostgreSQL) | Catalogue |
| H — fiche ouverte directement sur mobile | 4/4 | HTTP 200, titre, H1, canonique, JSON-LD au prix affiché (1199.20) ; offre, barre d’achat, panier ; `view_item` | Catalogue côté serveur (doublure) |
| I — demande traitée par l’admin | 1/1 | Pastille « Prise en charge » dans l’espace client | **Action admin et e-mail `request_contacted` forcés** |
| Transverse | 4/4 | 320 px sans débordement sur 6 pages ; Tab avec focus visible ; pop-up (Échap, une fois, jamais sur le panier) ; stabilité de mise en page 0,002 | Temps de chargement non représentatifs |

Défauts trouvés par la recette et corrigés :
- La mesure écartait l’identifiant de commande, qu’elle prenait pour un numéro de téléphone.
- Le pop-up était consommé sans avoir été vu.
- Le bouton du pop-up était illisible.
- Le formulaire `/financement/projet` renvoyait 404 au rechargement.
- La bulle « Conseiller » masquait le bouton « Retirer » du panier sur mobile.
- Les critères des cartes étaient tronqués.

Suites existantes :
- Vertes : recette P0 (adaptée au nouveau parcours), routage de production, 135 tests unitaires, `tsc` et build.
- Déjà en échec sur `b9993c3`, donc antérieures à ce travail : `bks-financing-preview` (1 test), continuité admin, et trois scripts de catalogue navigateur.

## 6. Tableau de lecture de la mesure

| Symptôme | Problème de… | À regarder |
|---|---|---|
| Visites, mais peu de `search` ou de `select_item` | Découverte | Bandeau, recherche, entrées métier |
| Des `select_item` / `view_item`, mais peu de `add_to_cart` | Fiche | Prix, critères, photo |
| Des `add_to_cart`, mais peu de `begin_checkout` | Panier | Total, ventilation, livraison |
| Des `begin_checkout`, mais peu de `generate_lead` (commande) | Compte ou adresse | Inscription, confirmation par e-mail |
| `generate_lead`, puis peu de `purchase` | Confirmation ou paiement | Délai de confirmation BKS, Stripe |

Aucun outil d’analyse n’est branché aujourd’hui et aucun bandeau de consentement n’existe. Les événements restent dans la page tant que BKS n’a pas choisi ces deux éléments.

## 7. Actions restantes pour activer Stripe

Le contrat de mise en service est dans `tests/bks-commerce-activation.md`.

1. Appliquer les migrations SQL Stripe déjà préparées, avec le GO DG.
2. Poser côté serveur `BKS_STRIPE_SECRET_KEY`, `BKS_STRIPE_WEBHOOK_SECRET` et `BKS_STRIPE_RETURN_ORIGIN=https://bks-chr.com`, en gardant `BKS_STRIPE_ENABLED=false`.
3. Déclarer le webhook `https://bks-chr.com/api/bks/stripe-webhook` (session terminée, paiement asynchrone réussi, session expirée).
4. Passer `published=true` et publier des CGV d’au moins 100 caractères (contrôlé par `bks_stripe_due`).
5. Paiement test en mode test Stripe : échec, annulation, expiration, doublon, montant différent, puis remboursement et rapprochement.
6. Seulement ensuite, `BKS_STRIPE_ENABLED=true`. Aucune reprise graphique n’est nécessaire : écrans de règlement, retours et statuts sont livrés.

## 8. Ouvrir le domaine — prérequis autres que Stripe

1. **Grille de livraison.**
   - Preuve : aucune source de frais de port dans le code ni dans le schéma.
   - Impact : pas de paiement direct depuis le panier ; chaque commande passe par une confirmation BKS.
2. **CGV, mentions et `published`.**
   - Preuve : `published=false` ; CGV V1.1 « en validation » ; mentions incomplètes (e-mail, téléphone, hébergeur, TVA) selon `docs/bks/OUVERTURE-DEVIS-PUBLICS.md`.
   - Impact : ouverture juridiquement fragile ; en production, `request_storefront_quote` peut exiger `published`.
3. **Remise Casselin.**
   - Preuve : `BKS-CASSELIN-20-STAGED.sql` n’est pas appliqué.
   - Impact : la production affiche encore 10 % et des étoiles.
   - À faire : l’appliquer, puis lancer l’audit sur les 1 080 références et corriger toute exception.
4. **Base HT du tarif Casselin.**
   - Preuve : non indiquée dans l’extraction.
   - Impact : le prix barré n’est pas défendable sans confirmation écrite.
5. **96 titres concaténés** (liste dans le rapport de contrôle).
   - Impact : cartes et fiches peu lisibles, mauvais titres SEO.
6. **E-mails.**
   - Preuve : DKIM et SPF d’axiumgroup.fr en échec (`tests/bks-commerce-activation.md`).
   - Impact : les e-mails BKS risquent les indésirables ou le rejet.
   - Le SMTP d’authentification est partagé entre applications : ne pas le modifier sans cadrage.
   - Rien n’a pu être vérifié ici, ni « accepté par Resend » ni « reçu en boîte ».
7. **Authentification.**
   - À vérifier dans Supabase Auth : l’URL du site et la liste de redirection doivent contenir `https://bks-chr.com/chr/index.html` (et www), et non localhost.
   - Le navigateur passe ensuite automatiquement sur l’URL stable.
8. **Domaine.**
   - Vérifier le DNS et le HTTPS de bks-chr.com et de www, puis la redirection www → domaine nu.
   - Ensuite poser `BKS_PUBLIC_ORIGIN` et `BKS_SEO_INDEXABLE=true`, et déclarer `https://bks-chr.com/sitemap.xml` dans la Search Console.
9. **Photos réelles.** La recette a utilisé des vignettes de test. La recette avec Ahmed doit être faite sur les photos de production.
10. **Mesure.** Choisir l’outil d’analyse et le bandeau de consentement avant de brancher `dataLayer`.

## 9. Rejouer la recette

```
bun run build
npx wrangler@4 dev --config .output/server/wrangler.json --port 4173 --var BKS_SSR_RPC_ORIGIN:http://127.0.0.1:8799
node tests/bks-mock-rpc-server.cjs 8799 casselin20
node tests/bks-recette-a-i.cjs test-output/recette http://127.0.0.1:4173
node tests/bks-capture-key-screens.cjs test-output/apres casselin20 http://127.0.0.1:4173 path
createdb bks_c20 && psql -d bks_c20 -f tests/sql/bks_casselin20_isolated.sql
```

## Addendum 18/12/2026 — Livraison offerte dès 1 500 € HT et TVA 20 %

**Règle partagée** : `public/chr/src/commerce.js` (`FREE_SHIPPING_MINOR = 150000`, `VAT_FR_BPS = 2000`, `orderTotals`).
- Seuil sur le total HT remisé, inclusif (1 500,00 € HT = offert ; 1 499,99 € HT = frais à confirmer).
- Zone offerte : France métropolitaine continentale. Corse (20…), outre-mer (97…, 98…) et l'étranger gardent une livraison chiffrée.
- TVA 20 % calculée ligne par ligne, arrondie au centime comme le serveur. Hors de France : « TVA selon destination », aucun total TTC annoncé.
- Une référence sans prix empêche tout total TTC.

**Où la règle apparaît**
- Bandeau (version longue), fiche produit, bloc « Livraison et conditions », description SEO.
- Panier : ligne Livraison (Offerte / À confirmer), barre « Plus que X € HT », TVA 20 %, Total TTC (France métropolitaine).
- Récapitulatif de commande : recalcul en direct selon le code postal et le pays ; mention transmise avec la commande (« Livraison offerte … — TVA 20 % France » ou « Livraison à chiffrer — TVA selon destination »).
- Écran de paiement : livraison à 0 affichée « Offerte ».

**Montant payé par Stripe** : `bks_stripe_checkout` débite le solde TTC de la commande, issue du devis officiel émis dans l'admin. Le point de contrôle est donc le formulaire d'émission (`public/aximus/espace/src/central-quote-document.js`) :
- TVA 20 % préremplie seulement si la commande porte la mention France ; export et anciennes demandes : choix manuel, comme avant.
- Rappel du seuil avec le montant HT.
- Frais > 0 au-dessus de 1 500 € HT refusés sans confirmation explicite « adresse hors France métropolitaine ».
- Aucune migration ni donnée de production modifiée.

**Preuves (navigateur local, données simulées)**
- `src/test/bks-delivery-vat.test.ts` : 8/8.
- `tests/bks-quote-issue-delivery.browser.cjs` : 10/10.
- Recette A–I + scénario L (seuil, Paris, Corse, Sénégal, 390 et 1440 px) : 68/68.
- p0 recipe PASS (aucune erreur CSP), routage de production PASS, vitest 143/143, tsc 0.
- Seul échec : test financement n° 12, déjà présent sur la base de départ.

**Reste à confirmer par Ahmed** : tarif de livraison sous 1 500 € HT et pour Corse/outre-mer/export (aucune grille n'existe) ; régime TVA export et intracommunautaire (autoliquidation avec numéro de TVA) à valider par l'expert-comptable.
