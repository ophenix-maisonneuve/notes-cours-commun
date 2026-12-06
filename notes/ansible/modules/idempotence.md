# Idempotence

Lors du travail avec Ansible, il est toujours recommandé d'essayer de trouver le **module le plus spécifique** possible, car les modules plus génériques ne sont pas toujours **idempotents**. 

L'idempotence est le principe voulant que si on exécute une tâche une ou plusieurs fois, elle devrait toujours donner le même résultat, peu importe si l'environnement géré a changé ou non. ​

Les modules suivants sont les exemples les plus courants de modules qui ne sont **pas idempotents** :

- [ansible.builtin.command](./command.md)
- [ansible.builtin.shell](./shell.md)
- ansible.builtin.raw

Il est donc généralement recommandé d'utiliser ces modules en **dernier recours**, si aucun module **plus spécifique** pouvant accomplir la tâche n'a été trouvé. 