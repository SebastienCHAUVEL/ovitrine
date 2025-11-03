# O'vitrine — Conception d'un site vitrine sur brief client

Atelier de conception conduit en autonomie dans le cadre de la formation **Concepteur Développeur d'Applications (CDA)** chez O'clock — bloc C, challenges SC01E01 et SC01E02 (3-4 novembre 2025).

À partir d'un brief client fictif (« O'vitrine », pour la société *The Marvelous Corporation*), ce repo regroupe la phase de conception fonctionnelle d'un site vitrine présentant un portfolio de projets numériques.

## Livrables

| Étape | Document | Format |
|---|---|---|
| Brief & analyse du besoin | `docs/conception/analyse-besoin/clarifications.md` | Markdown |
| Document de conception (questions, archi, user stories, abuse stories) | `docs/challenges/CHALL-SC01E01/Conception.md` | Markdown |
| User stories détaillées | `docs/conception/analyse-besoin/user-stories.md` | Markdown |
| Diagramme de cas d'utilisation | `docs/conception/analyse-besoin/dcu-vitrines.puml` | PlantUML |
| Wireframe des écrans principaux | `docs/challenges/CHALL-SC02E02/Ovitrine - Wireframe.png` | PNG |
| Schéma de navigation entre écrans | `docs/challenges/CHALL-SC02E02/navigation-ovitrine.puml` | PlantUML (diag. d'états) |
| Diagramme de séquence (formulaire de contact) | `docs/challenges/CHALL-SC02E02/sequence-contact.puml` | PlantUML |

## Consignes du challenge (briefs profs)

- `docs/challenges/CHALL-SC01E01/CHALL-SC01E01.md` — Conception (analyse du besoin + DCU + user stories)
- `docs/challenges/CHALL-SC01E02/CHALL-SC01E02.md` — Web design (wireframe + maquettage)

## Compiler les diagrammes PlantUML

```bash
# Avec l'extension PlantUML de VS Code : Alt+D sur le fichier .puml
# Ou en ligne de commande :
plantuml docs/conception/analyse-besoin/dcu-vitrines.puml
plantuml docs/challenges/CHALL-SC02E02/navigation-ovitrine.puml
plantuml docs/challenges/CHALL-SC02E02/sequence-contact.puml
```

## Historique

Ce repo est extrait du repo d'atelier `SC01234-oquiz-SebastienCHAUVEL` (branches `challenge-j1` et `challenge-j2`). Les commits ci-dessous reproduisent le découpage chronologique du travail :

- **j1 (3 nov. 2025)** — Conception + DCU
- **j2 (4 nov. 2025 → 4 mai 2026)** — Wireframe, diagramme de séquence, schéma de navigation
