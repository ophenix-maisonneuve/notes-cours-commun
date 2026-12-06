[**ansible.builtin.shell**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/shell_module.html)

Exécute une commande sur les hôtes gérés **à l'aide** d'un terminal (_shell_)

```bash
ansible <groupe> -m ansible.builtin.shell -a "chdir=<répertoire> <commande>"
```

où

- **chdir** représente le **dossier dans lequel basculer** avant d’exécuter la commande

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.shell -a "chdir=/tmp/ echo 'Bonjour le monde' > bonjour.txt"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Exécuter des commandes sur un terminal
  hosts: all
  tasks:
    - name: Créer un fichier avec un message dans /tmp
      ansible.builtin.shell: echo 'Hello, World!' > /tmp/hello.txt
      args:
        chdir: /tmp
```
