[**ansible.builtin.user**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html)

Gère les utilisateurs sur les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.user -a "name=<utilisateur> state=<état voulu> shell=<shell> groups=<groupes>"
```

où

- **name** représente le **nom d’utilisateur**
- **state** représente **l’état désiré** (present, absent, etc)
- **shell** pour spécifier le **shell par défaut** de l’utilisateur
- **group** pour spécifier le **groupe principal** de l’utilisateur
- **groups** pour spécifier des **groupes additionnels**
- **append** si yes/true, ajoute aux groupes, sinon remplace les groupes

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.user -a "name=johndoe state=present shell=/bin/bash groups=wheel,docker append=yes"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Gérer les utilisateurs
  hosts: all
  tasks:
    - name: Créer un l’utilisateur johndoe
      ansible.builtin.user:
        name: johndoe
        state: present
        shell: /bin/bash
        groups: users
        append: yes
```