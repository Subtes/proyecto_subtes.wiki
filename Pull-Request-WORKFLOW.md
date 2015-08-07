##Procedimiento para hacer el pull request:

periódicamente:
````
git fetch origin
git rebase origin/master
````
hacer todos los commits necesarios
````
git add XXX
git rm XXX
git add #agrega todo los cambios menos los rm 

git commit -m "mensaje"
````
[mas info GIT ADD](http://git-scm.com/docs/git-add)

[mas info GIT COMMIT](http://git-scm.com/docs/git-commit)

antes de pushear a master
````
git fetch origin
git rebase origin master
````

probablemente haya conflictos, para resolverlos:
````
#resolver los conflictos en el código.
#desde >>>HEAD hasta ===== es el código de master remoto.
#desde ==== hasta <<<<BRACH-NAME es el código de la rama a rebasear.

#agregar los cambios
git add .
#continuar rebaseando
git rebase --continue
````

si corresponde hacer SQUASH:
````
git log #git lg
# para chequear que todos los comits de la historia estan juntos
git rebase -i HEAD~X
# x es la cantidad +1 de commits realizados
````
[ver alias git lg aqui](https://coderwall.com/p/euwpig/a-better-git-log)

Abre en rebase interactivo en VIM 
[mas info de VIM aqui](http://www.emezeta.com/articulos/manual-para-aprender-a-utilizar-vim)
cambiar a modo inserción con i
cambiar pick por f a todos los commits de la historia menos el primero
salir del modo inserción con esc
escribir con :w
salir con :q
recién ahí squashea.

si corresponde cambiar mensaje del commit:
````
git commit --amend -m "New commit message"
#si es necesario cambiar el mensaje del 1º commit
````

pushear forzado:
````
$git push -f origin mm-DEVICE-Seta 
#-f es pq va forzado, al cambiar la historia con rebase eso es necesario
````

En github. ir a la rama recién pusheada, rebaseada. y hacer el pull request. etiquetar al resto de los usuarios para que hagan un CODE REVIEW. si todos aprueban el cambio, mergear.