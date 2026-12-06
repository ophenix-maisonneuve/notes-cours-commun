# Modules Ansible

## Définition

Un module Ansible est un **composant essentiel de l'architecture d'Ansible**, qui permet d'**exécuter des tâches** spécifiques sur des **hôtes distants**. Chaque module est une unité de **code autonome**, généralement écrite en Python, qui **encapsule une fonctionnalité** particulière, comme l'installation de logiciels, la gestion de fichiers, la configuration de services ou la collecte d'informations système. ​

Grâce à leur nature **modulaire**, les utilisateurs peuvent facilement réutiliser et partager des modules, ce qui favorise la **collaboration** et l'**efficacité** dans l'**automatisation des tâches**.​

En résumé, les modules Ansible sont des outils puissants qui permettent aux administrateurs système et aux développeurs de **gérer** et d'**automatiser** des serveurs de manière **cohérente** et **efficace**, tout en **réduisant le risque d'erreurs humaines**.​

## Utilisation

Un module Ansible est donc utilisé chaque fois qu'une tâche Ansible est lancée. Comme une tâche Ansible peut être lancée de manière spontanée (commande ad hoc) ou de manière plus structurée (faisant partie d'un playbook), les modules jouent un rôle central dans les deux cas de figure.

### Commandes ad hoc

Une **commande ad hoc** est toujours exécutée à l’aide d’un **module**. La syntaxe générale à utiliser est:​

```bash
ansible <Groupe|Hôte> [--inventory <Fichier d’inventaire>] [--module-name \ 	<Module>] [--args "<Option(s) du module>"] ​
```

où​

- `--module-name (-m)` indique le nom du module à utiliser​

- `--args (-a)` permet de fournir des options spécifiques au module (voir la page de documentation de chaque module pour les options acceptées)​

​
{: .highlight}
> Si le commutateur `--module-name (-m)` est omis, le module utilisé par défaut sera `ansible.builtin.command`

### Playbook​

Chaque tâche (task) d’un manuel de jeux (playbook) est exécutée à l’aide d’un module. La syntaxe YAML générale à utiliser est:​

```yaml
- name: <nom du playbook>​
  hosts: <hôtes ou groupes>​
  tasks:​
    - name: <nom de la tâche 1>​
      <module à utiliser pour la tâche 1>:​
        <nom de l’option>: <valeur de l’option>​
    - name: <nom de la tâche 2>​
      <module à utiliser pour la tâche 2>:​
      ...
```

