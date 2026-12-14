---
title: "Inventaire, playbooks et modules Ansible"
description: "Construire un inventaire Ansible, écrire un playbook et utiliser des modules pour automatiser la configuration de managed nodes."
show_toc: true
---

## Introduction

Cette ressource a pour objectif de te guider dans l'utilisation d'Ansible avec, entre autres, la manipulation des playbooks.

![](images/ansible-introduction.png)

---

## 🎯 Objectifs

- ✅ Comprendre ce qu'est l'inventaire Ansible
- ✅ Comprendre ce qu'est un playbook Ansible
- ✅ Comprendre ce qu'est un module Ansible
- ✅ Exécuter un playbook sur un hôte distant
- ✅ Utiliser des modules

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Découverte et installation d'Ansible"](https://simplonco.github.io/infra-decouverte-et-installation-d-ansible/)

Et avoir donc :

- Un control node Ansible prêt à l'emploi
- Au moins un managed node distant avec Debian et Python ou, à défaut, une machine virtuelle en local équipée de la même façon

---

## 📖 Ansible en bref

[Ansible](https://www.ansible.com/) simplifie la gestion des configurations et l'automatisation des tâches.

En utilisant un langage déclaratif, Ansible permet de décrire l'état souhaité d'un système et d'automatiser son déploiement.

Développé en Python, son utilisation passe par la connexion vers des hôtes distants, en ssh. Ces hôtes doivent être déclarés dans un `fichier d'inventaire`.

Une fois l'inventaire en place, Ansible s'y connecte pour y jouer des "tâches" que l'on déclare dans un `playbook`.

Une tâche peut être l'installation d'un service, la création d'un compte utilisateur, etc. Tout ce qu'un administrateur peut être amené à faire manuellement sur le serveur cible.

Nous allons voir ici comment construire un inventaire et concevoir un playbook qui fait appel à un module.

## 📖 Inventaire Ansible

`L'inventaire` Ansible est une collection d'hôtes (`managed nodes`) définis à l'avance.

C'est une source de données qui contient la liste des adresses IP ou des noms de domaine des serveurs, ainsi que des informations supplémentaires telles que les utilisateurs SSH et les mots de passe.

Un inventaire peut être sous différents formats :

- un fichier `INI`
- un fichier `YAML`
- un fichier `TOML`
- une `source de données dynamiques` en provenance d'un script
- une [host_list](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/host_list_inventory.html)

Chacun de ces formats est géré par des [plugins](https://docs.ansible.com/ansible/latest/collections/index_inventory.html) Ansible spécifiques.

Voici un exemple d'inventaire au format yaml :

```yaml
---
serveurs-web:
  hosts:
    192.168.1.10:
      ansible_connection: ssh
      ansible_user: toor
      ansible_ssh_private_key_file: ~/.ssh/id_rsa
    192.168.1.11:

serveurs-monitoring:
  hosts:
    192.168.1.20:
```

**How to build your inventory**

Explication du fonctionnement de l'inventaire (documentation officielle).

[https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
{:.alert-info}

**Pour que ce fichier soit pris en compte**, il est nécessaire de le spécifier dans un des `fichiers de configuration` d'Ansible.

**Ansible Configuration Settings**

Explication sur ce qui compose la configuration d'Ansible.

[https://docs.ansible.com/ansible/latest/reference_appendices/config.html](https://docs.ansible.com/ansible/latest/reference_appendices/config.html)
{:.alert-info}

Pour cette ressource, nous allons passer par le fichier `~/.ansible.cfg`, qui se situe donc à la racine du répertoire d'accueil (home) de l'utilisateur courant.

Et on va mettre à l'intérieur de celui-ci :

```ini
[defaults]
inventory = ~/.ansible-inventory.yml
```

Pour voir si notre fichier de configuration est pris en compte, on peut vérifier ainsi :

```bash
ansible-config view
```

Ce qui doit afficher le contenu précédemment inséré.

Une commande pratique également : `ansible-config dump --only-changed`, qui permet de lister ce qui a été modifié.
{:.alert-info}

Il est également possible de faire appel directement au fichier d'inventaire en passant le chemin complet en paramètre de la commande `ansible-playbook`.

La commande suivante permet de tester et lister le contenu d'un inventaire :

*En spécifiant le fichier d'inventaire*

```bash
ansible-inventory -i ~/.ansible-inventory.yml --list
```

Sans spécifier le fichier d'inventaire, celui du fichier .ansible.cfg sera pris en compte :

```bash
ansible-inventory --list
```

Dans cette commande, si tu ne passes pas de paramètre `-i`, ce sera donc le fichier d'inventaire défini dans le fichier `.ansible.cfg` qui sera listé ainsi que toutes les autres sources connues d'Ansible.

Un retour d'erreur s'affiche si l'inventaire est incorrect.

Attention, **cette commande ne teste pas la connexion aux différents managed nodes**, c'est uniquement une vérification syntaxique ou pour lever d'éventuelles anomalies.
{:.alert-warning}

Une fois l'inventaire renseigné et sa syntaxe validée, on peut exécuter la commande suivante pour tester la connexion aux managed nodes inventoriés :

```bash
ansible -i inventory.yml serveurs-monitoring -m ping
```

On utilise ici la commande `ansible`, avec l'inventaire `inventory.yml` du répertoire courant, on cible le groupe de serveurs `[serveurs-monitoring]` et on y lance le module `ping`.

Il devrait s'afficher ce qui suit :

```text
vm1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

Dans le cas contraire, de nombreux messages d'erreurs peuvent apparaître comme par exemple celui ci-dessous, lorsqu'un managed node de l'inventaire est injoignable :

```text
192.168.1.20 | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh: ssh: connect to host 192.168.1.20 port 22: No route to host",
    "unreachable": true
}
```

## 📖 Les Playbooks Ansible

Un [playbook](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) est un fichier YAML qui contient une série de tâches à effectuer sur un ensemble de managed nodes.

Chaque tâche est associée à un module Ansible qui effectue une action spécifique.

Voici un exemple de playbook qui va permettre d'installer, sur des managed nodes, un serveur HTTP et de le démarrer :

{% raw %}
```yaml
---
- name: Configurer un serveur web
  hosts: serveurs-web
  remote_user: toor

  vars:
    apache_package: apache2
    apache_service: apache2

  tasks:
    - name: Installer Apache
      apt:
        name: "{{ apache_package }}"
        state: present

    - name: Démarrer le service Apache
      service:
        name: "{{ apache_service }}"
        state: started

  handlers:
    - name: Redémarrer Apache si la configuration change
      service:
        name: "{{ apache_service }}"
        state: restarted
      listen: "reload_configuration"
```
{% endraw %}

Un playbook comme celui ci-dessus est composé des éléments suivants :

- hosts (obligatoire) : fait référence à ce qu'il y a dans le fichier d'inventaire, doit pointer vers les managed nodes concernés par le playbook
- tasks (obligatoire) : tâches qui seront exécutées sur les managed nodes, définis dans `hosts`
- vars (optionnel) : variables que l'on peut ajouter pour configurer ce playbook spécifiquement
- remote_user (optionnel) : utilisateur distant possédant les privilèges nécessaires pour la bonne exécution des tâches (peut être couplé à l'option --become si nécessaire)
- handlers (optionnel) : actions annexes, comme par exemple le redémarrage d'un service

Pour rappel, il faut utiliser l'option `--become` ou `--become-user <username>` pour jouer les tâches avec un compte utilisateur ayant les privilèges appropriés.
{:.alert-info}

Lorsqu'un playbook Ansible est lancé avec l'option `--check`, cela indique à Ansible de ne pas appliquer réellement les changements sur les managed nodes. Au lieu de cela, Ansible effectue une simulation pour montrer quels changements seraient apportés sans les appliquer réellement. Cela ne garantit pas le bon fonctionnement du playbook mais permet au moins d'en valider la syntaxe et la bonne exécution.

## 📖 Les Modules Ansible

Les [modules](https://docs.ansible.com/ansible/2.9/modules/list_of_all_modules.html) Ansible sont des composants qui effectuent des tâches spécifiques.

Développés principalement en Python, il est également possible de les développer dans tout langage gérant les **retours json**.

Ils sont exécutés, soit à partir des `playbooks` soit directement via la commande `ansible`, pour modifier l'état d’une propriété d’un hôte.

Voici un exemple d'utilisation du module apt pour installer un paquet sur des managed nodes spécifiques :

```yaml
---
- name: Installer le paquet htop
  hosts: serveurs-monitoring
  tasks:
    - name: Installation du paquet htop
      apt:
        name: htop
        state: present
```

Il y a de nombreux modules déjà présents et exploitables directement sans installation complémentaire dans Ansible et il est également possible de les développer soi-même.

Il est possible de les lister via cette commande :

```bash
ansible-doc -l
```

Et pour consulter la documentation d'un module (`<module>` étant à remplacer par le nom du module souhaité) :

```bash
ansible-doc <module>
```

Voici un listing de modules intéressants à consulter dans un premier temps, histoire d'appréhender le format de la documentation :

```bash
ansible-doc setup
ansible-doc ping
ansible-doc uri
ansible-doc apt
```

## ☝️ Résumé

Pour commencer à utiliser Ansible il est nécessaire de déclarer son infrastructure via le fichier d'inventaire puis ensuite de construire un playbook pour regrouper l'ensemble des tâches que l'on souhaite exécuter sur les managed nodes.

L'utilisation de modules permet de gagner en lisibilité sur les playbooks et de se passer de scripts pour réaliser des tâches bien souvent communes ou habituelles.

---

## 📝 Quiz

{% capture quiz_data %}
[
  {"question": "Qu'est-ce qu'un playbook Ansible ?", "options": ["Un fichier de configuration pour le serveur web", "Un module Ansible pour installer des paquets", "Un fichier YAML décrivant une série de tâches à effectuer sur des nœuds spécifiques"], "correct": 2},
  {"question": "Quelle est la fonction principale des modules Ansible ?", "options": ["Gérer la configuration du système d'exploitation", "Effectuer des tâches spécifiques, comme l'installation de logiciels ou la gestion des fichiers", "Contrôler le flux d'exécution des playbooks"], "correct": 1},
  {"question": "Que contient généralement un playbook Ansible ?", "options": ["Des scripts Bash complexes", "Des tâches, chaque tâche étant associée à un module Ansible", "Un code source Python"], "correct": 1},
  {"question": "Qu'est-ce que l'inventaire Ansible ?", "options": ["Un outil pour gérer les versions des playbooks", "Un fichier texte qui répertorie les nœuds sur lesquels Ansible doit exécuter des tâches", "Un module pour la gestion des configurations système"], "correct": 1}
]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

Mets en place un inventaire au format YAML contenant les informations d'au moins 3 managed nodes (fonctionnels de ton côté) et un playbook.

L'inventaire doit contenir deux groupes d'hôtes :

1. un groupe serveur web
2. un groupe serveur de base de données

Le playbook doit permettre d'installer le serveur HTTP Nginx sur le groupe "serveur web" et installer le serveur de base de données MariaDB sur le groupe "serveur de bases de données".

### 🧐 Critères d'acceptation

- Ton travail contient deux fichiers : `inventory.yml` et `playbook.yml`.
- En personnalisant légèrement l'inventaire, le playbook est capable de fonctionner sur n'importe quel type d'environnement Linux, que la machine soit en local (machine virtuelle) ou à distance.
