[**ansible.builtin.copy**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html)

Copie des fichiers vers les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.copy -a "src=<fichier source> dest=<fichier destination> mode=<permissions>"
```

où

- **src** représente le **chemin vers le fichier** à copier. Si seul le nom du fichier est fourni, Ansible cherchera par défaut dans le répertoire **./files**
- **dest** représente le **chemin vers le fichier** sur les **nœuds gérés**
- **mode** détermine les permissions sur les nœuds gérés (ex.: 0644 ou u+rwx)

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.copy -a "src=/tmp/file.txt dest=/tmp/file.txt mode=0644"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Copier un fichier
  hosts: all
  tasks:
    - name: Copier le fichier de configuration
      ansible.builtin.copy:
        src: /tmp/file.txt
        dest: /etc/file.txt
        mode: '0644'
```