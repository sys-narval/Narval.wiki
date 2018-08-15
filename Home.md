paso para trabajar sobre el git 

primero hacer pull en el branch que se esta trabajando
 git pull upstream <BranchSelect>


ver estatus este muestra en el branch que se encuentra, los cambios realizados
git status


agragar todos los cabios que se han echo 
  git add .

Realizar un commit en git 
  git commit -m "  "

Realizar push al git
 git push origen master 
la primera ves nos va a pedri que nos logemos con nuestra cuenta 

revertir cambios 
git stach
git revert <key del commit>
git push origin master

manejo en diferentes branch
git push origin <branch a usar 


_______________________________________________________________________________________________________________
instalacion Sails

se instala sails a nivel global del sistema
npm install sails -g

infirmacion de sails
sails -g

creacion de un nuevo proyecto 
sails new Narval
- se selecciona el tipo de proyecto vacio u web app