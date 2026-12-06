[**ansible.builtin.setup**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/setup_module.html)

Collecte les informations sur les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.setup -a "filter=<filtre> gather_subset=<all|min|…>"
```

où

- **filter** représente un **filtre** à appliquer (ex.: _ansible_all_ipv4_addresses_)
- **gather_subset** indique un **sous-ensemble prédéfini** à récupérer (ex.: _min_ pour les faits minimaux, _all_ pour tous, etc.)

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.setup -a "gather_subset=min"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Collecte les informations système
  hosts: all
  tasks:
    - name: Collecte les informations sur le système
      ansible.builtin.setup:

    - name: Montre le système d’exploitation
      ansible.builtin.debug:
        var: ansible_os_family
```