[**ansible.builtin.apt**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html)

Gère les paquets sur les systèmes basés sur Debian.

```bash
ansible <groupe> -m ansible.builtin.apt -a "name=<nom du paquet> state=<absent|present|latest|…>"
```

où

- **name** représente le **nom du paquet à installer**
- **state** représente **l’état** (_absent_ pour supprimer, _present_ pour installer, etc)
- **update_cache** pour déterminer si la **cache de paquets** doit être **rafraîchie** avant de lancer l’installation
- **upgrade** pour mettre à jour le système (_yes/safe_, _full_, _dist_)

Exemple d’utilisation dans une commande ad hoc

```bash
ansible web -m ansible.builtin.apt -a "name=nginx state=present update_cache=yes"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Installer nginx
  hosts: web
  tasks:
    - name: Installer le paquet nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: yes
```