[**ansible.builtin.reboot**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/reboot_module.html)

Redémarre les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.reboot -a "reboot_timeout=<secondes> msg=<message>"
```

où

- **reboot_timeout** représente le **temps d’attente avant de considérer que le redémarrage a échoué**
- **msg** est un **message** qui sera **envoyé aux utilisateurs connectés**

Exemple d’utilisation dans une commande ad hoc

```bash
ansible all -m ansible.builtin.reboot -a "reboot_timeout=300 msg='Redémarrage planifié'"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Redémarrer le serveur
  hosts: all
  tasks:
    - name: Redémarrer le système
      ansible.builtin.reboot:
        reboot_timeout: 300
        msg: "Redémarrage planifié"
```