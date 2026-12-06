[**ansible.builtin.ping**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/ping_module.html)

Vérifie la connectivité avec l'hôte distant, un peu comme un ping réseau (mais il ne s'agit pas ici d'un véritable ICMP ping)

```bash
ansible <groupe> -m ansible.builtin.ping
```

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.ping
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Tester la connectivité avec chaque hôte
  hosts: all
  tasks:
    - name: Ping sur les hôtes
      ansible.builtin.ping:
```