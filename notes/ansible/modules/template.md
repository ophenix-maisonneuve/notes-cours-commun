[**ansible.builtin.template**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html)

Génère des fichiers à partir de modèles Jinja2 en remplaçant les balises par les valeurs appropriées, puis copie les fichiers résultants sur les hôtes gérés.

```bash
ansible <groupe> -m ansible.builtin.template -a "src=<modèle source> dest=<fichier destination> mode=<permissions> backup=<true|false>"
```

où

- **src** représente le **chemin vers le modèle** Jinja2. Si seul le nom du modèle est fourni, Ansible cherchera par défaut dans le répertoire **./templates**
- **dest** représente le **chemin vers le fichier résultant** sur les **nœuds gérés**
- **mode** détermine les permissions sur les nœuds gérés (ex.: 0644 ou u+rwx)
- **backup** permet, si **true**, de créer une copie de sauvegarde sur l’hôte

Exemple d’utilisation dans une commande ad hoc

```bash
ansible web -m ansible.builtin.template -a "src=/tmp/index.html.j2 dest=/tmp/index.html mode=0644 backup=true"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Générer un fichier à partir d'un template
  hosts: web
  tasks:
    - name: Générer le fichier
      ansible.builtin.template:
        src: /tmp/index.html.j2
        dest: /tmp/index.html
        backup: true
        mode: '0644'
```