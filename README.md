# TP Cloud 2 : Infrastructure as Code avec OpenTofu et LocalStack

## Informations
- **Étudiant** : BAI YUEJIE
- **Formation** : Master 2 MIAGE IPM
- **Date** : Février 2025
- **Repository GitHub** : https://github.com/BAI-YUEJIE/tp2-localstack

## Objectif
Déployer des ressources AWS (S3, EC2) localement avec OpenTofu et LocalStack.

## Outils nécessaires
- OpenTofu v1.11.4
- LocalStack (Docker)
- AWS CLI
- Python 3.13.5
- awscli-local

## Structure du projet
```
tp2-localstack/
├── main.tf          # Configuration OpenTofu
├── variables.tf     # Variables OpenTofu
├── outputs.tf       # Outputs OpenTofu
├── README.md        # Documentation
├──.gitignore        # Fichiers à ignorer
└── screenshots/     # Captures d'écran
```

---

## 1. Installation et configuration des outils

### 1.1. Vérification des outils existants

**Commandes :**
```bash
docker --version
python3 --version
tofu --version
aws --version
pip3 --version
```

**Résultats :**
```
Docker version 28.4.0, build d8eb465
Python 3.13.5
OpenTofu v1.11.4 on darwin_arm64
zsh: command not found: aws
pip 25.1 from /opt/anaconda3/lib/python3.13/site-packages (python 3.13)
```

**Explication :**
Docker, Python 3.13.5, OpenTofu v1.11.4 et pip sont tous installés. AWS CLI n'est pas encore disponible, il sera installé à l'étape 1.5.

### 1.2. Téléchargement de l'image LocalStack

**Commande :**
```bash
docker pull localstack/localstack
```

**Résultat :**
```
Using default tag: latest
latest: Pulling from localstack/localstack
0dde7fb4d4fb: Pull complete
02768114807c: Pull complete
1e0e07efa39d: Pull complete
3c3c7883a0a9: Pull complete
3310e4c0a9dc: Pull complete
3700729a7837: Pull complete
998dd0bfd50e: Pull complete
7767143b5ca7: Pull complete
73074a1a91e6: Pull complete
702ce6fdfa86: Pull complete
4cc556234b57: Pull complete
fe5328b98081: Pull complete
6d49f0d2de1b: Pull complete
6e86119eeaa7: Pull complete
e3337828400a: Pull complete
45bcdaa64249: Pull complete
4f4fb700ef54: Pull complete
a390baeefb5b: Pull complete
28e48943188e: Pull complete
8c2a24178e17: Pull complete
7463875657bd: Pull complete
44610701c2b3: Pull complete
aaef5b50ac1e: Pull complete
Digest: sha256:7702ea61c6a36542a816a7368db23e1a030558fbff433545e677e84b7ffae022
Status: Downloaded newer image for localstack/localstack:latest
docker.io/localstack/localstack:latest
```

**Explication :**
L'image LocalStack (tag latest) est téléchargée depuis Docker Hub. Tous les layers sont téléchargés avec succès.

### 1.3. Lancement du conteneur LocalStack

**Commande :**
```bash
docker run -d --name localstack \
  -p 4566:4566 -p 4571:4571 \
  -e SERVICES=s3,ec2,lambda,dynamodb,cloudformation,sqs \
  -e DEBUG=1 \
  localstack/localstack
```

**Résultat :**
```
b11cb240b8ec59e1889dd474ff01a76966042fa97770ee56e9406ba1e6def483
```

**Explication :**
Le conteneur démarre en arrière-plan avec l'option -d. Les ports 4566 (services AWS simulés) et 4571 (port de gestion) sont exposés. Les services activés sont S3, EC2, Lambda, DynamoDB, CloudFormation et SQS. L'option DEBUG=1 active les logs détaillés.

**Vérification :**
```bash
docker ps
```

**Résultat :**
```
CONTAINER ID   IMAGE                  STATUS         PORTS                                            NAMES
b11cb240b8ec   localstack/localstack  Up 5 minutes   0.0.0.0:4566->4566/tcp, 0.0.0.0:4571->4571/tcp   localstack
```

### 1.4. Installation de awscli-local

**Commande :**
```bash
pip install awscli-local
```

**Résultat :**
```
Collecting awscli-local
  Downloading awscli_local-0.22.2-py3-none-any.whl.metadata (8.0 kB)
Collecting localstack-client (from awscli-local)
  Downloading localstack_client-2.11.tar.gz (11 kB)
  Preparing metadata (setup.py) ... done
Collecting boto3 (from localstack-client->awscli-local)
  Downloading boto3-1.42.40-py3-none-any.whl.metadata (6.8 kB)
Collecting botocore<1.43.0,>=1.42.40 (from boto3->localstack-client->awscli-local)
  Downloading botocore-1.42.40-py3-none-any.whl.metadata (5.9 kB)
Requirement already satisfied: jmespath<2.0.0,>=0.7.1 in /opt/anaconda3/lib/python3.13/site-packages (from boto3->localstack-client->awscli-local) (1.0.1)
Collecting s3transfer<0.17.0,>=0.16.0 (from boto3->localstack-client->awscli-local)
  Downloading s3transfer-0.16.0-py3-none-any.whl.metadata (1.7 kB)
Requirement already satisfied: python-dateutil<3.0.0,>=2.1 in /opt/anaconda3/lib/python3.13/site-packages (from botocore<1.43.0,>=1.42.40->boto3->localstack-client->awscli-local) (2.9.0.post0)
Requirement already satisfied: urllib3!=2.2.0,<3,>=1.25.4 in /opt/anaconda3/lib/python3.13/site-packages (from botocore<1.43.0,>=1.42.40->boto3->localstack-client->awscli-local) (2.3.0)
Requirement already satisfied: six>=1.5 in /opt/anaconda3/lib/python3.13/site-packages (from python-dateutil<3.0.0,>=2.1->botocore<1.43.0,>=1.42.40->boto3->localstack-client->awscli-local) (1.17.0)
Downloading awscli_local-0.22.2-py3-none-any.whl (12 kB)
Downloading boto3-1.42.40-py3-none-any.whl (140 kB)
Downloading botocore-1.42.40-py3-none-any.whl (14.6 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 14.6/14.6 MB 33.6 MB/s eta 0:00:00
Downloading s3transfer-0.16.0-py3-none-any.whl (86 kB)
Building wheels for collected packages: localstack-client
  Building wheel for localstack-client (setup.py) ... done
  Created wheel for localstack-client: filename=localstack_client-2.11-py3-none-any.whl size=10362 sha256=94718bb844d10e1ccd179754acabac400fab68bb587400c8fbb3fb2fea540f45
Successfully built localstack-client
Installing collected packages: botocore, s3transfer, boto3, localstack-client, awscli-local
  Attempting uninstall: botocore
    Found existing installation: botocore 1.36.3
    Uninstalling botocore-1.36.3:
      Successfully uninstalled botocore-1.36.3
Successfully installed awscli-local-0.22.2 boto3-1.42.40 botocore-1.42.40 localstack-client-2.11 s3transfer-0.16.0
```

**Explication :**
awscli-local (version 0.22.2) est installé avec ses dépendances : boto3, botocore et localstack-client. Il y a un avertissement de conflit de version avec aiobotocore, mais cela n'affecte pas le fonctionnement.

### 1.5. Installation de AWS CLI

**Commande :**
```bash
pip install awscli
```

**Résultat :**
```
Collecting awscli
  Downloading awscli-1.44.30-py3-none-any.whl.metadata (11 kB)
Requirement already satisfied: botocore==1.42.40 in /opt/anaconda3/lib/python3.13/site-packages (from awscli) (1.42.40)
Collecting docutils<=0.19,>=0.18.1 (from awscli)
  Downloading docutils-0.19-py3-none-any.whl.metadata (2.7 kB)
Requirement already satisfied: s3transfer<0.17.0,>=0.16.0 in /opt/anaconda3/lib/python3.13/site-packages (from awscli) (0.16.0)
Requirement already satisfied: PyYAML<6.1,>=3.10 in /opt/anaconda3/lib/python3.13/site-packages (from awscli) (6.0.2)
Requirement already satisfied: colorama<0.4.7,>=0.2.5 in /opt/anaconda3/lib/python3.13/site-packages (from awscli) (0.4.6)
Collecting rsa<4.8,>=3.1.2 (from awscli)
  Downloading rsa-4.7.2-py3-none-any.whl.metadata (3.6 kB)
Downloading awscli-1.44.30-py3-none-any.whl (4.6 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 4.6/4.6 MB 18.1 MB/s eta 0:00:00
Downloading docutils-0.19-py3-none-any.whl (570 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 570.5/570.5 kB 14.9 MB/s eta 0:00:00
Downloading rsa-4.7.2-py3-none-any.whl (34 kB)
Installing collected packages: rsa, docutils, awscli
  Attempting uninstall: docutils
    Found existing installation: docutils 0.21.2
    Uninstalling docutils-0.21.2:
      Successfully uninstalled docutils-0.21.2
Successfully installed awscli-1.44.30 docutils-0.19 rsa-4.7.2
```

**Explication :**
AWS CLI (version 1.44.30) est installé. Il y a un avertissement de conflit avec sphinx concernant docutils, mais cela ne bloque pas l'utilisation de AWS CLI.

### 1.6. Configuration de AWS CLI

**Commande :**
```bash
aws configure
```

**Entrées :**
```
AWS Access Key ID [None]: test
AWS Secret Access Key [None]: test
Default region name [None]: us-east-1
Default output format [None]: json
```

**Explication :**
Ces valeurs sont des paramètres de test spécifiques à LocalStack. La région us-east-1 est utilisée par défaut, et le format de sortie json permet une lecture structurée des résultats.

---