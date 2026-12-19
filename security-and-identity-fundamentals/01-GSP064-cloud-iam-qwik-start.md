# GSP064 — Cloud IAM : Qwik Start (Manage Access Control with IAM)

## Fiche récapitulative

| Élément | Détail |
| --- | --- |
| **Cours** | Security & Identity Fundamentals |
| **Code Lab** | `GSP064` |
| **Lien Google Skills** | [Cloud IAM: Qwik Start](https://www.skills.google/focuses/44159?parent=catalog) |
| **Services GCP** | `Cloud IAM`, `Cloud Storage` |
| **Statut** | ✅ Terminé |

## Objectifs du laboratoire

- Explorer la console **Cloud IAM** et observer la répartition des rôles au niveau d'un projet Google Cloud.
- Tester concrètement l'effet d'un rôle basique (`Viewer`) attribué au niveau du projet sur l'accès à un bucket `Cloud Storage`.
- Révoquer un accès hérité au niveau du projet et vérifier la restriction immédiate des permissions.
- Attribuer un rôle prédéfini ciblé (`roles/storage.objectViewer`) uniquement sur la ressource concernée afin d'appliquer le principe du moindre privilège.

## Concepts clés abordés

- **Modèle IAM (triplet)** : toute politique IAM répond à trois questions :
  - **Qui** (*Principal*) : compte utilisateur Google, compte de service, groupe Google ou domaine.
  - **Peut faire quoi** (*Rôle*) : ensemble structuré de permissions atomiques (ex. `storage.objects.get`).
  - **Sur quoi** (*Ressource*) : organisation, dossier, projet ou ressource individuelle (bucket, VM, etc.).
- **Rôles basiques vs rôles prédéfinis** :
  - Les **rôles basiques** (`roles/owner`, `roles/editor`, `roles/viewer`) accordent des droits larges à l'échelle de tout le projet ; ils sont à éviter en production.
  - Les **rôles prédéfinis** (comme `roles/storage.objectViewer`) offrent une granularité adaptée à un service et une action précise.
- **Hiérarchie des ressources et héritage** : une autorisation accordée au niveau du projet est automatiquement héritée par toutes les ressources contenues dans ce projet (dont les buckets `Cloud Storage`).
- **Principe du moindre privilège (*Least Privilege*)** : accorder uniquement les permissions strictement nécessaires, sur le périmètre de ressource le plus restreint possible.

## Schéma d'architecture et évolution des accès

```mermaid
flowchart LR
    subgraph Avant["État initial : accès large au niveau du projet"]
        U2A["Username 2"] -->|"roles/viewer"| PRJA["Projet GCP"]
        PRJA -->|"Héritage"| BKTA["Bucket Cloud Storage"]
        PRJA -->|"Héritage"| OTHA["Autres ressources du projet"]
    end

    subgraph Apres["État final : moindre privilège ciblé"]
        U2B["Username 2"] -->|"roles/storage.objectViewer"| BKTB["Bucket Cloud Storage (sample.txt)"]
        U2B -.->|"Accès refusé"| PRJB["Reste du projet GCP"]
    end
```

## Déroulement et étapes réalisées

### Tâche 1 : Explorer la console IAM et les rôles au niveau du projet

1. Ouverture de deux sessions de navigation isolées (par exemple une fenêtre principale et une fenêtre privée) :
   - `Username 1` : dispose du rôle **Owner** (`roles/owner`) sur le projet pour administrer les ressources et les politiques IAM.
   - `Username 2` : dispose initialement du rôle **Viewer** (`roles/viewer`) pour vérifier les droits en lecture seule.
2. Depuis la session `Username 1`, navigation vers **IAM et administration > IAM** pour inspecter les comptes principaux listés et leurs rôles attribués au niveau du projet.

### Tâche 2 : Préparer un bucket Cloud Storage pour tester l'accès

1. Dans la session `Username 1`, ouverture de **Cloud Storage > Buckets** puis création d'un bucket avec un nom unique (par exemple basé sur l'identifiant du projet) et les paramètres par défaut.
2. Import d'un fichier de test (`sample.txt`) dans le bucket nouvellement créé.
3. Bascule vers la session `Username 2` et actualisation de la console : grâce au rôle basique `Viewer` hérité depuis le projet, `Username 2` peut consulter le projet, parcourir le bucket et lire/télécharger `sample.txt`.

### Tâche 3 : Révoquer l'accès au niveau du projet

1. Retour sur la session `Username 1` dans **IAM et administration > IAM**.
2. Repérage de `Username 2`, ouverture de l'édition du principal (icône crayon), suppression du rôle **Viewer**, puis enregistrement (**Save**).
3. Vérification dans la session `Username 2` après actualisation : l'accès au projet et à ses buckets `Cloud Storage` est désormais refusé.

> [!NOTE]
> Les modifications de politiques IAM ne sont pas toujours instantanées : un délai de propagation (souvent autour de 60 à 80 secondes) peut être nécessaire avant que la révocation ou l'ajout de droits soit pris en compte partout et par les vérifications automatiques du laboratoire.

### Tâche 4 : Ajouter des autorisations ciblées sur Cloud Storage

1. Toujours en tant que `Username 1`, ouverture du bucket dans **Cloud Storage > Buckets**, puis accès à l'onglet **Autorisations** (*Permissions*).
2. Clic sur **Accorder l'accès** (*Grant access*) :
   - **Nouveaux comptes principaux** : adresse e-mail de `Username 2`.
   - **Sélectionner un rôle** : **Cloud Storage > Lecteur des objets de l'espace de stockage** (`roles/storage.objectViewer`).
3. Enregistrement de la stratégie au niveau du bucket uniquement.
4. Vérification depuis la session `Username 2` (console ou Cloud Shell) : `Username 2` peut de nouveau accéder au fichier `sample.txt` dans ce bucket spécifique, sans retrouver d'accès global au projet ni aux autres ressources.

## Bonnes pratiques & points à retenir

> [!IMPORTANT]
> Privilégier systématiquement les **rôles prédéfinis** (et si besoin personnalisés) aux rôles basiques (`Owner`, `Editor`, `Viewer`), qui donnent un périmètre trop vaste sur l'ensemble d'un projet.

> [!TIP]
> Appliquer les autorisations au niveau de ressource le plus précis possible (bucket, dataset, instance, etc.) afin de limiter l'impact en cas de compromission d'un compte.

- Toujours tester les changements IAM avec un compte secondaire dédié pour valider l'absence de droits résiduels hérités.
- Garder à l'esprit le caractère asynchrone de la propagation IAM lors du débogage d'erreurs d'accès (`403 Forbidden`).

---

[Sommaire du cours](./README.md) | [Suivant : GSP190 — Rôles IAM personnalisés →](./02-GSP190-iam-custom-roles.md)
