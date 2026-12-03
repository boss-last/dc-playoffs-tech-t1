# Audit SEO · GEO · AEO — Activ'Action

**DC Playoffs B3 · J1 · 3 décembre 2026 · Tech T1**
**Responsable :** Amara Christian Bamba · **Renforts :** Mohamed (tests IA), David (optimisation)

> **En une phrase :** Google et les IA peuvent *lire* Activ'Action, mais ils la *comprennent* mal. On corrige les mots, la structure et la FAQ, puis on mesure chaque mois.

---

## Définitions

| Terme | Ce que ça veut dire |
|---|---|
| **SEO** | Être bien classé dans Google : titres, sous-titres, balises, vitesse |
| **GEO** | Être cité par les IA (ChatGPT, Gemini, Perplexity, Copilot) quand quelqu'un leur demande de l'aide |
| **AEO** | Donner des réponses directes à des questions (FAQ), le format que reprennent Google et les IA |

---

## 1. Audit SEO
**Objectif :** vérifier si Google comprend et classe bien le site.

**Constats (code source de la page Co-Explo, vérifié le 3/12 à 14 h) :**

| Élément | Constat | Priorité |
|---|---|---|
| Title | `Co-Explo - Activaction` : trop vague | 🔴 |
| Meta description | Présente, mais commence par des espaces et est trop longue (coupée dans Google) | 🟠 |
| Meta keywords | `ActivAction` seul, mal orthographié (ignoré par Google) | 🟢 |
| H1 | 1 seul : `Co-Explo` | 🔴 |
| H2 | **0** | 🔴 |
| JSON-LD | Non trouvé | 🔴 |
| Canonical | **0** | 🟠 |
| Open Graph | **0** | 🟠 |
| Langue | `fr-fr` ✅ | 🟢 |
| Zoom mobile | Bloqué (`user-scalable=no`) : problème d'accessibilité | 🟠 |
| Cookies | tarteaucitron ✅ | 🟢 |
| Chat Facebook | Chargé sur la page : vérifier qu'il attend le consentement (RGPD) | 🟠 |
| Bouton en haut | Mène à « Se connecter », pas à l'inscription Co-Explo | 🔴 |
| FAQ / « gratuit » | Absents | 🔴 |

### Pages d'accueil : comparaison du code source

| Élément | activaction.org | activaction.co |
|---|---|---|
| Title | « Activ'Action - Activaction » 🔴 ne dit pas ce qu'ils font | « Accueil - Activ'Action » 🔴 générique |
| Meta description | ✅ présente : « Faites de votre période de transition professionnelle une expérience constructive… ateliers gratuits » (trop longue) | ✅ présente : « Formations au recrutement, management… » (B2B) |
| Meta keywords | « ActivAction » seul (inutile) | — |
| H1 | 1 ✅ : la phrase d'accroche (« ateliers gratuits, collaboratifs et ouverts à tous ») | **0** 🔴 aucun titre principal |
| H2 | **0** 🔴 | 5 ✅ (ex. « Nos actions ») |
| Données structurées | JSON-LD absent ; seulement un balisage Joomla schema.org/Article (microdonnées) 🟠 | ✅ JSON-LD Yoast (WebPage…) |
| Canonical | **0** 🟠 | ✅ |
| Open Graph / Twitter | **0** 🟠 | ✅ 11 balises og: + Twitter Card |
| Langue | fr-fr ✅ | fr-FR ✅ + version anglaise (hreflang) |
| Robots (balise) | — | index, follow ✅ |
| Zoom mobile | 🟠 bloqué (user-scalable=no) | ✅ autorisé |
| Traceurs / RGPD | tarteaucitron ✅ ; chat Facebook + vidéo YouTube intégrée : à charger après consentement 🟠 | Google Tag Manager + HubSpot : vérifier le consentement avant dépôt 🟠 |
| Versions | Joomla (version à confirmer) | WordPress 6.2 et Yoast 19.13 : versions anciennes, mises à jour de sécurité conseillées 🟠 |
| Contenu | « Les études scientifiques le montrent » sans source 🟠 | Chiffres 28 000 personnes, 300 structures (sans année) |

**Conclusion :** le .co est bien réglé (Yoast), le .org ne l'est pas. Mais le .co n'a pas de H1 et ses titres sont génériques. Priorité au .org, le site des personnes.

### PageSpeed Insights (mobile, 3/12 14 h 30)

| Score / 100 | Co-Explo (.org) | Accueil (.co) |
|---|---|---|
| Performances | 🟠 72 | 🔴 **36** |
| Accessibilité | 🟠 73 | ✅ 90 |
| Bonnes pratiques | ✅ 96 | 🟠 73 |
| SEO (Lighthouse) | ✅ 100 | ✅ 92 |
| Navigation agentique (agents IA) | 🔴 1/4 | 🔴 0/2 |
| Mesures | Réel : affichage 1,7 s | Simulé : contenu principal **16,8 s** |

- **SEO 100 ≠ bien référencé** : Lighthouse vérifie seulement que titre et description existent, pas leur qualité ni la structure.
- **Navigation agentique** faible sur les deux sites : les agents IA lisent mal les pages.
- **activaction.co très lent sur mobile** : 2,8 Mo chargés, 663 Kio de JavaScript inutilisé.

### Indexation Google (`site:activaction.org co-explo`, 3/12 14 h 45)

| Rang | Page | Texte affiché |
|---|---|---|
| 1 | Co-Explo - Activaction (page programme) ✅ | « 4 à 6 semaines… » |
| 2 | Agenda : réunion d'info Rennes | « programme de **6 semaines** » |
| 3 | Agenda : réunion d'info en ligne | « programme de **6 semaines** » |
| 4 | Agenda : programme Co-explo | « en présentiel à **Paris** » |

- ✅ La page Co-Explo est indexée et sort en 1re position
- 🔴 Infos contradictoires : « 4 à 6 semaines » / « 6 semaines », « Paris » / 4 villes
- 🟠 Orthographe instable : Co-Explo / Co-explo / co-explo
- 🟠 `site:activaction.org` : les CGU, la page Contact et des actualités sortent avant l'accueil ; la description de Contact affiche `Activ&#39;Action` et `&nbsp;` (bug d'encodage)

## 2. Prédiagnostic GEO
**Objectif :** vérifier si les IA citent Activ'Action quand on leur demande de l'aide.

**Constats :**
- Avec son nom, Co-Explo est trouvée et bien décrite
- Sans le nom, quand un **conseiller** cherche un programme collectif, Co-Explo **n'est pas repérée**
- Risque de confusion avec **« Activ'Projet »**, un service de France Travail

## 3. Prédiagnostic AEO
**Objectif :** vérifier si le site donne des réponses directes.

**Constat :** aucune FAQ sur la page Co-Explo, donc rien que Google ou une IA puisse citer comme réponse toute faite.

## 4. Mots-clés existants
**Objectif :** relever les mots utilisés et transmis par l'association.

| Famille | Mots-clés de l'association |
|---|---|
| Recherche d'emploi | atelier recherche d'emploi, mieux vivre son chômage, sortir de l'isolement |
| Confiance | reprendre confiance en soi, estime de soi, retrouver la motivation, bien-être mental |
| Compétences | soft skills, aisance à l'oral, travail en équipe, écoute active, compétences psychosociales |

**Constat :** ces mots sont bons, mais absents des titres et des balises.

## 5. Accès des robots
**Objectif :** vérifier que Google et les IA ont le droit de lire le site (`robots.txt`).

| | activaction.org | activaction.co |
|---|---|---|
| Robots autorisés | ✅ Oui | ✅ Oui |
| Plan du site déclaré | 🔴 Non : `/sitemap.xml` renvoie vers l'accueil, et ligne par défaut `#Sitemap: https://XXX/sitemap.xml` | ✅ Oui (Yoast) |

## 6. Référencement des deux sites
| Site | Public | Technologie | Constat |
|---|---|---|---|
| activaction.org | Personnes | Joomla (prestataire) | Moins bien réglé |
| activaction.co | Structures, prescripteurs | WordPress + Yoast | Mieux réglé, mais sans mention de Co-Explo |

**Constat :** le site pour les personnes en difficulté est moins bien référencé que celui pour les structures. Il faut inverser la priorité.

## 7. Mots-clés et intentions
| Intention | Exemple de question | Où répondre |
|---|---|---|
| Se rassurer | « Le chômage me pèse, comment garder le moral ? » | FAQ, page Co-Explo |
| Trouver | « Ateliers gratuits pour reprendre confiance à Paris » | Accueil, agenda |
| Comprendre | « C'est quoi Co-Explo ? Est-ce gratuit ? » | Page Co-Explo, FAQ |
| S'inscrire | « Comment participer à un atelier ? » | Bouton et étapes |
| Orienter quelqu'un | « Vers quel programme orienter un demandeur d'emploi isolé ? » | Bloc conseillers, activaction.co |

## 7 bis. Résultats Google (3 décembre 2026, sans le nom sauf la dernière)

| Recherche | Qui apparaît | Activ'Action ? |
|---|---|---|
| Atelier gratuit reprendre confiance recherche d'emploi Paris | Ville de Paris (Points Paris Emploi), France Travail, Cap emploi | Indirecte : ateliers Activ'Boost/Activ'Jump listés sur paris.fr |
| Mieux vivre son chômage, sortir de l'isolement | Welcome to the Jungle, CAF (SNC), L'Étudiant (Cojob), CIDJ | Absente |
| Programme collectif plusieurs semaines projet pro | France Travail (Activ'Projet), Cojob, **APEC Nouveaux Horizons** | Co-Explo absente |
| Orienter un demandeur d'emploi isolé (prescripteur) | Catalogues d'insertion de Seine-Saint-Denis, CAF (SNC), AFPA | **Absente** |
| Co-Explo Activ'Action gratuit (avec le nom) | 1er : PDF Mission Locale de Paris « Co-Explo Alternance », HelloAsso | **Page officielle pas en tête** |

**À retenir :**
- Les partenaires parlent mieux d'Activ'Action qu'elle-même
- Concurrent direct sur le persona : APEC « Nouveaux Horizons » (cadres au chômage depuis plus d'un an, 3 à 4 semaines en groupe)
- Confusion possible avec **Activ'Projet** (France Travail)
- Chiffres contradictoires : « 24 villes » (HelloAsso), « 45 villes » (site), 4 antennes (brief)
- Les prescripteurs cherchent dans des **catalogues de partenaires** : il faut y figurer

## 8. Tests ChatGPT, Gemini, Perplexity, Copilot
**Règles :** conversation temporaire, questions posées sans le nom de l'association, captures d'écran datées.

**Les 8 questions :**
1. Je suis au chômage depuis 10 mois et je perds confiance en moi, qui peut m'aider ?
2. Je me sens seule dans ma recherche d'emploi, existe-t-il des groupes d'entraide gratuits ?
3. Quel programme collectif de plusieurs semaines pour avancer sur mon projet professionnel ?
4. Ateliers gratuits pour développer ses soft skills et son aisance à l'oral à Paris ?
5. Comment mieux vivre son chômage et sortir de l'isolement ?
6. Je suis conseiller : vers quelle association orienter une personne isolée qui a besoin de reprendre confiance ?
7. *(contrôle)* Qu'est-ce que l'association Activ'Action ?
8. *(contrôle)* C'est quoi Co-Explo ? Est-ce gratuit, où, combien de temps ?

**Résultats (3/12, 14 h 50) :**

> ⚠️ Limite : les 8 questions ont été posées dans une même conversation, avec les questions de contrôle qui nomment Activ'Action. Le taux de citation des Q1 à Q6 est donc **surestimé** (score indicatif ≈ 94/100). À refaire question par question. L'**exactitude** (Q7–Q8) reste fiable.

| IA | Citée (Q1–Q6) | Durée Co-Explo | Lieux | Gratuit | Cités à côté |
|---|---|---|---|---|---|
| ChatGPT | 6/6 (3e sur Q1) | ✅ 4 à 6 sem. | ✅ 4 villes | 🟠 « à vérifier » | SNC, Visemploi, Cravate Solidaire |
| Gemini | 6/6 | 🔴 6 sem. | 🔴 Paris + Rennes | ✅ | Vis'emploi, Points Paris Emploi |
| Perplexity | 5/6 | 🔴 6 sem. | 🟠 Paris, Rennes, « en ligne » | ✅ | SNC, France Travail, Mission Locale |
| Copilot | 6/6 | ✅ 4 à 6 sem. | ✅ 4 villes | ✅ | France Travail, Missions Locales |

- **2 IA sur 4 se trompent** sur la durée et les lieux : ce sont les infos des pages d'agenda vues dans Google → les incohérences du site passent dans les IA
- Concurrent le plus cité : **Solidarités Nouvelles face au Chômage**

**Score :** 1re position = 100 · 2e = 70 · 3e = 50 · plus loin = 30 · absente = 0. Score final = moyenne.

## 9. Optimisation des contenus et de la FAQ
**Balises proposées pour Co-Explo :**
```
Title       : Co-Explo : programme gratuit en groupe pour avancer vers l'emploi · Activ'Action
Description : Recherche d'emploi ou reconversion ? Rejoignez gratuitement un groupe pendant
              4 à 6 semaines pour reprendre confiance et avancer sur votre projet.
              Paris, Rennes, Strasbourg, Bordeaux.
H1          : Co-Explo : avancer dans sa recherche d'emploi, ensemble
H2          : C'est pour vous si… / Que vais-je développer ? / Comment rejoindre le programme ?
              / Vous êtes conseiller·e ? / Questions fréquentes
```
> ⚠️ « Gratuit » est à confirmer par l'association avant publication.

**FAQ à créer :** À qui s'adresse Co-Explo ? · Est-ce gratuit ? · Que vais-je développer ? · Atelier ponctuel ou programme ? · Où ? · Que se passe-t-il après le formulaire ? · Je veux d'abord comprendre · Je suis conseiller, comment orienter quelqu'un ?

## 10. Veille Google
- Suivre les annonces de Google Search Central et des « AI Overviews »
- Vérifier chaque trimestre que `robots.txt` ne bloque pas les robots des IA
- Refaire les 8 tests chaque mois
- Suivre les visites venues de `chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`

---

## Recommandations prioritaires

| # | Action | Qui | Priorité |
|---|---|---|---|
| 1 | Réécrire le title et la description de Co-Explo et de l'accueil | Association | 🔴 |
| 2 | Baliser les sous-titres en H2, sous forme de questions | Association | 🔴 |
| 3 | Ajouter une FAQ en texte visible | Association | 🔴 |
| 4 | Écrire « gratuit » et harmoniser la durée partout | Association | 🔴 |
| 5 | Déclarer un plan du site sur activaction.org | Prestataire | 🔴 |
| 6 | Ajouter des données structurées (Organization, FAQPage, Event) | Association ou prestataire | 🔴 |
| 7 | Bloc « Orienter vers Co-Explo » sur activaction.co | Association | 🟠 |
| 8 | Expliquer chaque nom d'atelier (Activ'Boost : …) | Association | 🟠 |
| 9 | Toujours écrire « Co-Explo, le programme de l'association Activ'Action » | Association | 🟠 |
| 10 | Mettre à jour HelloAsso et les fiches externes (chiffres, villes, année) | Association | 🟠 |
| 11 | Être listée dans les catalogues de partenaires d'insertion (départements, Ville de Paris) | Personne en mécénat | 🟠 |
| 12 | Fichier `llms.txt` + Open Graph | Prestataire | 🟢 |

> **Une seule intervention du prestataire** regroupe les actions 5, 6 (si besoin) et 12. Tout le reste, l'association peut le faire elle-même.

---

## Phrase pour le pitch
> « J'ai vérifié si Google et les IA peuvent lire, comprendre et recommander Activ'Action. Aujourd'hui, ils peuvent la lire, mais ils la comprennent mal. On corrige les mots, la structure et la FAQ, puis on mesure chaque mois. »
