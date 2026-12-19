# GSP199 — Comptes de service et rôles : principes de base (Service Accounts and Roles: Fundamentals)

## Fiche récapitulative

| Élément | Détail |
| --- | --- |
| **Cours** | Security & Identity Fundamentals |
| **Code Lab** | `GSP199` |
| **Lien Google Skills** | [Service Accounts and Roles: Fundamentals](https://www.skills.google/focuses/1038?locale=fr&parent=catalog&qlcampaign=yt18-gsp100-1736) |
| **Services GCP** | `Cloud IAM`, `Service Accounts`, `Compute Engine`, `BigQuery`, `Cloud Shell` |
| **Statut** | ✅ Terminé |

## Objectifs du laboratoire

- Créer un compte de service personnalisé avec `gcloud` et lui attribuer un rôle IAM sur un projet.
- Créer un compte de service dédié à un cas d'usage précis (`BigQuery`) avec des rôles prédéfinis respectant le moindre privilège.
- Attacher ce compte de service à une instance `Compute Engine` plutôt que d'utiliser le compte par défaut.
- Interroger un jeu de données public `BigQuery` depuis la VM à l'aide des bibliothèques clientes Python, sans clé JSON statique.

## Concepts clés abordés

- **Compte de service (*Service Account*)** : identité non humaine utilisée par une application, un script ou une VM pour s'authentifier auprès des API Google Cloud. Son identifiant suit le format :
  `<nom>@<project-id>.iam.gserviceaccount.com`.
- **Trois catégories de comptes de service** :
  - **Gérés par l'utilisateur (*User-managed*)** : créés explicitement par l'administrateur pour une charge de travail donnée.
  - **Comptes par défaut (*Default*)** : créés automatiquement par certains services (ex. Compute Engine), souvent trop permissifs (`Editor` par défaut).
  - **Agents de service gérés par Google (*Google-managed service agents*)** : gérés par Google pour permettre aux services GCP d'interagir avec les ressources du projet.
- **Double nature (principal et ressource)** : un compte de service est à la fois :
  - un **principal**, auquel on attribue des rôles IAM pour accéder à des ressources (`BigQuery`, `Cloud Storage`, etc.) ;
  - une **ressource**, sur laquelle on peut définir des politiques IAM (par exemple accorder `roles/iam.serviceAccountUser` à un utilisateur autorisé à l'attacher ou à l'emprunter).
- **Authentification sans clé statique** : lorsqu'un compte de service est attaché à une VM `Compute Engine`, les bibliothèques clientes obtiennent automatiquement des jetons OAuth2 temporaires via le serveur de métadonnées interne (`metadata.google.internal`). Cela évite de générer, stocker et exposer des fichiers de clés JSON statiques.

## Schéma d'architecture et flux d'authentification

```mermaid
flowchart LR
    subgraph CE["Compute Engine"]
        VM["VM : bigquery-instance"]
        PY["Script : query.py"]
        VM --> PY
    end

    META["Serveur de métadonnées (metadata.google.internal)"]
    SA["Compte de service : bigquery-qwiklab"]
    ROLES["Rôles IAM : BigQuery Data Viewer + BigQuery User"]
    BQ["BigQuery : publicdata.samples.natality"]

    PY -->|"Demande jeton OAuth2 temporaire"| META
    META -->|"Identité attachée"| SA
    SA --- ROLES
    PY -->|"Requête SQL authentifiée"| BQ
```

## Déroulement et étapes réalisées

### Tâche 1 : Créer un compte de service via Cloud Shell (`my-sa-123`)

Création d'un premier compte de service personnalisé depuis **Cloud Shell** :

```bash
gcloud iam service-accounts create my-sa-123 \
    --display-name "my service account"
```

### Tâche 2 : Attribuer un rôle IAM à un compte de service

Attribution d'un rôle IAM au niveau du projet (dans le cadre de la démonstration du laboratoire, `roles/editor`) au compte de service `my-sa-123` :

```bash
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
    --member="serviceAccount:my-sa-123@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/editor"
```

### Tâche 3 : Accéder à BigQuery depuis une instance Compute Engine via un compte de service dédié (`bigquery-qwiklab`)

#### 1. Créer le compte de service dédié et lui attribuer des rôles ciblés

Création de `bigquery-qwiklab` et attribution uniquement des deux rôles nécessaires à la lecture et à l'exécution de requêtes `BigQuery` (`roles/bigquery.dataViewer` et `roles/bigquery.user`) :

```bash
gcloud iam service-accounts create bigquery-qwiklab

gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
    --member="serviceAccount:bigquery-qwiklab@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/bigquery.dataViewer"

gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
    --member="serviceAccount:bigquery-qwiklab@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/bigquery.user"
```

#### 2. Créer une instance Compute Engine associée à ce compte de service

Déploiement de la VM `bigquery-instance` en attachant explicitement le compte de service `bigquery-qwiklab` (au lieu du compte de service par défaut de Compute Engine), depuis la console ou via `gcloud` avec l'option `--service-account=bigquery-qwiklab@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com`.

#### 3. Se connecter en SSH à la VM et installer les dépendances Python

Depuis **Compute Engine > Instances de VM > SSH** sur `bigquery-instance`, installation des bibliothèques clientes `BigQuery` et de leurs dépendances :

```bash
sudo apt-get update
sudo apt-get install -y git python3-pip
pip3 install --upgrade pip
pip3 install google-cloud-bigquery pyarrow pandas db-dtypes
```

#### 4. Créer et exécuter le script `query.py`

Création du script Python utilisant les identifiants `Compute Engine` liés au compte de service attaché :

```python
from google.auth import compute_engine
from google.cloud import bigquery

credentials = compute_engine.Credentials(
    service_account_email="bigquery-qwiklab@<PROJECT_ID>.iam.gserviceaccount.com"
)

query = """
SELECT year, COUNT(1) as num_babies
FROM publicdata.samples.natality
WHERE year > 2000
GROUP BY year
"""

client = bigquery.Client(
    project="<PROJECT_ID>",
    credentials=credentials,
)

print(client.query(query).to_dataframe())
```

Remplacement automatique des valeurs génériques puis exécution :

```bash
sed -i -e "s/YOUR_PROJECT_ID/$(gcloud config get-value project)/g" query.py
sed -i -e "s/YOUR_SERVICE_ACCOUNT/bigquery-qwiklab@$(gcloud config get-value project).iam.gserviceaccount.com/g" query.py

python3 query.py
```

Le script affiche un `DataFrame` Pandas contenant le nombre de naissances par année pour les années supérieures à `2000`, confirmant que la VM s'authentifie bien auprès de `BigQuery` via `bigquery-qwiklab`.

> [!NOTE]
> Si vous créez le fichier directement avec le modèle contenant `YOUR_PROJECT_ID` et `YOUR_SERVICE_ACCOUNT`, les deux commandes `sed` ci-dessus les substituent dynamiquement avec l'identifiant du projet actif.

## Bonnes pratiques & points à retenir

> [!IMPORTANT]
> Ne jamais utiliser le **compte de service par défaut de Compute Engine** en production, car il dispose souvent par défaut de privilèges trop larges (`roles/editor`). Créez un compte de service dédié par application ou charge de travail avec le strict nécessaire.

> [!WARNING]
> Évitez de créer et de télécharger des fichiers de clés privées JSON statiques lorsqu'une alternative existe. Préférez l'attachement direct de compte de service (Compute Engine), **Workload Identity** (GKE) ou l'emprunt d'identité (*Service Account Impersonation*) pour éliminer le risque de fuite de secrets durables.

- Séparer les responsabilités : attribuer des rôles distincts (`bigquery.dataViewer` pour la lecture des données, `bigquery.user` pour l'exécution de jobs).
- Surveiller régulièrement les permissions et clés actives associées aux comptes de service.

---

[← Précédent : GSP190 — Rôles IAM personnalisés](./02-GSP190-iam-custom-roles.md) | [Sommaire du cours](./README.md) | [Suivant : GSP193 — Appairage de réseaux VPC →](./04-GSP193-vpc-network-peering.md)
