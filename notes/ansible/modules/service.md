[**ansible.builtin.service**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/service_module.html)

Gère les services sur les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.service -a "name=<nom du service> state=<started|stopped|…> enabled=yes"
```

où

- **name** représente le **nom du service**
- **state** représente **l’état désiré** (_started_ pour démarrer, _stopped_ pour arrêter, etc.)
- **enabled** pour indiquer si le service doit être **activé au démarrage**

Exemple d’utilisation dans une commande ad hoc

```bash
ansible web -m ansible.builtin.service -a "name=nginx state=started enabled=yes"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Gérer les services
  hosts: web
  tasks:
    - name: Démarrer le service nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
```