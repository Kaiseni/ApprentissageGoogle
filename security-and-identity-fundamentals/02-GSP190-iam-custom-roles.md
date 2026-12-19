# GSP190 — Rôles IAM personnalisés (IAM Custom Roles)

## Fiche récapitulative

| Élément | Détail |
| --- | --- |
| **Cours** | Security & Identity Fundamentals |
| **Code Lab** | `GSP190` |
| **Lien Google Skills** | [IAM Custom Roles](https://www.skills.google/focuses/1035?locale=fr&parent=catalog&path=3042) |
| **Services GCP** | `Cloud IAM`, `Cloud Shell` (permissions ciblées : App Engine, Compute Engine, Cloud Storage) |
| **Statut** | ✅ Terminé |

## Objectifs du laboratoire

- Lister les rôles attribuables et inspecter les permissions disponibles sur une ressource projet via `gcloud`.
- Créer des rôles IAM personnalisés de deux manières : à partir d'un fichier de définition `YAML` et via des options en ligne de commande (`CLI`).
- Mettre à jour un rôle personnalisé existant pour ajouter des permissions tout en préservant l'existant (`etag` et `--add-permissions`).
- Maîtriser le cycle de vie complet d'un rôle personnalisé : désactivation (`DISABLED`), suppression logique (`delete`) et restauration (`undelete`).

## Concepts clés abordés

- **Pourquoi créer des rôles personnalisés (*Custom Roles*) ?** Lorsqu'aucun rôle prédéfini ne correspond exactement au besoin métier selon le principe du moindre privilège, un rôle personnalisé permet de regrouper précisément la liste des permissions autorisées.
- **Portée de création** : un rôle personnalisé est créé au niveau **Projet** ou **Organisation**. Un rôle créé au niveau projet n'est pas réutilisable directement dans un autre projet.
- **Stades de lancement (*Launch Stages*)** :
  - `ALPHA` : phase de test initial.
  - `BETA` : test élargi avant mise en production.
  - `GA` (*General Availability*) : disponible de manière générale.
  - `DEPRECATED` : déprécié, à remplacer.
  - `DISABLED` : désactivé, les permissions associées ne sont plus accordées.
- **Contrôle de concurrence optimiste (`etag`)** : lors d'une mise à jour par fichier `YAML`, le champ `etag` garantit qu'on modifie bien la dernière version du rôle et évite d'écraser une modification concurrente.
- **Suppression douce et période de grâce** : un rôle supprimé entre dans une période de grâce de **7 jours** durant laquelle il peut être restauré avec `undelete`. Passé ce délai, sa suppression définitive est planifiée sur **30 jours** (soit **37 jours** au total avant que l'identifiant du rôle puisse être réutilisé).

## Cycle de vie d'un rôle personnalisé

```mermaid
flowchart LR
    C["Création (YAML ou CLI)"] --> A["Actif (ALPHA / BETA / GA)"]
    A --> U["Mise à jour (YAML + etag ou --add-permissions)"]
    U --> A
    A --> D["Désactivé (DISABLED)"]
    D --> S["Suppression logique (delete - grâce 7 jours)"]
    S -->|"Dans les 7 jours"| R["Restauration (undelete)"]
    R --> A
    S -->|"Après 7 jours (+30 jours)"| P["Suppression définitive"]
```

## Déroulement et étapes réalisées

### Tâche 1 : Découvrir les permissions et rôles attribuables

Depuis **Cloud Shell**, inspection des rôles attribuables au projet, des détails d'un rôle prédéfini et des permissions testables pour définir des rôles personnalisés :

```bash
# Lister tous les rôles pouvant être attribués sur le projet
gcloud iam list-grantable-roles //cloudresourcemanager.googleapis.com/projects/$DEVSHELL_PROJECT_ID

# Consulter les permissions incluses dans un rôle prédéfini
gcloud iam roles describe roles/compute.instanceAdmin

# Lister les permissions attribuables sur le projet
gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/projects/$DEVSHELL_PROJECT_ID
```

### Tâche 2 : Créer un rôle personnalisé avec un fichier YAML (`editor`)

Création du fichier de définition `role-definition.yaml` :

```yaml
title: "Role Editor"
description: "Edit access for App Versions"
stage: "ALPHA"
includedPermissions:
- appengine.versions.create
- appengine.versions.delete
```

Création du rôle `editor` dans le projet courant à partir de ce fichier :

```bash
gcloud iam roles create editor --project $DEVSHELL_PROJECT_ID \
    --file role-definition.yaml
```

### Tâche 3 : Créer un rôle personnalisé via les flags CLI (`viewer`)

Création d'un second rôle personnalisé `viewer` directement en ligne de commande sans fichier externe :

```bash
gcloud iam roles create viewer --project $DEVSHELL_PROJECT_ID \
    --title "Role Viewer" \
    --description "Custom role description." \
    --permissions compute.instances.get,compute.instances.list \
    --stage ALPHA
```

### Tâche 4 : Lister et décrire les rôles personnalisés

Vérification de la présence et des métadonnées (notamment l'`etag`) des rôles créés :

```bash
# Lister les rôles personnalisés du projet
gcloud iam roles list --project $DEVSHELL_PROJECT_ID

# Décrire le rôle editor et récupérer son etag
gcloud iam roles describe editor --project $DEVSHELL_PROJECT_ID
```

### Tâche 5 : Mettre à jour les rôles personnalisés

#### Mise à jour via un fichier YAML (`editor`)

Création de `new-role-definition.yaml` en ajoutant la permission `storage.buckets.get` et en incluant l'`etag` retourné par `gcloud iam roles describe editor` :

```yaml
title: "Role Editor"
description: "Edit access for App Versions"
stage: "ALPHA"
includedPermissions:
- appengine.versions.create
- appengine.versions.delete
- storage.buckets.get
etag: "<ETAG_ACTUEL_DU_ROLE>"
```

Application de la mise à jour :

```bash
gcloud iam roles update editor --project $DEVSHELL_PROJECT_ID \
    --file new-role-definition.yaml
```

#### Mise à jour via les flags CLI (`viewer`)

Ajout incrémental de permissions `Cloud Storage` au rôle `viewer` :

```bash
gcloud iam roles update viewer --project $DEVSHELL_PROJECT_ID \
    --add-permissions storage.buckets.get,storage.buckets.list
```

> [!WARNING]
> Lors d'une mise à jour en ligne de commande avec `gcloud iam roles update`, utilisez toujours `--add-permissions` ou `--remove-permissions`. L'option `--permissions` seule remplace intégralement la liste existante et risque de supprimer des permissions nécessaires.

### Tâche 6 : Désactiver, supprimer et restaurer un rôle personnalisé

Manipulation des états de fin de vie sur le rôle `viewer` :

```bash
# Désactiver temporairement le rôle (sans casser l'historique ni le supprimer)
gcloud iam roles update viewer --project $DEVSHELL_PROJECT_ID --stage DISABLED

# Supprimer le rôle (suppression logique : délai de grâce de 7 jours)
gcloud iam roles delete viewer --project $DEVSHELL_PROJECT_ID

# Restaurer le rôle pendant la période de grâce de 7 jours
gcloud iam roles undelete viewer --project $DEVSHELL_PROJECT_ID
```

## Bonnes pratiques & points à retenir

> [!IMPORTANT]
> Contrairement aux rôles prédéfinis, Google Cloud ne met pas automatiquement à jour les **rôles personnalisés** lorsqu'une nouvelle permission est ajoutée à un service. La maintenance et la revue périodique de ces rôles incombent à l'administrateur.

> [!TIP]
> Avant de supprimer un rôle personnalisé en production, passez-le d'abord au stade `DISABLED` afin de détecter d'éventuels effets de bord sans perdre sa définition ni ses liaisons IAM.

- Versionner les fichiers `YAML` de définition des rôles dans un dépôt Git (*Infrastructure as Code*) pour assurer la traçabilité, la relecture et la reproductibilité des permissions.
- Vérifier que chaque permission ajoutée existe et est bien prise en charge dans les rôles personnalisés (`list-testable-permissions`).

---

[← Précédent : GSP064 — Cloud IAM : Qwik Start](./01-GSP064-cloud-iam-qwik-start.md) | [Sommaire du cours](./README.md) | [Suivant : GSP199 — Comptes de service et rôles →](./03-GSP199-service-accounts-and-roles-fundamentals.md)
