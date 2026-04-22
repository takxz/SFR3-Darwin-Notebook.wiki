# La CI/CD est en place !

## Ca va faciliter nos tests et déploiements.

### Pour déployer une version : 
* Poser un tag sur le commit / branche voulue : Release -> New Release -> Tag -> New Tag
* Proposition de Tag : vX.Y.Z où X correspond à un changement majeur, Y pour un ajout de fonctionnalité, Z pour un patch ou bug fix (https://semver.org/)
* L'avantage de ce système : poser un tag immuable sur le commit voulu et être sur de ce qu'on déploie. 
* Ensuite, aller dans Github Actions -> Manual Deployment -> Run Workflow -> Placer le tag précédemment posé
* Lancer le Workflow
* Pour les déploiements "test", ajouter -SNAPSHOT au tag, pour un déploiement de recette -RC (Release Candidate)
* Si la recette est validée, taguer le même commit sans le RC

L'avantage : si une version plante le serveur, on rollback à une version connue et validée pour ne pas impacter les autres 


