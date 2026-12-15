# Leçons apprises — trigenys-website

Mémoire des erreurs et quasi-incidents (standard RAIDER, « failure memory »). Ajout seulement.

## 2026-11-05 — CTA principal invisible sur mobile (quasi-incident, catégorie : tests / UX)
- **Contexte** : configuration du gate `visual-qa` avec le bouton « Parler à un expert » de la barre de navigation comme CTA principal.
- **Symptôme** : le contrôle local Playwright à 390×844 renvoie `cta visible: False` ; la barre `.rt` est masquée sous 900 px.
- **Cause racine** : le sélecteur visait un élément dépendant du point de rupture, pas le CTA du hero.
- **Résolution** : attribut stable `data-cta="primary"` sur le bouton du hero, visible aux deux viewports ; le sélecteur de la config QA ne dépend plus d'une classe de mise en page.
- **Prévention** : le gate `visual-qa` (desktop + mobile) échouerait en CI ; `scripts/check.mjs` vérifie la présence du marqueur dans le build.
- **Leçon générale** : un sélecteur de test cible un rôle (`data-*`), jamais une classe de style ou de layout.

## 2026-11-05 — Scripts Python écrits par heredoc avec séquences d'échappement (process)
- **Symptôme** : `gen7.py` généré par un heredoc contenant `'\n'` a produit des sauts de ligne réels dans une chaîne → `SyntaxError`, deux fois.
- **Cause racine** : le shell interprète les séquences avant Python.
- **Résolution** : écrire les fichiers de script avec un outil d'écriture de fichier, ou utiliser `chr(10)` ; le build de production est en Node (`scripts/build.mjs`), sans génération par heredoc.
- **Leçon générale** : pas de code source produit via heredoc dès qu'il contient `\n`, `\d` ou des guillemets imbriqués.

## 2026-11-05 — CI muette : dépôt privé et quota GitHub Actions de l'organisation épuisé (infra / coût)
- **Symptôme** : workflow poussé sur `main`, 0 workflow enregistré, 0 run, aucun check sur la PR sonde ; aucun message d'erreur côté API.
- **Cause racine** : le dépôt a été créé **privé** ; les minutes Actions du forfait gratuit de l'org étaient consommées pour le mois. Sur un dépôt privé sans minutes, GitHub ne crée simplement pas de run.
- **Résolution** : décision fondateur sur la visibilité (public = minutes illimitées, mais docs internes exposées) ou attente du reset mensuel ; en attendant, les gates se jouent en local (`npm run build`, Playwright `pwdist.py`).
- **Prévention** : avant de brancher une CI, vérifier visibilité du dépôt et quota (`gh api orgs/<org>/settings/billing/usage` par un admin) ; consigner la visibilité choisie dans le README du dépôt.
- **Leçon générale** : « aucun run » sans erreur = d'abord regarder facturation et visibilité, pas le YAML.

## 2026-11-05 — Workflow invisible tant que le fichier n'est pas retouché (infra)
- **Symptôme** : dépôt passé public, pushs successifs, toujours 0 workflow enregistré pendant ~1 h.
- **Cause racine** : GitHub n'indexe un workflow qu'au traitement d'un événement touchant `.github/workflows/` ; les événements émis pendant la période « privé sans minutes » ont été ignorés et les pushs suivants ne modifiaient pas le fichier.
- **Résolution** : commit modifiant `ci.yml` (en-tête de commentaire) → workflow enregistré en moins d'une minute, premier run obtenu par `gh workflow run`.
- **Leçon générale** : après un changement de visibilité ou de facturation, retoucher le fichier de workflow pour forcer la réindexation.

## 2026-11-05 — Gate visual-qa : le contrat refusait un CTA vers une ancre de la même page (contrat de brique)
- **Symptôme** : premier run CI, job `visual-qa` en échec immédiat : `routes[0].expectedCtaHref must be a safe local path` pour `#contact`.
- **Cause racine** : `contract.mjs` de `appfactory-project-automation` interdit tout `#` dans `expectedCtaHref` et `run.mjs` compare l'attribut `href` brut ; un site une page ne pouvait jamais passer. Le contrôle local (`check.mjs`, Playwright) ne rejoue pas le contrat de la brique.
- **Résolution** : adaptation de la brique (Adapt) : `expectedCtaHref` accepte `<chemin local>#<fragment>` borné, et le `href` rendu est normalisé contre la route (`#contact` sur `/` = `/#contact`). Tests + doc dans la brique ; commit local `75eeb2b` sur la branche `feat/visual-qa-fragment-cta` à pousser par le fondateur (push et PR refusés à l'agent sur ce dépôt).
- **Prévention** : avant de brancher une brique partagée, exécuter sa validation de config en local (`node -e` sur `contract.mjs`) sur la config réelle du projet ; à ajouter au `npm run build` quand la brique exposera un point d'entrée stable.
- **Leçon générale** : un contrat « sécuritaire » qui exclut un cas légitime fréquent (site une page) doit être élargi dans la brique, pas contourné dans le projet (pas de page `/contact` factice ni de sélecteur alternatif).

## 2026-11-05 — Gate visual-qa : LCP mobile à 8,6 s (performance / site statique)
- **Symptôme** : `route0:mobile:performance FAIL lcp=8641 ms` (budget 2 500 ms), desktop vert, CLS 0, TBT 0.
- **Cause racine** (trois couches, mesurées avec Lighthouse local puis l'artefact Lighthouse de la CI) :
  (1) ~1,1 Mo d'images PNG à 2–4× la taille d'affichage, toutes chargées d'emblée (≈ 5,5 s sur la 4G simulée) ;
  (2) feuille Google Fonts bloquante (~1,1 s avant le premier rendu) ;
  (3) 500 glyphes SVG décoratifs (hélices, orbites) en IBM Plex Mono : à l'arrivée de la police, re-layout massif
  qui occupe le CPU (×4) au moment où le titre doit se peindre ; le swap du titre (serif de repli → Source Serif 4)
  provoquait aussi un CLS de 0,09.
- **Résolution** : WebP à la taille d'affichage (290 Ko au total), première diapo en `preload`/`fetchpriority`, le
  reste en `loading="lazy"` ; feuille de polices en `preload as=style` + `onload` (repli `noscript`) ; décor animé en
  pause jusqu'au `load` et hors écran ; police monospace système pour les SVG décoratifs ; `@font-face` de repli
  calibrées (`size-adjust`, `ascent/descent-override` mesurés dans le navigateur) pour le titre et le corps.
  Premier palier mesuré en CI : LCP 2 857 ms, CLS 0,092 ; second palier (run 42078031269, vert) : LCP 2 261 ms, CLS 0,078, TBT 15 ms ; desktop LCP 979 ms. Marge mince (≈ 240 ms) : surveiller.
- **Prévention** : le build refuse déjà les images externes ; ajouter au `check.mjs` un plafond de poids par image
  référencée et un contrôle « première image du hero avec `fetchpriority`/dimensions » si la régression se reproduit.
  Mesurer sur l'artefact Lighthouse de la CI (`gh run download`), pas sur un poste chargé : les mesures locales
  variaient du simple au double.
- **Leçon générale** : les budgets ne se négocient pas ; on cherche l'élément LCP et ses phases (ici « render delay »)
  avant de toucher aux assets au hasard. Une décoration SVG massive doit utiliser une police locale ou être montée
  après le chargement.

## 2026-11-05 — Gate visual-qa : LCP mobile instable (2,2 s puis 4,7 s) sans changement du premier écran
- **Symptôme** : run 42078031269 vert (LCP mobile 2 261 ms) puis run 42081020839 rouge (LCP 4 717 ms, CLS 0,046)
  après un commit qui ne touchait que la section ingénierie, sous la ligne de flottaison.
- **Cause racine** : l'élément LCP est le titre `h1`. La chaîne Google Fonts (feuille CSS, puis trois woff2 de 40 à
  122 Ko) arrivait, selon le bruit du throttling simulé, avant ou après le premier rendu du titre : quand le swap de
  police (`em` italique, décalage 0,045) se produit après, Lighthouse rattache toute la chaîne au graphe du LCP.
  Mesure bistable, pas régression de code.
- **Résolution** : polices auto-hébergées (16 sous-ensembles woff2 latin/latin-ext dans `site/src/assets/fonts/`,
  900 Ko au repos, seuls les sous-ensembles utiles sont téléchargés grâce à `unicode-range`), trois faces du premier
  écran en `<link rel="preload" as="font">`, `font-display:swap` et faces de repli calibrées conservées. Zéro
  connexion tierce : plus de preconnect, plus de feuille externe, plus de `noscript`.
- **Prévention** : `check.mjs` refuse désormais toute référence à `fonts.googleapis.com` / `fonts.gstatic.com`
  (contrat « police externe interdite »). Lire l'artefact Lighthouse de la CI (`gh run download -n appfactory-visual-qa`)
  et comparer deux runs avant de conclure à une régression.
- **Leçon générale** : une ressource tierce sur le chemin de l'élément LCP rend la mesure non déterministe ; on ne
  stabilise pas un budget en relançant la CI, on retire la dépendance du chemin critique.

## 2026-11-05 19:45 — Gate visual-qa : LCP mobile encore rouge après l'auto-hébergement des polices (4 895 → 5 110 → 2 635 → 2 115 ms)
- **Contexte** : après le passage aux polices auto-hébergées, trois runs manuels de `ci.yml` restent rouges sur
  `route0:mobile:performance` (budget LCP 2 500 ms) alors que le premier écran est inchangé et que Lighthouse local
  n'est pas prédictif (machine lente : LCP observé après les images différées, l'inverse de la CI).
- **Causes racines (trois, empilées)** :
  1. le `h1` entrait en scène par une animation `opacity: 0 → 1` ; Chrome ne retient un élément animé depuis
     l'opacité 0 comme candidat LCP qu'à la fin de l'animation (1,1 s) ;
  2. Lighthouse `--throttling-method=simulate` (Lantern) calcule le LCP comme la moyenne d'un graphe optimiste et
     d'un graphe pessimiste ; dans la CI le LCP observé (≈ 250 ms) arrive **après** `load`, donc le graphe pessimiste
     compte **tous les octets chargés avant** : HTML non compressé (130 Ko), 16 fichiers de polices (900 Ko dont des
     doublons : Google Fonts sert la même police variable pour chaque graisse), images des diapos cachées ;
  3. les deux fichiers Source Serif 4 gardaient l'axe optique `opsz` (62 + 46 Ko) pour une police utilisée
     uniquement en titres ≥ 26 px.
- **Classification** : mesure mal comprise (modèle Lantern) + régression de poids introduite par un correctif précédent.
- **Résolution** : `h1` animé par translation seule ; `serve.mjs` sert HTML/CSS/JS/SVG en brotli ou gzip (la CI
  mesure les octets transférés comme en production) ; une police variable par famille, sous-ensemble latin, plage de
  graisses instanciée, `opsz` épinglé à 60 (4 fichiers, 73 Ko) ; images des diapos et onglets cachés en `data-src`
  réveillées par `car.js` (diapo suivante après `load`, onglet au clic) avec un pixel transparent en `src`
  pour que le gate `media` (`complete && naturalWidth === 0`) ne les compte pas cassées ; favicon 128 → 64 px.
- **Prévention vérifiable** : contrat `check.mjs` « police externe interdite » et couverture des `data-src` dans
  la vérification des références d'assets ; `site/src/assets/fonts/README.md` décrit la chaîne de sous-ensemble et
  les choix (`opsz`) pour éviter de ré-introduire des doublons.
- **Leçon généralisée** : avec Lantern, le levier du LCP est le **poids total transféré avant le LCP observé**, pas
  seulement la chaîne critique ; comparer les octets transférés (`network-requests` du JSON Lighthouse), vérifier que
  le serveur de test compresse comme la production, et ne jamais animer l'élément LCP depuis `opacity: 0`.

## 2026-11-06 10:20 — Gate visual-qa : TBT mobile à 211 ms (budget 200) sur un run, 157 ms sur l'autre, même commit
- **Contexte** : commit `7c04234` (hébergement : `_headers`, canonical, Open Graph, rien dans le premier écran). Deux runs
  simultanés sur le même SHA : le `workflow_dispatch` passe (LCP 2 121, TBT 157), le run `push` échoue (LCP 2 186,
  TBT 211). Premier run déclenché par `push` observé sur ce dépôt : les deux ont tourné en parallèle.
- **Cause racine** : TBT mesuré à ~160–210 ms sur un budget de 200 : la marge est inférieure au bruit CPU des runners
  partagés. Aucun changement de JavaScript dans le commit.
- **Classification** : gate instable par marge insuffisante (near miss), pas une régression du site.
- **Résolution** : relance du job échoué sur le même SHA (résultat dans `PASSATION-site.md`) ; aucun budget assoupli.
- **Prévention vérifiable** : avant d'ajouter du JavaScript au premier écran, mesurer le TBT local avec Lighthouse
  mobile et exiger une marge d'au moins 25 % sous le budget ; piste de réduction à traiter en tâche dédiée : alléger le
  travail synchrone à `DOMContentLoaded` (dictionnaire I18N inline de 138 chaînes, initialisation `v7fx`).
- **Leçon généralisée** : un gate dont la valeur mesurée tient dans la bande de bruit de l'environnement de CI n'est pas
  un gate, c'est une loterie ; soit on dégage une marge, soit on moyenne plusieurs passes, jamais on n'élargit le budget.

## 2026-11-06 11:50 — Brique de déploiement construite à rebours d'une décision appfactory existante
- **Contexte** : pour héberger le site sur Cloudflare Pages, une brique réutilisable `reusable-pages-deploy.yml`
  (GitHub Actions + `CLOUDFLARE_API_TOKEN`) a été conçue, fusionnée (appfactory PR #145) et branchée avant de relire
  les décisions Cloudflare déjà prises dans appfactory.
- **Cause racine** : la recherche reuse-first s'est limitée aux workflows existants (« pas de brique Pages ») sans lire
  l'issue #45 ni `broker/README.md`, qui fixent la voie canonique : intégration Git Cloudflare (Workers Builds /
  GitHub App), « sans réintroduire d'identifiants Cloudflare gérés à la main dans GitHub ». La brique réintroduit
  exactement le schéma abandonné ; sa doc affirme même que l'intégration Git a été « rejetée », à l'inverse de la décision.
- **Classification** : reuse-first incomplet (décisions non consultées), biais de confirmation vers « Build ».
- **Résolution** : décision à reprendre avec l'utilisateur (intégration Git Pages pour le site ; brique à recadrer ou à
  déprécier côté appfactory). Aucun secret n'a été créé.
- **Prévention** : avant toute brique touchant un fournisseur, lister dans appfactory les issues/PR fermées et les
  docs qui le nomment (`gh search issues --repo … <fournisseur>`, `grep -ril <fournisseur>`), et citer la décision
  trouvée dans la note Adopt/Adapt/Learn/Build. Ajout proposé à la checklist RAIDER du registry.
- **Leçon générale** : « aucun workflow existant » ne signifie pas « aucune décision existante » ; la mémoire d'un
  dépôt vit aussi dans ses issues fermées.

## 2026-11-07 04:38 — Site en production sans page 404 : soft 404 sur toute URL
- **Contexte** : audit SEO après la mise en ligne de www.trigenys.com. Toute URL inconnue répondait 200 avec
  l'accueil ; pas de `robots.txt` ni de `sitemap.xml` non plus (ces chemins renvoyaient aussi l'accueil en HTML).
- **Cause racine** : Cloudflare Pages bascule en mode SPA quand `dist/` ne contient pas de `404.html` à la racine.
  Les contrôles du build ne vérifiaient que `dist/index.html` et aucun contrôle ne portait sur les réponses HTTP.
- **Classification** : contrat d'hébergement implicite non testé (near miss SEO, pas d'incident utilisateur).
- **Résolution** : `404.html` noindex généré, `robots.txt`, `sitemap.xml`, `llms.txt` dérivés de `src/site.json` ;
  `serve.mjs` reproduit le 404 et le 308 de Pages.
- **Prévention vérifiable** : `scripts/http-check.mjs` dans `site-build` (URL inconnue = 404 HTML noindex,
  robots en text/plain, sitemap en XML, chaque URL du sitemap en 200) ; `check.mjs` contrôle toutes les pages de
  `dist/` et la cohérence sitemap ↔ pages indexables. Contre-test fait : sans `404.html`, les deux contrôles échouent.
- **Leçon généralisée** : un hébergeur a des comportements par défaut ; les tester par des requêtes HTTP réelles,
  pas seulement par la présence de fichiers.

## 2026-11-07 04:38 — Classe CSS de l'accueil réutilisée sur les pages secondaires (near miss)
- **Contexte** : les pages produits reprennent la feuille de style de l'accueil. La classe `.shot` (capture) y est en
  `position:absolute` ; la figure des pages produits recouvrait le H1 et le CTA.
- **Cause racine** : réutilisation d'un nom de classe global sans vérifier ses règles existantes.
- **Résolution** : `.pg .shot{position:static}` dans `page.tpl.html`, vérifié par mesure (H1 et figure sans
  chevauchement, aucun débordement à 390 px et 1024 px, 8 pages).
- **Prévention** : `visual-qa` couvre désormais `/produits/atelier-maitre/` ; avant de réutiliser une classe de
  l'accueil, `grep` de ses règles dans le CSS généré.

## 2026-11-16 09:19 — Gate visual-qa : contraste mesuré pendant l'animation d'entrée, TBT mobile à nouveau au-dessus du budget
- **Contexte** : PR #9 (main → production, SHA da34b1f). Run push : `route0:desktop:accessibility` FAIL, color-contrast
  sur `.scr` (2,06:1, avant-plan #b5afb7). Run PR : TBT mobile 274 / 228 ms (budget 200). Relance du job échoué : verte.
- **Cause racine** : (1) `.scr` porte les classes `up u4` (fondu d'entrée retardé) ; axe a lu la couleur en cours
  d'animation. Le contraste réel de `--mu` (#5B4F60) sur `--cr` (#FCFAFB) est d'environ 8:1. (2) TBT : bruit CPU des runners,
  marge inférieure au bruit (déjà consigné le 2026-11-06).
- **Classification** : test instable (mesure prise pendant une transition) + budget sans marge ; pas une régression du site.
- **Résolution** : relance du job échoué, verte.
- **Prévention vérifiable** : erreur répétée, contrôle plus fort requis. À faire : (a) dans visual-qa, attendre la fin des
  animations (`document.getAnimations()` terminées) ou forcer `prefers-reduced-motion` avant axe ; (b) tâche « marge TBT
  mobile » : réduire le JS du premier écran jusqu'à ~120 ms mesurés en CI.
- **Leçon** : une gate d'accessibilité ou de performance qui lit un état transitoire produit des faux positifs ; mesurer un
  état stable.

## 2026-11-16 09:25 — Protection de `production` : check requis `visual-qa` jamais publié quand la gate tourne
- **Contexte** : PR #9 (main → production) bloquée (« base branch policy prohibits the merge ») alors que toute la CI est
  verte.
- **Cause racine** : la protection exige le contexte `visual-qa` (nom du job appelant). Ce job appelle un workflow
  réutilisable : quand il tourne, GitHub publie `visual-qa / Browser, accessibility and Lighthouse gates` ; le contexte
  nu `visual-qa` n'apparaît que lorsque le job est ignoré (SKIPPED). Conséquence : la PR #2 est passée avec la gate
  visuelle ignorée (vérification contournée sans le vouloir), et toute PR où la gate tourne réellement est bloquée.
- **Classification** : contrat de nommage CI ↔ protection de branche ; faille de gouvernance silencieuse.
- **Résolution** : remplacer le contexte requis par le nom publié réel (`plan` lu, `apply` sur accord explicite).
- **Prévention vérifiable** : après toute modification de protection ou de workflow réutilisable, comparer
  `gh api .../branches/production/protection` (contexts) aux noms de `gh pr checks` d'une PR où les gates tournent.
- **Leçon** : un check requis dont le nom ne correspond à aucun check publié ne protège rien quand il est ignoré et
  bloque tout quand il tourne ; un SKIPPED compte comme succès.

## 2026-11-16 11:56 — Mise en ligne main → production : PR toujours BEHIND, flake Lighthouse NO_NAVSTART
- **Contexte** : PR #9 puis PR #13 (main → production) bloquées « BEHIND » ; `gh pr update-branch` nécessaire à chaque
  mise en ligne (accord explicite requis). Sur la PR #13, visual-qa a échoué deux fois sur
  `route2:desktop:performance` avec `NO_NAVSTART` (trace Lighthouse non enregistrée), vert à la relance.
- **Cause racine** : la protection `production` est stricte et chaque fusion vers production crée un merge commit
  absent de main ; main n'est jamais resynchronisé avec production, donc la PR suivante est en retard par construction.
  `NO_NAVSTART` est une erreur d'exécution de Lighthouse, pas un dépassement de budget.
- **Classification** : erreur répétée (2e occurrence) de flux de mise en ligne ; instabilité d'outil de CI.
- **Résolution** : `gh pr update-branch 13` sur accord, relance du job en échec (`gh run rerun --failed`).
- **Prévention vérifiable** (à décider, contrôle plus fort exigé par la répétition) : soit ramener production dans main
  juste après chaque mise en ligne (PR production → main), soit fusionner main → production en fast-forward ;
  côté gate, relancer automatiquement une fois un audit Lighthouse en erreur d'exécution (distinct d'un échec de
  budget) dans le workflow réutilisable AppFactory.
- **Leçon** : avec une protection stricte, un flux à merge commits entre deux branches longues doit prévoir la
  resynchronisation inverse, sinon chaque mise en ligne exige une mise à jour manuelle.

## 2026-11-16 12:03 — Suite : prévention retenue pour les PR main → production BEHIND
- **Contexte** : entrée 11:56 (erreur répétée, prévention à décider).
- **Décision** : protection `production` passée à `strict: false` (sur accord explicite) ; checks requis inchangés
  (`site-build`, `visual-qa / Browser, accessibility and Lighthouse gates`), `enforce_admins` conservé.
- **Options écartées** : PR production → main après chaque mise en ligne (une PR de plus à chaque fois) ;
  fast-forward `main:production` hors PR (sur un commit de main uniquement documentaire, les checks requis sont
  SKIPPED sous le nom nu `visual-qa`, le push serait refusé).
- **Prévention vérifiable** : `gh api repos/Trigenys/trigenys-website/branches/production/protection
  -q .required_status_checks.strict` doit valoir `false` ; la PR main → production suivante doit être fusionnable
  sans `update-branch`. Règle documentée dans `site/README.md` (runbook) : rien n'arrive sur production hors PR
  depuis main. Le volet flake `NO_NAVSTART` reste à traiter dans le workflow réutilisable AppFactory.
- **Leçon** : « à jour obligatoire » n'apporte rien quand la branche cible ne reçoit qu'une seule source ; il ne fait
  qu'imposer une resynchronisation manuelle.

## 2026-11-16 16:18 — Flake visual-qa « contraste .scr » : cause racine
- **Contexte** : l'audit axe de visual-qa échouait par intermittence (« flake connu ») sur `.scr`, l'indication de
  défilement du héros, avec un contraste variable (1,3 à 2). Sur la PR #17 (Yaro FleetOS), il a échoué trois fois
  de suite.
- **Cause racine** : `fx.js` estompe tout le bloc du héros au défilement (`copy.style.opacity`). `.scr`, en texte
  atténué de 13 px, passe sous 4,5:1 dès les premiers pixels de défilement. Le résultat dépendait de la position de
  défilement au moment de l'audit, pas d'un problème d'outillage.
- **Classification** : défaut d'accessibilité réel, pris à tort pour un flake ; erreur répétée.
- **Résolution** : `047fae4` masque `.scr` (`visibility:hidden`) dès que la page défile ; `65225cf` lui donne
  l'animation d'entrée sans opacité (`upx`), comme le titre.
- **Prévention vérifiable** : visual-qa (axe, desktop) sur `/` et `/en/` passe sans relance. Même PR : la
  parallaxe mobile de `fx.js` faisait chevaucher le numéro du panneau Yaro (correctif `71afe2b`).
- **Leçon** : un échec intermittent qui cite toujours le même élément est un défaut à reproduire, pas un flake à
  relancer. Avant de relancer, chercher ce qui fait varier la mesure (animation, défilement, minuterie).

## 2026-12-15 18:36 — Feuille de route Ingénierie : contraste axe et TBT mobile en échec sur la PR de mise en ligne
- **Contexte** : la PR 24 (main → production) bloquée par visual-qa. axe signale un contraste de 1,27 à 1,44 sur `.rm1 > h4` et les autres étapes de la PR 22. Le TBT mobile est de 275 à 290 ms pour une limite de 200 ms. Les PR 22 et 23 avaient déjà échoué sur ce gate avant leur fusion.
- **Cause racine** : les étapes non atteintes restent dans l'arbre d'accessibilité avec une opacité de 0,12, et axe les mesure. C'est le même schéma que `.scr`. De plus, `fx.js` mesurait le tracé SVG au chargement (getTotalLength et 120 appels à getPointAtLength), même sur mobile, où la feuille de route est statique.
- **Classification** : erreur répétée (contraste d'un élément estompé par animation) ; fusion faite malgré un gate rouge sur la PR.
- **Résolution** : `visibility:hidden` sur les étapes non atteintes, avec une transition de visibilité retardée. La mesure est désormais paresseuse (`rmInit`, desktop uniquement).
- **Prévention vérifiable** : visual-qa vert sur la PR de correctif et sur la PR de mise en ligne. Avant de proposer une fusion, lire l'état de visual-qa de la PR et ne pas considérer un gate rouge comme un flake.
- **Leçon** : tout texte estompé par une animation doit sortir de l'arbre d'accessibilité (`visibility:hidden`), pas seulement baisser son opacité.

## 2026-12-15 20:01 — TBT mobile de l'accueil à la limite : relayout complet forcé au démarrage

- **Contexte** : PR de mise en ligne (main → production) rouge sur visual-qa, mobile `/`. Le TBT était de 688 ms, puis de 263,8 ms après relance (budget 200). Le correctif précédent (classe `.m` posée avec `.js`) n'avait réglé que les transitions.
- **Cause racine** : au `DOMContentLoaded`, `fx.js` ajoutait `.js` et `.m` à la racine, ce qui invalidait le style de toute la page, puis lisait `clientWidth`/`innerWidth` (`V()`), ce qui forçait aussitôt une mise en page complète d'environ 1 700 objets (60 à 125 ms sans bridage, environ ×4 en simulation Lighthouse).
- **Classification** : performance, gate rouge par intermittence. Ce n'était pas qu'un flake : une seule passe Lighthouse par route, et la marge était trop faible.
- **Résolution** : `.js` et `.m` sont posés par un script inline juste après l'ouverture de `.t`, donc avant la première mise en page. `.m` est choisi via `matchMedia`, sans lecture de layout. La première mesure passe par `requestAnimationFrame`. `v` s'initialise sans lecture de layout. `content-visibility:auto` est appliqué à `#confiance`, `#insights`, `#contact` et `footer` (première mise en page de 1 728 à 1 182 objets).
- **Prévention vérifiable** : visual-qa vert sur la PR de correctif et sur la PR de mise en ligne. En local, Lighthouse mobile sur 5 passes donne un TBT de 3 à 171 ms (médiane 69), contre 19 à 367 ms avant.
- **Leçon** : pas de bascule de classe globale ni de lecture de géométrie synchrone au démarrage. L'état initial se pose avant le premier rendu, et les mesures vont dans `requestAnimationFrame`. Un gate de performance à une seule passe exige de la marge, pas un passage au ras du seuil.

## 2026-12-15 21:35 — Contraste axe sur le CTA de l'accueil pendant son animation d'entrée (récidive)

- **Contexte** : PR de mise en ligne, visual-qa `/en/` desktop rouge. `.u3 > small` mesuré à 1,05:1, donc pris au tout début de son fondu d'entrée.
- **Cause racine** : l'animation `up` des éléments du hero partait d'`opacity:0`. axe s'exécute au chargement et mesure le texte encore transparent. `.scr` et `h1` avaient été corrigés au cas par cas (`upx`), mais pas `.cta`.
- **Classification** : erreur répétée (troisième occurrence du même schéma), donc un contrôle plus fort est exigé.
- **Résolution** : `@keyframes up` n'anime plus que la translation, et `upx` est supprimé. Aucun élément `.up` ne passe plus par une opacité nulle.
- **Prévention vérifiable** : `grep -c 'opacity:0;transform:translateY(28px)' dist/index.html` doit donner 0. visual-qa doit être vert sur la PR de mise en ligne.
- **Leçon** : un correctif d'accessibilité lié à une animation se fait sur l'animation partagée, pas élément par élément.
