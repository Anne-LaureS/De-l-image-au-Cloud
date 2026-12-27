# 🐳 De l'image au cloud

[![Image](https://img.shields.io/github/actions/workflow/status/Anne-LaureS/De-l-image-au-Cloud/publier-image.yml?branch=main&style=for-the-badge&label=Image&logo=githubactions&logoColor=white)](https://github.com/Anne-LaureS/De-l-image-au-Cloud/actions/workflows/publier-image.yml)
![Docker](https://img.shields.io/badge/Docker-durci-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-non%20root-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-0d1117?style=for-the-badge)](LICENSE)

Une image Nginx **durcie** qui sert une page statique : utilisateur non root, en-têtes de sécurité,
version du serveur masquée et base légère choisie **sur mesure des vulnérabilités**. Elle est publiée
sur GitHub Container Registry. Le déploiement sur AWS (ECR puis ECS Fargate) est écrit en Terraform.

## 🗺️ En un coup d'œil

```mermaid
%%{init: {"themeVariables":{"fontSize":"12px"},"flowchart":{"nodeSpacing":20,"rankSpacing":22,"padding":6}}}%%
flowchart LR
  R["❓ Image par défaut :<br/>version exposée, aucun en-tête,<br/>paquets inutiles"]:::risk
  D["🐳 Image durcie<br/>non root, en-têtes OWASP,<br/>base alpine"]:::step
  G["📦 GitHub Container Registry<br/>construite à chaque changement"]:::step
  A["☁️ AWS en Terraform<br/>réseau déployé,<br/>ECR et ECS écrits"]:::todo
  V["✅ Moins de surface d'attaque,<br/>exécutable par tous"]:::value
  R --> D --> G --> V
  D -.-> A
  classDef risk fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef step fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1f2328
  classDef todo fill:#ffffff,stroke:#8c959f,stroke-dasharray:4 3,color:#1f2328
  classDef value fill:#ffffff,stroke:#1f2328,stroke-width:2px,color:#1f2328
```

## 📌 Ce qui est prouvé et ce qui ne l'est pas

| Élément | Statut |
|---|---|
| Image durcie, en-têtes vérifiés avec `curl` | ✅ testé |
| Comparaison des vulnérabilités alpine et Debian slim avec Trivy | ✅ mesuré |
| Publication sur GitHub Container Registry | ✅ automatisée |
| Réseau AWS (VPC, sous-réseau, routage, groupe de sécurité) | ✅ déployé |
| Registre ECR, rôles IAM et service ECS Fargate | 🟡 écrits en Terraform, **jamais déployés** : permissions refusées sur le compte AWS de formation |

Ce compte n'est plus actif.

## ▶️ Essayer

```bash
docker run --rm -p 8080:8080 ghcr.io/anne-laures/demo-web:latest
```

Puis ouvrir <http://localhost:8080>.

Avec les protections d'exécution (lecture seule, aucune capacité Linux) :

```bash
docker run -d --name demo-web \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -p 8080:8080 \
  ghcr.io/anne-laures/demo-web:latest
```

## 🛡️ Durcissement

| Choix | Effet |
|---|---|
| Base `nginx-unprivileged` en version fixée | pas de root, build reproductible |
| Variante alpine | moins de paquets donc moins de failles possibles |
| `server_tokens off` | le numéro de version n'est plus annoncé |
| Six en-têtes de sécurité | protection contre le clickjacking et l'interprétation de contenu |
| Fichiers cachés refusés | `.env` ou `.git` ne sont pas servis |

Résultat de l'analyse Trivy au moment du test (vulnérabilités HIGH et CRITICAL) :

| Base | CRITICAL | HIGH | Total | Taille sur disque |
|---|---|---|---|---|
| alpine (retenue) | 2 | 32 | **34** | 73,7 Mo |
| Debian slim | 12 | 106 | **118** | 279 Mo |

La plupart de ces failles ont un correctif : la version de base reste à mettre à jour.

## 🗂️ Structure du repo

```text
De-l-image-au-Cloud/
├── .github/workflows/   # construction et publication de l'image
├── docker/web/          # Dockerfile, configuration Nginx, page servie
├── terraform/aws/       # réseau, ECR, IAM, ECS Fargate
└── docs/rapport.md      # démarche, preuves et analyses
```

## 📘 Le rapport

[`docs/rapport.md`](docs/rapport.md) détaille les décisions de durcissement, les sorties `curl` avant
et après, la comparaison Trivy, le blocage rencontré sur AWS, l'intérêt des tags immuables face à
l'incident `tj-actions` et ce que les protections changent face au malware Doki.

## 📜 Licence

Publié sous licence [MIT](LICENSE) © 2026 Anne-LaureS : réutilisation libre, à condition de conserver la
mention de copyright. Fourni « tel quel », sans garantie.
