## Introduction

Les images Docker peuvent comporter des vulnérabilités pouvant être exploiter par un hacker.
Dans ce billet, nous allons montrer comment utiliser l'utilitaire **[Trivy](https://github.com/aquasecurity/trivy)** pour scanner les potentielles vulnérabilités d'une image Docker.


## Quelques concepts liés aux vulnérabilités

* **Common Vulnerabilities and Exposures (CVE)** : base de données des problèmes de sécurité de l'information divulgués publiquement.
* **Vulnérabilité** : faiblesse qui peut être exploitée pour obtenir un accès non autorisé ou effectuer des actions non autorisées sur un système informatique
* **Exposure**: erreur qui permet à un attaquant d'accéder à un système ou à un réseau.


## Présentation de Trivy

Trivy est un scanner de vulnérabilités et de mauvaises configurations pour les containers et d’autres artefacts. Il permet de détecter des vulnérabilité sur les packages OS (Alpine, RHEL, etc.) et ceux spécifiques à des langages (Bundler, composer, yarn). 
En outre, Trivy scans les fichiers IAC comme Terraform et Kubernetes pour détecter de potentiels problèmes de configuration pouvant exposer les déploiements à des risques d’attaques

<img width="446" alt="image" src="https://user-images.githubusercontent.com/82047764/177056882-bf251e9d-e27a-4353-bdd1-1b63295e8d9c.png">


## Installation

La procédure d'installation ci-dessous est valable pour les distributions CENTOS / RHEL

```
RELEASE_VERSION=$(grep -Po '(?<=VERSION_ID=")[0-9]' /etc/os-release)
cat << EOF | sudo tee -a /etc/yum.repos.d/trivy.repo
[trivy]
name=Trivy repository
baseurl=https://aquasecurity.github.io/trivy-repo/rpm/releases/$RELEASE_VERSION/\$basearch/
gpgcheck=0
enabled=1
EOF
sudo yum -y update
sudo yum -y install trivy
```


Pour les autres distributions, vous pouvez consulter le site de Trivy : https://aquasecurity.github.io/trivy/v0.29.2/getting-started/installation/

## Utilisation

* Pour une utilisation simple, vous pouvez utiliser la syntaxe suivante

```
trivy image  simple-flask-app:latest
```
> NB: Merci de remplacer simple-flask-app:latest par votre image:tag

Les CVEs sont classés par Sévérité : UNKNOWN, LOW, MEDIUM, HIGH, CRITICAL

* Pour filter suivant une sévérité, vous pouvez utiliser la syntaxe suivante

```
trivy image --severity=CRITICAL simple-flask-app:latest
```

***

<img width="1675" alt="image" src="https://user-images.githubusercontent.com/82047764/177057554-20159cc9-6e72-4b42-b3fb-81310b875e1a.png">


***



* Pour plus d'informations, vous pouvez exécuter la commande suivante pour plus d'aide:

```
trivy image --severity=CRITICAL simple-flask-app:latest
```

> That's Folk !!!
