[**ansible.builtin.dnf**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/dnf_module.html)

Gère les paquets sur les systèmes basés sur Red Hat.

```bash
ansible <groupe> -m ansible.builtin.dnf -a "name=<nom du paquet> state=<absent|present|…> update_cache=yes"
```

où

- **name** représente le **nom du paquet à installer (utiliser * pour tous)**
- **state** représente **l’état** (_absent_ pour supprimer, _present_ pour installer, etc.)
- **update_cache** pour déterminer si la **cache de paquets** doit être **rafraîchie** avant de lancer l’installation

Exemple d’utilisation dans une commande ad hoc

```bash
ansible web -m ansible.builtin.dnf -a "name=httpd state=present update_cache=yes"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Installer httpd (apache)
  hosts: web
  tasks:
    - name: Installer le paquet httpd
      ansible.builtin.dnf:
        name: httpd
        state: present
        update_cache: yes
```