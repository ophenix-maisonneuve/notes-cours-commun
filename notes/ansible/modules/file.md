[**ansible.builtin.file**​](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html)

Gère les fichiers et les répertoires sur les hôtes gérés.​

```bash
ansible <groupe> -m ansible.builtin.file -a "path=<chemin> state=<état désiré> mode=<permissions>"​
```

où​

- **path** représente le chemin vers le fichier ou le répertoire sur les nœuds gérés​
- **state** représente l’état désiré sur les nœuds gérés (absent, directory, file, touch, etc)​
- **mode** détermine les permissions sur les nœuds gérés (ex.: 0644 ou u=rw,g=r,o=r) ​

​Exemple d’utilisation dans une commande ad hoc​

```bash
ansible all -m ansible.builtin.file -a "path=/tmp/monrepertoire state=directory mode=0755"​
```

Exemple d'utilisation dans un manuel de jeux (*playbook*)

```yaml
- name: Gérer les fichiers et répertoires​
  hosts: all​
  tasks:​
    - name: Créer un répertoire​
      ansible.builtin.file:​
        path: /tmp/monrepertoire​
        state: directory​
        mode: '0755'​
```