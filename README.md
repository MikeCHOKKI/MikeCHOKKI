<div align="center">

<img src="assets/terminal-hero.svg" alt="mike@lucidforge — Mike E.S. Chokki, ingénieur logiciel chez LucidForge Africa, Back-End Engineer & Architect" width="100%" />

<br/>

[![LucidForge Africa](https://img.shields.io/badge/LucidForge_Africa-Ing%C3%A9nieur_logiciel-D4A017?style=for-the-badge&labelColor=020617)](https://lucidforgeafrica.com)
[![ForgeLab](https://img.shields.io/badge/ForgeLab-open_source-D4A017?style=for-the-badge&labelColor=020617)](https://github.com/forgelab-dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mikechokki-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=020617)](https://linkedin.com/in/mikechokki)
[![X](https://img.shields.io/badge/X-@MikeChokki2-F8FAFC?style=for-the-badge&logo=x&logoColor=white&labelColor=020617)](https://x.com/MikeChokki2)
[![Email](https://img.shields.io/badge/Email-mikechokki5@gmail.com-D4A017?style=for-the-badge&logo=gmail&logoColor=white&labelColor=020617)](mailto:mikechokki5@gmail.com)

</div>

## `$ cat about.md`

Je construis des **infrastructures numériques souveraines pour l'Afrique de l'Ouest** : des produits qui tournent sur les serveurs de leurs propriétaires, se paient en FCFA et se supportent en français.

Côté technique, j'associe la performance de **Go** pour les services concurrents, la rigueur de **Spring Boot** pour les systèmes transactionnels, et **Laravel / React** pour livrer vite des produits utilisables : quatre plateformes LucidForge tournent aujourd'hui en production sur cette pile. Basé entre **Dakar** et **Cotonou**.

```ts
const mike = {
  role:       "Ingénieur logiciel @ LucidForge Africa · Back-End Engineer & Architect",
  jour:       "Développeur d'Application, volontaire international (programme T.A.I de l'UEMOA) @ Jilmonde Consulting (Dakar)",
  benevole:   ["Owner du pôle 3, app Flutter de check-in @ Africa Power Platform", "Contributeur open source @ codehubbers"],
  focus:      ["Systèmes distribués", "Event Sourcing / CQRS", "Souveraineté des données"],
  apprend:    ["Kubernetes", "Kafka Streams", "Go concurrency avancée"],
  devise:     "Du cahier des charges au déploiement.",
};
```

## `$ ls ~/lucidforge-africa`

| Produit | Ce que c'est | Stack | État |
|:--|:--|:--|:--|
| [**ProdPlus**](https://prodplus.lucidforgeafrica.com) | Plateforme de streaming de CCS Production : films, achats à l'unité, parrainage, billetterie | `Laravel 13` `React 19 + Inertia` `Bunny Stream` `FedaPay` `KKiaPay` `XedoPay` `SasPay` | En production depuis octobre 2026 |
| [**SetKër**](https://setker.uno) | Mise en relation des familles avec des ménagères vérifiées à Dakar, pour Kër Digital | `Laravel 13` `React 19 + Inertia` `MySQL` `Wave` | En ligne |
| [**MedTech Magazine**](https://medtech.lucidforgeafrica.com) | Magazine santé : des médecins vérifiés publient des articles gratuits pour tous | `Laravel 13` `React 19 + Inertia` `MySQL` | En ligne depuis octobre 2026 |
| **We Forge Commerce** | Boutique e-commerce en marque blanche, livrée sous licence à chaque client | `Laravel 13` `React 19 + Inertia` `MySQL` `KKiaPay` `FedaPay` | Boutiques clientes en production |
| **LeadForge** | Outil interne : CRM, factures normalisées e-MECeF, publication sur Facebook et Instagram | `Laravel 13` `React 19 + Inertia` `e-MECeF` `API Graph Meta` | Usage interne |
| [**ForgeNet**](https://forgenet.lucidforgeafrica.com) | Cloud souverain auto-hébergé : installation en une commande sur un VPS, tableau de bord, mises à jour depuis l'interface, IA sysadmin 100 % locale (Ollama) | `Go` `React` `Flutter` `Caddy` | Open source ([Apache 2.0](https://github.com/forgelab-dev/lfa-forgenet)), préversion <!-- auto:release:forgelab-dev/lfa-forgenet -->0.15.0<!-- /auto --> |
| [**lucid_core_flutter**](https://pub.dev/packages/lucid_core_flutter) | Socle Flutter commun : client API, auth, stockage chiffré, thème, widgets | `Dart` `Flutter` | Version <!-- auto:pub:lucid_core_flutter -->0.10.0<!-- /auto --> sur pub.dev, éditeur vérifié |
| [**ForgeLab**](https://github.com/forgelab-dev) | Le laboratoire open source de LucidForge Africa | — | Contributions bienvenues |

## `$ cat stack.yml`

```yaml
langages:    [Go, Java, PHP, TypeScript, Dart, Python]
back-end:    [Spring Boot, Laravel, gRPC, Kafka, FastAPI]
front-end:   [React, Inertia, Next.js, Angular, Tailwind, Flutter]
données:     [PostgreSQL, MySQL, Redis, MinIO, MariaDB]
infra:       [Docker, Traefik, Caddy, GitHub Actions, GHCR, VPS]
paiement:    [FedaPay, KKiaPay, XedoPay, SasPay, Wave]   # mobile money & carte, zone FCFA
api:         [e-MECeF (DGI Bénin), API Graph Meta, Bunny Stream]
qualité:     [JUnit 5, Testcontainers, PHPUnit, PHPStan, Vitest]
outils_ia:   [Claude Code, OpenCode, Windsurf, Ollama]
```

## `$ ls ~/projects --featured`

| Projet | Description | Stack |
|:--|:--|:--|
| [**core-banking**](https://github.com/MikeCHOKKI/core-banking) | Système bancaire Event Sourcing + CQRS : 6 modules Maven, 68 tests, idempotence Redis | `Java 21` `Spring Boot 3.4` `Kafka KRaft` `PostgreSQL` |
| [**nexusflow**](https://github.com/MikeCHOKKI/nexusflow) · [captures](screenshots/nexusflow) | Microservices polyglottes : passerelle Go, gRPC, Redis Pub/Sub, 10 conteneurs | `Go` `PHP` `React` `gRPC` |
| [**palier**](https://github.com/MikeCHOKKI/palier) | Application familiale : dépenses, sport et habitudes de chacun, données gardées sur le téléphone | `Flutter` `Dart` `lucid_core_flutter` |
| [**tiktok-agent**](https://github.com/MikeCHOKKI/tiktok-agent) | Agent de contenu autonome piloté depuis Discord, 46 tests, coût d'infra nul | `Python` `discord.py` `Llama 3` `SDXL` |
| [**Buzup**](https://buzup.app) · [captures](screenshots/buzup) | Écosystème business-to-client : annuaire, CV, pharmacies, école | `Flutter` `PHP` `Firebase` |

<details>
<summary><b>Autres projets et open source</b></summary>

<br/>

| Dépôt | Stack | Description |
|:--|:--|:--|
| [**OrbitOS**](https://github.com/codehubbers/OrbitOS) · codehubbers | `Next.js` `Service Worker` `Playwright` | Bureau dans le navigateur : ma contribution, le mode hors ligne et l'application installable (PWA), avec des mises à jour synchronisées entre onglets ([PR #213](https://github.com/codehubbers/OrbitOS/pull/213), en relecture) |
| [**next-step-ai**](https://github.com/codehubbers/next-step-ai) · codehubbers | `LLM` `RAG` | Conseiller d'admission par IA pour lycéens internationaux : [proposition d'architecture](https://github.com/codehubbers/next-step-ai/discussions/1) (choix des écoles fondé sur les données, passerelle LLM) |
| [**lfa-cli-ai**](https://github.com/MikeCHOKKI/lfa-cli-ai) | `Go` `Cobra` `Bubbletea` | CLI d'installation et de configuration d'OpenCode |
| [**lfa-cli-ui**](https://github.com/MikeCHOKKI/lfa-cli-ui) | `React` `Vite` `Tailwind` | Site de présentation du CLI |
| [**php-auth**](https://github.com/MikeCHOKKI/php-auth) | `PHP 8` `PostgreSQL` `Docker` | RBAC granulaire + JWT RS256, rotation des refresh tokens |
| [**yt-downloader**](https://github.com/MikeCHOKKI/yt-downloader) | `TypeScript` | CLI interactive de téléchargement YouTube |
| **WeForgeEdu** · [captures](screenshots/weforgeedu) | `React` `Vite` `Laravel` | Edtech francophone : candidature BYU Pathway, simulateur de coûts, mentorat |
| **Success-Delivery** · [captures](screenshots/success_delivery) | `Flutter` `PHP` `Firebase` | E-learning mobile et web pour la reconversion des chauffeurs-livreurs |
| **AfriStartup · Scolariis · 229MusicRadio · TOSSIN · PRODIJ · Xof Trader · ELLES** | `Flutter` `PHP` `MySQL` `Firebase` | Applications livrées pour des clients et projets béninois |

</details>

## `$ history --career`

```console
2026-12 → …        Contributeur open source     codehubbers           à distance
2026-11 → …        Bénévole, owner du pôle 3    Africa Power Platform Togo, à distance
2026-02 → …        Ingénieur logiciel           LucidForge Africa     Cotonou, BJ
2026-05 → …        Volontaire TAI, développeur  Jilmonde Consulting   Dakar, SN
2024-10 → 2025-10  Chef d'Exploitation IT       RAB-TECH              Cotonou, BJ
2023-07 → 2024-01  Designer Textile CAD         Glo Djibe (GDIZ)      BJ
2021-06 → 2023-07  Prestataire Informatique     RAB-TECH              BJ

2022             Licence en Génie Logiciel    IFRI Abomey-Calavi
2016             Baccalauréat                 Collège Hibiscus, Parakou
```

## `$ gh stats`

<div align="center">

<img src="assets/stats.svg" alt="Statistiques GitHub de MikeCHOKKI" width="100%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/MikeCHOKKI/MikeCHOKKI/output/snake-nuit-or.svg" alt="Grille de contributions animée" width="100%" />

</div>

## `$ contact --list`

- 📧 **mikechokki5@gmail.com** — missions, collaborations, questions techniques
- 🌍 [lucidforgeafrica.com](https://lucidforgeafrica.com) — LucidForge Africa
- 💼 [linkedin.com/in/mikechokki](https://linkedin.com/in/mikechokki) · 𝕏 [@MikeChokki2](https://x.com/MikeChokki2)
- 💜 [github.com/sponsors/forgelab-dev](https://github.com/sponsors/forgelab-dev) — soutenir nos projets open source

<div align="center">
<br/>
<sub><code>mike@lucidforge:~$ exit</code> — merci d'avoir lu jusqu'ici. Construisons des choses qui comptent pour l'Afrique.</sub>
</div>
