[**ansible.builtin.command**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html)

Exécute une commande sur les hôtes gérés **sans** passer par un terminal (_shell_)

```bash
ansible <groupe> -m ansible.builtin.command -a "chdir=<répertoire> <commande>"
```

où

- **chdir** représente le **dossier dans lequel basculer** avant d’exécuter la commande

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.command -a "chdir=/tmp/ ls -la"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Exécuter des commandes
  hosts: all
  tasks:
    - name: Lister le contenu du répertoire /tmp
      ansible.builtin.command: ls -la
      args:
        chdir: /tmp
```

{: .highilight}
> **ansible.builtin.command** est le module par défaut. Lorsque le module est omis dans une commande ad hoc, les arguments passés avec `--args` seront passés au module `command` et traités comme une commande à exécuter.