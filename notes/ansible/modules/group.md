[**ansible.builtin.group**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/group_module.html)

Gère les groupes sur les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.group -a "name=<groupe> state=<état voulu> gid=<id> system=<yes|no>"
```

où

- **name** représente le **nom du groupe**
- **state** représente **l’état désiré** (_present_, _absent_, etc.)
- **gid** pour spécifier **l’identifiant de groupe** (optionnel)
- **system** pour spécifier s’il s’agit d’un **groupe système**

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.group -a "name=developers state=present"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Gérer les groupes
  hosts: all
  tasks:
    - name: Créer un groupe pour les développeurs
      ansible.builtin.group:
        name: developers
        state: present
        gid: 1001
        system: no
```