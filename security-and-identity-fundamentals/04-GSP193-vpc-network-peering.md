# GSP193 — Appairage de réseaux VPC (VPC Network Peering)

## Fiche récapitulative

| Élément | Détail |
| --- | --- |
| **Cours** | Security & Identity Fundamentals |
| **Code Lab** | `GSP193` |
| **Plateforme** | Google Cloud Skills Boost — *VPC Network Peering* |
| **Services GCP** | `VPC Network`, `VPC Network Peering`, `Compute Engine`, `Cloud Firewall`, `Cloud Shell` |
| **Statut** | ✅ Terminé |

## Objectifs du laboratoire

- Configurer deux projets Google Cloud distincts (**Projet A** et **Projet B**) avec chacun un réseau VPC personnalisé, un sous-réseau dans une région éloignée (`us-west1` et `us-east4`), une machine virtuelle et des règles de pare-feu autorisant `SSH` et `ICMP`.
- Établir un appairage de réseaux VPC (*VPC Network Peering*) bidirectionnel entre `network-a` et `network-b`.
- Vérifier l'échange automatique des routes privées et valider la connectivité interne via `ping` de `vm-b` vers `vm-a`.

## Concepts clés abordés

- **Appairage de réseaux VPC (*VPC Network Peering*)** : connexion privée directe entre deux réseaux VPC (au sein d'un même projet, de deux projets distincts ou de deux organisations différentes). Le trafic transite par les adresses IP internes (`RFC 1918`) sur le backbone privé de Google Cloud sans passer par l'Internet public.
- **Configuration symétrique (bidirectionnelle) obligatoire** : créer le peering d'un seul côté ne suffit pas ; la connexion reste à l'état `Inactive` tant que l'autre réseau n'a pas créé le peering réciproque. Une fois les deux côtés configurés, les réseaux se synchronisent automatiquement, passent à l'état `Active` et échangent leurs routes de sous-réseaux.
- **Plages IP sans chevauchement (*Non-overlapping CIDR*)** : les sous-réseaux des VPC appairés doivent utiliser des plages d'adresses IP disjointes (ici `10.0.0.0/16` pour `network-a` et `10.8.0.0/16` pour `network-b`).
- **Non-transitivité** : l'appairage n'est pas transitif. Si le réseau A est appairé au réseau B et B au réseau C, A ne peut pas communiquer avec C en passant par B.
- **Indépendance administrative** : chaque projet reste autonome pour gérer ses règles de pare-feu et ses politiques IAM ; les règles de pare-feu ne sont pas partagées entre VPC appairés.
- **Bénéfices principaux** :
  - **Sécurité** : les services communiquent en IP internes sans être exposés sur Internet.
  - **Latence** : routage direct sur le réseau privé mondial de Google.
  - **Coûts** : facturation au tarif du trafic interne plutôt qu'en trafic sortant (*egress*) via adresses IP publiques.

## Architecture mise en place

| Paramètre | Projet A | Projet B |
| --- | --- | --- |
| **ID du projet** | `qwiklabs-gcp-02-5abca700478a` | `qwiklabs-gcp-04-1be1f226ddbe` |
| **Réseau VPC** | `network-a` (mode `custom`) | `network-b` (mode `custom`) |
| **Sous-réseau** | `network-a-subnet` (`10.0.0.0/16`) | `network-b-subnet` (`10.8.0.0/16`) |
| **Région / Zone** | `us-west1` / `us-west1-a` | `us-east4` / `us-east4-a` |
| **Instance VM** | `vm-a` (`e2-small`) | `vm-b` (`e2-small`) |
| **IP interne** | `10.0.0.2` | `10.8.0.2` |
| **Pare-feu** | `network-a-fw` (`tcp:22,icmp`) | `network-b-fw` (`tcp:22,icmp`) |
| **Peering sortant** | `peer-ab` (`Active`) | `peer-ba` (`Active`) |

```mermaid
flowchart LR
    subgraph PA["Projet A (us-west1)"]
        subgraph VPCA["VPC : network-a"]
            SUBA["Sous-réseau : network-a-subnet (10.0.0.0/16)"]
            VMA["VM : vm-a (10.0.0.2)"]
            FWA["Pare-feu : network-a-fw (tcp:22, icmp)"]
            SUBA --- VMA
            FWA -.->|"Protège"| VMA
        end
    end

    subgraph PB["Projet B (us-east4)"]
        subgraph VPCB["VPC : network-b"]
            SUBB["Sous-réseau : network-b-subnet (10.8.0.0/16)"]
            VMB["VM : vm-b (10.8.0.2)"]
            FWB["Pare-feu : network-b-fw (tcp:22, icmp)"]
            SUBB --- VMB
            FWB -.->|"Protège"| VMB
        end
    end

    VPCB <-->|"peer-ab / peer-ba (VPC Network Peering - Active)"| VPCA
    VMB -->|"ping ICMP vers 10.0.0.2 (backbone privé)"| VMA
```

## Déroulement et étapes réalisées

### Tâche 1 : Initialisation et sélection des deux projets dans Cloud Shell

Configuration de l'environnement **Cloud Shell** sur chacun des deux projets afin d'exécuter les commandes dans le bon contexte (`core/project`) :

```bash
# Onglet Projet A
gcloud config set project qwiklabs-gcp-02-5abca700478a

# Onglet Projet B
gcloud config set project qwiklabs-gcp-04-1be1f226ddbe
```

![Configuration du Projet A dans Cloud Shell](./assets/GSP193/01-setup-projet-a.png)

![Configuration du Projet B dans Cloud Shell](./assets/GSP193/02-setup-projet-b.png)

### Tâche 2 : Création du VPC, du sous-réseau, de la VM et du pare-feu sur le Projet A

Sur le **Projet A** (`qwiklabs-gcp-02-5abca700478a`), création d'un réseau VPC personnalisé, d'un sous-réseau dans `us-west1`, d'une VM `e2-small` et d'une règle de pare-feu autorisant `SSH` (`tcp:22`) et `ICMP` :

```bash
gcloud compute networks create network-a --subnet-mode custom

gcloud compute networks subnets create network-a-subnet --network network-a \
    --range 10.0.0.0/16 --region us-west1

gcloud compute instances create vm-a --zone us-west1-a \
    --network network-a --subnet network-a-subnet --machine-type e2-small

gcloud compute firewall-rules create network-a-fw --network network-a --allow tcp:22,icmp
```

Résultats observés :
- `vm-a` créée et démarrée dans `us-west1-a` avec l'adresse IP interne **`10.0.0.2`**.
- Règle de pare-feu `network-a-fw` active (`DIRECTION: INGRESS`, `PRIORITY: 1000`, `ALLOW: tcp:22,icmp`).

![Création du VPC network-a et du sous-réseau network-a-subnet](./assets/GSP193/03-vpc-subnet-projet-a.jpg)

![Création de vm-a et de la règle de pare-feu network-a-fw](./assets/GSP193/04-vm-firewall-projet-a.png)

### Tâche 3 : Création du VPC, du sous-réseau, de la VM et du pare-feu sur le Projet B

Même démarche sur le **Projet B** (`qwiklabs-gcp-04-1be1f226ddbe`), dans une région éloignée (`us-east4`) et avec une plage CIDR disjointe (`10.8.0.0/16`) :

```bash
gcloud compute networks create network-b --subnet-mode custom

gcloud compute networks subnets create network-b-subnet --network network-b \
    --range 10.8.0.0/16 --region us-east4

gcloud compute instances create vm-b --zone us-east4-a \
    --network network-b --subnet network-b-subnet --machine-type e2-small

gcloud compute firewall-rules create network-b-fw --network network-b --allow tcp:22,icmp
```

Résultats observés :
- `vm-b` créée et démarrée dans `us-east4-a` avec l'adresse IP interne **`10.8.0.2`**.
- Règle de pare-feu `network-b-fw` active (`DIRECTION: INGRESS`, `PRIORITY: 1000`, `ALLOW: tcp:22,icmp`).

![Création du VPC network-b et du sous-réseau network-b-subnet](./assets/GSP193/05-vpc-subnet-projet-b.jpg)

![Création de vm-b et de la règle de pare-feu network-b-fw](./assets/GSP193/06-vm-firewall-projet-b.png)

### Tâche 4 : Configuration et activation du VPC Network Peering (Projet A ↔ Projet B)

1. **Côté Projet A** (`network-a`) : création de la connexion d'appairage `peer-ab` ciblant le réseau `network-b` du projet `qwiklabs-gcp-04-1be1f226ddbe`. Tant que le peering réciproque n'existe pas, le statut reste à **`Inactive`**.
2. **Côté Projet B** (`network-b`) : création de la connexion réciproque `peer-ba` ciblant le réseau `network-a` du projet `qwiklabs-gcp-02-5abca700478a`.
3. **Activation automatique** : dès que les deux côtés sont déclarés, les deux réseaux établissent automatiquement la session d'appairage et passent tous deux au statut **`Active`**.

![Peering peer-ba actif sur network-b](./assets/GSP193/07-peering-network-b-active.png)

![Peering peer-ab actif sur network-a](./assets/GSP193/08-peering-network-a-active.png)

#### Vérification de la route d'appairage échangée automatiquement

En listant les routes du Projet A (`gcloud compute routes list --project qwiklabs-gcp-02-5abca700478a`), on constate l'ajout automatique de la route vers le sous-réseau de `network-b` :

- `NAME` : `peering-route-1c2c56bb0de049fa`
- `NETWORK` : `network-a`
- `DEST_RANGE` : `10.8.0.0/16`
- `NEXT_HOP` : `peer-ab`
- `PRIORITY` : `0`

![Route d'appairage automatiquement ajoutée dans network-a](./assets/GSP193/09-routes-peering-projet-a.jpg)

### Tâche 5 : Validation de la connectivité privée (`ping` de `vm-b` vers `vm-a`)

Connexion en **SSH** sur `vm-b` (dans `us-east4-a`) puis lancement d'un `ping` vers l'adresse IP interne de `vm-a` (`10.0.0.2`, dans `us-west1-a`) :

```bash
ping 10.0.0.2
```

Résultat obtenu :
- **5 paquets transmis, 5 reçus, 0 % de perte** (`time 4007ms`).
- **Latence (RTT)** : `min = 59.503 ms` / **`avg = 59.978 ms`** / `max = 61.581 ms` (`mdev = 0.804 ms`), ce qui reflète le transit privé côte Est (`us-east4`) ↔ côte Ouest (`us-west1`) sur le réseau Google Cloud.

![Test de ping réussi de vm-b vers l'IP interne de vm-a](./assets/GSP193/10-ping-vm-b-vers-vm-a.jpg)

## Retour d'expérience & points à retenir

Ce laboratoire m'a permis de mettre en place deux réseaux VPC personnalisés situés dans deux projets et deux régions éloignées (`us-west1` et `us-east4`), puis de les relier de manière privée. Le point clé retenu concerne le mécanisme d'activation du peering : si la liaison n'est créée que d'un seul côté, elle reste à l'état **inactif** ; une fois configurée sur les deux réseaux (`peer-ab` et `peer-ba`), ils se synchronisent automatiquement, activent la connexion et échangent leurs routes internes sans intervention supplémentaire.

> [!IMPORTANT]
> Planifiez toujours des plages CIDR **strictement disjointes** avant de concevoir des VPC destinés à être appairés (tout chevauchement bloque l'établissement du peering). Gardez aussi à l'esprit que le VPC Network Peering est **non transitif**.

> [!TIP]
> Dans ce laboratoire, les règles `network-a-fw` et `network-b-fw` autorisent `tcp:22,icmp` sans restreindre la source afin de simplifier les tests. En production, durcissez ces règles avec `--source-ranges` (par exemple `10.8.0.0/16` côté `network-a` et `10.0.0.0/16` côté `network-b`) et privilégiez **Identity-Aware Proxy (IAP)** pour les connexions SSH.

> [!NOTE]
> Les routes de sous-réseaux sont échangées automatiquement, mais l'option `Custom routes` reste désactivée (`None`) par défaut : l'import/export de routes personnalisées doit être activé explicitement si nécessaire.

---

[← Précédent : GSP199 — Comptes de service et rôles](./03-GSP199-service-accounts-and-roles-fundamentals.md) | [Sommaire du cours](./README.md)
