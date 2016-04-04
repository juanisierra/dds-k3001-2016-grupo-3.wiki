# GIT básico

Staging index: 	Es una carpeta especial donde se guardan los archivos que estan listos para ser
		subidos al repositorio.

"texto" se deben incluir las comillas.
<texto> solo se debe introducir el texto.

Si hay un: || al final de una linea, significa que todas las lineas con la misma señal, son equivalentes.

Rama (o branch) = en git podemos tener distintas "versiones" de nuestro programa, cada una de estas lineas 
		  independientes de programacion se llama branch o rama.

------------------------------------------------

Configurar tu usario

	git config --global user.name "tu nombre"
	git config --global user.email "tu mail"


Crear un repositorio

	git init (Es mas recomendable crearlo on-line y bajarlo con git clone)


Bajar un repositorio existente

	git clone <direccion del repositorio> (Web o en tu pc)


Subir un cambio

	git add <nombre del archivo> || 	       -> Agrega el archivo al staging index
	git add .                    ||                -> Agrega TODO al staging index
	git commit -m "mensaje explicando los cambios" -> Confirma y prepara los cambios
	git push -> Lo sube la repositorio remoto


Bajar los cambios

	git pull -> Agarra todos los datos del repositorio global y los escribe en nuestro repositorio local 

Conocer el status de tu git (Si estas actualizado, en que branch estas, el estado del staging index)

	git status


Pisar lo que sea que modificaste y escribir lo que esta en el repositorio (Usar con cuidado)

	git fetch origin               -> Baja lo que esta en el repositorio al staging index
	git reset --hard origin/master -> Pisa todo lo que exista con lo que se bajo previamente


Borrar un archivo del repositorio

Borrar un archivo del repositorio

	git rm <archivo a eliminar>    || -> Se elimina de tu repositorio local, y pone en el staging index que se borre del repositorio remoto
	git rm -r <carpeta a eliminar> || -> Elimina la carpeta y todos los archivos que contenga
	git commit -m "msj"
	git push                          -> Se elimino del repositorio


Borrar archivo del staging index

	git reset HEAD <nombre del archivo>	


Deshacer los cambios a un archivo y volverlo a como estaba en el ultimo commit

	git checkout -- <nombre del archivo>


Ver el historial de commits

	git log           		|| (Presionar 'Q' para dejar de ver commits) 				
	git log --oneline 		||								
	git log --oneline --decorate	|| (Este te da mas info de una manera bastante comoda)


Crear una rama

	git branch <nombre de la rama nueva> 	  ||   -> Aca seguis en la rama que estabas antes
	git checkout -b <nombre de la rama nueva> ||   -> Aca te deja parado en la rama nueva
	git push origin <nombre de la rama nueva>      -> aca subimos la rama al repositorio remoto


Cambiar a otra rama

	git checkout <rama a utilizar>


Ver las ramas existentes

	git branch    ||  -> Aca solo ves las locales
	git barnch -a ||  -> Aca ves tambien las remotas


Borrar una rama

	git branch -d <rama a borrar> ||
	git branch -D <rama a borrar> || -> Si no se pudo borrar con el comando anterior este la borra si o si
	git push origin :<rama a borrar> -> Ahi la borramos del repositorio remoto


Fusionar (mergear) dos ramas (se debe estar posicionado en la rama que va a quedar la union)

	git merge <rama a unir con la actual>
	git status                                      -> Vemos si en algun archivo hay algun problema
	(Vamos al archivo problematico, si existe, y vamos a encontrar señales en 
	las areas conflictivas, elegimos que dejar y borramos las señales)
	git add <nombre del archivo problematico>       -> Solo si lo hubo
	git diff <rama en la que estas> <rama objetivo> -> Sirve para asegurarse que todo quedo bien, es opcional
	git commit -m "mensaje sobre el la union de las ramas"
	git push


Regresar a un commit anterior (Podemos crear una rama a partir de dicho commit)

	git log --oneline                       -> Nos aparecen los codigos de los commits
	git checkout <codigo de commit a revisar>
	git checkout <rama en la que estabamos> -> Regresamos a la normalidad


Ponerle un tag a un commit (Si un commit es imporante, cambiamos su codigo por un nombre mas facil de recordar ej: v2.0)

	git tag <nombre nuevo> <codigo de comit a cambiar>


Ver los tags que se han creado

	git tag

------------------------------------------------
NOTA:	
En lugar de hacer: 

	git add .
	git commit -m "msj"  

se puede usar el comando:

	git add -a -m "msj"

que hace todo en uno, si uno agrega un archivo previamente inexistente, no va a entrar al commit,
si en cambio, se modifico un archivo previamente existente, si entra.
