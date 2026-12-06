[**ansible.builtin.lineinfile**](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/lineinfile_module.html)

Permet d’ajouter, de supprimer ou de modifier des lignes dans un fichier existant.

```bash
ansible <groupe> -m ansible.builtin.lineinfile -a "path=<fichier à modifier> line=<nouvelle ligne> state=<present|absent> backup=<true|false>"
```

où

- **path** représente le **chemin vers le fichier à modifier**
- **line** représente la nouvelle ligne (ajoutée ou modifiée)
- **insertbefore** indique avant quelle ligne insérer la nouvelle ligne
- **insertafter** indique après quelle ligne insérer la nouvelle ligne
- **regexp** est uilisé dans les cas de modification ou de suppression et permet d’identifier la ligne (ou la portion de ligne) à modifier/supprimer

Exemple d’utilisation dans une commande ad hoc

```bash
ansible web -m ansible.builtin.lineinfile -a "path=/tmp/index.html line='<p>Nouveau msg</p>' insertafter='<h1>Titre</h1>'"
```

Exemple d'utilisation dans un manuel de jeux (_playbook_)

```yaml
- name: Ajouter une ligne à un fichier
  hosts: web
  tasks:
    - name: Ajouter la ligne
      ansible.builtin.lineinfile:
        path: /tmp/index.html
        line: '<p>Nouveau msg</p>'
        insertafter: '<h1>Titre</h1>'
        state: present
```