# SilverMap — Radar d'intelligence de marché

SilverMap cartographie les acteurs qui façonnent le marché de la longévité en France : leaders de segment, modèles innovants, signaux stratégiques. Ce n'est pas un annuaire — c'est un **outil d'analyse des dynamiques** de la silver économie.

Ce dépôt héberge la **console publique SilverMap**, une application web autonome (`index.html`) qui embarque le jeu de données et permet de l'explorer, le filtrer et le scorer directement dans le navigateur.

👉 **Console en ligne :** publiée via GitHub Pages.

> **Note de version.** La source de vérité de ce dépôt est `index.html` (console **v2.0**, jeu de données arrêté au 2026-03-06). Ce README documente exactement ce que contient la console. La méthodologie détaillée et le changelog complet sont également consultables dans l'onglet **À propos** de l'application.

## Qu'est-ce que la silver économie ?

La silver économie regroupe l'ensemble des activités économiques dédiées aux besoins et aspirations des personnes âgées de 60 ans et plus. Ce secteur en forte croissance couvre des domaines variés : santé, accompagnement, habitat adapté, sécurité et autonomie, lien social, finances, mobilité.

L'objectif de SilverMap est de fournir une **information structurée et scorée** sur les acteurs du secteur, pour permettre des analyses de marché, identifier les dynamiques d'investissement, et cartographier l'écosystème (groupes, financements, structures fédératrices).

## Périmètre des données

Les données sont **embarquées dans `index.html`** sous la forme d'un objet JavaScript `SILVERMAP_DATA`. Il n'y a pas (plus) de fichier CSV séparé : la console est autoportante.

| Indicateur | Valeur |
|---|---|
| Entités référencées | **434** (dont **416 actives**, 18 inactives) |
| Filiales rattachées à un groupe | 44 |
| Groupes / réseaux | 9 |
| Structures d'écosystème | 33 |
| Tours de financement documentés | 93 (≈ **1,26 Md€** cumulés) |
| Investisseurs | 113 |
| Domaines d'activité | 8 |
| Départements couverts | 71 |
| Dernière mise à jour du jeu de données | 2026-03-06 |

Les données proviennent de **registres publics et de sources ouvertes** : base Sirene/INSEE, **Pappers** (effectifs, statut, procédures collectives, appartenance groupe), BODACC (société à mission), sites institutionnels des acteurs, et analyses réalisées en interne.

## Le scoring à trois axes

Chaque acteur est positionné sur **trois axes indépendants**, normalisés sur 10. Un score élevé sur un axe n'implique rien sur les autres — c'est cette indépendance qui permet les analyses croisées. Les scores sont calculés sur les critères renseignés (la complétude est documentée, champ `score_completude`).

### Axe Tech (0–10) — v3

> *Jusqu'où le client peut-il aller seul, vite, sans friction ?*

Score additif fixe basé sur 4 signaux indépendants exploitant des données existantes, plus un bonus de convergence. Pas de normalisation dynamique : un champ vide donne 0 point, ce qui est une information en soi. Un **ajustement manuel** (`ajustement_tech`, ±3 pts) permet de corriger les anomalies documentées.

| Signal | Points | Logique |
|---|---|---|
| S1 — Code APE | 0 / 2 / 3 | Tech core (informatique, fabrication électronique, R&D) → 3 · Tech adjacent (télécoms, distribution tech) → 2 · Autre → 0 |
| S2 — NLP pitch + descriptif | 0–5 | Deep tech (IA, IoT, capteur, robot…) ×2 pts + tech appliquée (plateforme, application, digital…) ×1 pt, cappé à 5 |
| S3 — Modèle économique | 0 / 1 / 2 | Marketplace/SaaS → 2 · Abonnement/Freemium → 1 · Autre → 0 |
| S4 — TLD site web | 0 / 1 | `.io` / `.tech` / `.ai` / `.app` / `.dev` → 1 · Autre → 0 |
| S5 — Convergence | 0 / 1 / 2 | ≥ 3 signaux actifs + deep tech → 2 · ≥ 3 signaux ou ≥ 2 + deep tech → 1 · Sinon → 0 |

Le détail du calcul par entité est conservé dans le champ `detail_tech`.

### Axe Maturité (0–10)

> *Peut-on compter sur cette structure dans trois ans ?*

Mesure la solidité organisationnelle. Axe factuel pur — il ne dit pas si l'offre est bonne, il dit si la structure peut tenir.

| Critère | Points | Logique |
|---|---|---|
| Ancienneté | 0–3 | ≥ 15 ans → 3 · ≥ 8 ans → 2 · ≥ 3 ans → 1 · sinon 0 |
| Taille | 0–1 | ETI/GE → 1 · PME → 0 |
| Financement externe | 0–1 | Au moins 1 tour documenté → 1 |
| Adossement groupe | 0–1 | Appartenance groupe documentée → 1 |
| Signal événementiel | −1 / +1 | Procédure collective ou cessation → −1 · Aucun signal négatif → +1 |

Détail par entité dans `detail_maturite`.

### Axe Impact (0–10)

> *Si cette solution disparaît, que vit le client ?*

Mesure l'irremplaçabilité de la réponse apportée. C'est un jugement de valeur assumé, avec une méthodologie explicable.

| Critère | Points | Logique |
|---|---|---|
| Client direct | 0–3 | Bénéficiaires → 3 · Proches/Soignants → 2 · EMS → 1 · Entreprises/État → 0 |
| Récurrence du modèle | 0–2 | Abonnement/SaaS/Marketplace → 2 · Commission/Loyer → 1 · autre → 0 |
| Essentialité du domaine | 0–2 | Soin/Santé/Prévention → 2 · Habitat/Sécurité/Mobilité → 1 · autre → 0 |
| Proximité de délivrance | 0–2 | B2C direct → 2 · B2B2C → 1 · B2B/B2G → 0 |
| ⚖️ Encadrement réglementaire | 0–1 | Activité soumise à agrément/autorisation sectorielle (ARS, ACPR, CE médical, Qualiopi…) → 1 |
| 🎯 Engagement mission | 0–1 | Société à mission OU statut ESUS OU association/fondation → 1 |

Détail par entité dans `detail_impact`. L'essentialité introduit une **hiérarchie assumée** : les besoins de soin et de santé sont jugés plus urgents que les besoins de loisir ou de confort. C'est une hypothèse de travail explicite — pas une vérité absolue.

### Lire les scores comme un radar

| Croisement | Question analytique | Ce qu'on détecte |
|---|---|---|
| 🚀 Tech ↑ × Maturité ↑ | Qui peut acquérir ? Qui scale ? | Champions et acteurs structurants |
| 💡 Tech ↑ × Maturité ↓ | Où sont les opportunités d'investissement ? | Challengers early stage à fort potentiel |
| 🏛️ Tech ↓ × Maturité ↑ | Qui risque d'être disrupté ? | Incumbents sur des modèles non technologisés |
| 🎯 Impact ↑ × Maturité ↓ | Où mettre l'argent public ? | Structures fragiles sur des besoins essentiels |
| ⚪ Tech ↑ × Impact ↓ | La tech sert-elle vraiment les personnes ? | Solutions sophistiquées déconnectées des besoins |

## Les 8 domaines

| Domaine | Description |
|---|---|
| **Santé & Prévention** | Télémédecine, e-santé, prévention, bien-être, nutrition, activité physique adaptée. |
| **Soin & Accompagnement** | Services à la personne, aide à domicile, EHPAD, soins infirmiers — le cœur historique de la Silver Éco. |
| **Habitat & Cadre de vie** | Résidences seniors, adaptation du logement, immobilier spécialisé, domotique habitat. |
| **Sécurité & Autonomie** | Téléassistance, détection de chutes, IoT, surveillance — le domaine le plus « tech ». |
| **Vie sociale & Loisirs** | Lien social, culture, voyages adaptés, plateformes communautaires, loisirs numériques. |
| **Finances & Patrimoine** | Gestion patrimoniale, assurance dépendance, viager, fintech seniors. |
| **Mobilité & Quotidien** | Transport adapté, services de proximité, portage de repas, courses, conciergerie. |
| **Travail & Transition** | Emploi des seniors, reconversion, cumul emploi-retraite, mentorat, transition professionnelle. |

## Modèle de données

`SILVERMAP_DATA` regroupe **9 tables** liées entre elles par identifiant.

### Table `entites` (434 lignes, 48 champs)

Une entité = un acteur économique référencé.

**Identité & juridique** — `id`, `nom`, `siren`, `ape_code`, `ape_nom`, `statut_juridique`, `categorie_entreprise` (PME / ETI / GE), `date_creation`, `adresse_siege`, `code_postal`, `departement`, `site_web`, `logo_url`, `dirigeant_statutaire`.

**Activité & positionnement** — `descriptif`, `pitch`, `mots_cles`, `domaine` (8 valeurs), `client` (Bénéficiaires / Proches / Soignants / EMS / Entreprises / État et collectivités), `biz_model` (Abonnement / Pay to play / Loyer / Commission / Marketplace / Subventions / Autre), `marche_geo` (Local / National / International (Eu) / International (Monde)), distribution `dist_b2c` · `dist_b2b` · `dist_b2b2c` · `dist_b2g`.

**Statut & structure** — `inactive`, `filiale`, `est_ecosysteme`, `societe_a_mission`, `statut_esus`, `procedure_collective`.

**Données Pappers** — `statut_pappers`, `effectif_pappers`, `effectif_min`, `effectif_max`, `annee_effectif`, `pappers_last_update`.

**Scoring** — `score_tech`, `ajustement_tech`, `score_maturite`, `score_impact`, `score_completude` + les détails explicables `detail_tech`, `detail_maturite`, `detail_impact`, `score_last_calculated`.

**Métadonnées** — `date_ajout`, `derniere_modification`.

### Tables relationnelles

| Table | Lignes | Champs | Rôle |
|---|---|---|---|
| `relations` | 166 | `id`, `source_id`, `cible_nom`, `type_relation`, `date_ajout` | Liens entre acteurs |
| `financements` | 93 | `id`, `entite_id`, `montant_m_eur`, `date_ajout` | Tours de financement (M€) |
| `investisseurs` | 113 | `id`, `nom`, `type`, `pays`, `notes`, `date_ajout` | Fonds & investisseurs (VC, BA, CVC, Public, Corporate, Impact…) |
| `financements_investisseurs` | 137 | `id`, `financement_id`, `investisseur_id`, `role` | Participation d'un investisseur à un tour |
| `groups` | 9 | `id`, `name`, `group_type`, `head_entity_id`, `notes`, `created_at`, `updated_at` | Groupes / réseaux (holding, acquisition, franchise, conglomérat) |
| `ecosystem_orgs` | 33 | `id`, `name`, `org_type`, `legal_status`, `department`, `scope`, `website`, `description`, … | Structures d'écosystème |
| `communautes` | 6 | `id`, `nom` | Communautés / labels |
| `entites_communautes` | 52 | `entite_id`, `communaute_id`, `date_ajout` | Appartenance d'une entité à une communauté |

### Groupes & réseaux

Certains acteurs sont organisés en groupes multi-enseignes, réseaux de franchise, ou résultent d'acquisitions ; d'autres sont des filiales de grands groupes institutionnels. SilverMap référence chaque enseigne ou filiale pertinente comme une **entité distincte avec ses propres scores**, tout en la rattachant à son groupe parent (`groups` + `filiale`). Les entités absorbées sont masquées de la vue liste.

### Structures d'écosystème

SilverMap distingue les **opérateurs économiques** (table `entites`) des **structures qui animent, fédèrent ou régulent** le secteur sans activité commerciale directe (table `ecosystem_orgs`) : gérontopôles, écosystèmes nationaux, clusters d'innovation, accélérateurs, fédérations professionnelles, institutions publiques, fondations, think tanks, chaires de recherche.

## Utilisation

### Explorer la console

Aucune installation : ouvrez l'application en ligne (GitHub Pages) ou localement.

```bash
git clone https://github.com/colbert1665/silvermap.git
cd silvermap
# ouvrir index.html dans un navigateur (double-clic),
# ou servir le dossier :
python3 -m http.server 8000   # puis http://localhost:8000
```

La console propose : vue **Table** (filtres domaine / client / catégorie / biz model / marché / départements / engagement + seuils min sur les 3 axes, tri, fiche détaillée), vue **Dashboard** (répartitions et distributions), onglets **Investisseurs**, **Écosystème** et **À propos** (méthodologie complète).

### Réutiliser les données

Le jeu de données est l'objet `SILVERMAP_DATA` dans `index.html`. Exemple d'extraction en Python :

```python
import json

html = open("index.html", encoding="utf-8").read()
start = html.index("{", html.index("SILVERMAP_DATA"))
depth = 0
for end, c in enumerate(html[start:], start):
    depth += (c == "{") - (c == "}")
    if depth == 0:
        break
data = json.loads(html[start:end + 1])

entites = data["entites"]
print(len(entites), "entités")

# Acteurs les plus « tech » d'un domaine
sante = [e for e in entites if e["domaine"] == "Santé & Prévention"]
sante.sort(key=lambda e: e["score_tech"], reverse=True)
```

## Limites et biais documentés

- Les scores sont calculés sur les données disponibles. Un score incomplet est signalé par la **complétude** — il ne pénalise pas l'acteur, il indique une incertitude.
- Le critère « essentialité du domaine » introduit une hiérarchie **assumée et discutable**.
- Les effectifs et données financières affichés au niveau groupe sont des **estimations consolidées** qui peuvent différer des données SIRET unitaires.
- Le scoring est un **outil de dialogue, pas d'autorité** : un acteur qui estime son score inexact peut communiquer les informations manquantes pour recalcul.

## Licence et propriété intellectuelle

Les **données factuelles publiques** réunies dans ce dépôt (issues de Sirene, Pappers, BODACC et sources ouvertes) sont diffusées sous licence [Etalab 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence), sous réserve de mentionner la source (« Source : SilverMap ») et la date de la version utilisée.

**Propriété intellectuelle réservée :** la méthodologie de collecte, d'enrichissement et de scoring (axes Tech / Maturité / Impact, taxonomie des 8 domaines, critères de pondération), la structure de la base et le code de la console restent la propriété exclusive d'Alexandre Faure.

## Contact et support

📧 **contact@alexandrefaure.fr**

- **Signalement d'erreurs :** précisez le SIREN de l'entité concernée et la nature de l'erreur.
- **Recalcul de score :** communiquez les informations manquantes pour un recalcul.
- **Suggestions d'évolution :** vos retours sur les besoins d'enrichissement sont les bienvenus.

## Changelog (extrait)

Le changelog complet est dans l'onglet **À propos** de la console.

| Version | Date | Changements |
|---|---|---|
| **v2.0** | 2026-03-06 | Scoring Tech v3 : refonte complète sur signaux existants (APE, NLP, biz_model, TLD, convergence). Score additif fixe 0-10, ajustement manuel ±3 pts traçable. |
| v1.9 | 2026-03-05 | Scoring v2.1 : statut ESUS, agrément, encadrement réglementaire. Badges ⚖️ Encadré / 🎯 Mission. Filtre Engagement. |
| v1.8 | 2026-03-03 | Nettoyage dirigeants (302 noms Pappers) et pitchs (409 descriptifs standardisés). |
| v1.7 | 2026-02-25 | Suppression de la notion d'offre : domaine, client, biz model, scores intégrés à l'entité. |
| v1.6 | 2026-02-24 | Onglet Écosystème : structures migrées vers une table dédiée. |
| v1.5 | 2026-02-24 | Groupes et réseaux : têtes de groupe, filiales, périmètre groupe. |
| v1.4 | 2026-02-23 | Onglet Investisseurs + financements enrichis dans les fiches. |
| v1.3 | 2026-02-23 | Enrichissement Pappers (financier, procédures collectives, groupe). |
| v1.0–1.2 | 2026-02-22 | Version initiale : vues Table & Dashboard, filtres, fiches, À propos. |

---

*Dernière mise à jour du README : juin 2026 — aligné sur la console v2.0.*
