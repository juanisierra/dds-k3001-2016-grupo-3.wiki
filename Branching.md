#Branching

Para subir el tp al repo, vamos a crear distintas branches o ramas, la idea es que cada uno cree una y suba su tp asi tenemos los 5 tps en el repositorio, y cuando elijamos uno lo copiamos a la branch principal o master y ya queda listo.    

* Primero si estuvieron trabajando adentro de la carpeta del repositorio, copiense el tp que hicieron afuera y despues borren toda la carpeta y vuelvan a hacer el git clone con la direccion del repositorio como estaba explicado en la otra pagina de la wiki. Solo tienen que hacer el clone y despues importar el tp en eclipse.    

* Una vez que hacen eso tienen que crear una nueva rama, para eso van a la carpeta donde se clono el repo desde la consola y escriben  `git checkout -b suNombre` esto va a crear una nueva rama con su nombre y les va a apuntar su carpeta de git a esa rama, para saber en que rama estan con git status deberia decirles al principio en que rama estan.    

* Una vez que cambiaron a su rama, ya pueden empezar a mover su tp a esa rama, el problema es que sus clases tienen que estar en el paquete del tp, para eso pueden abrir los archivos .java a mano en  un editor de texto cualquiera de linux y donde dice package al principio de cada clase que crearon lo cambian por `package ar.edu.utn.dds.k3001.grupo3.macowins;` con esto van a poner todas sus clases en ese paquete. Cuando cambian eso las mueven a la carpeta del proyecto donde esta App.java, y App.java lo pueden borrar. Es posible que eclipse les de error al cambiar el paquete, si les pasa aprietan y ponen mover la clase al paquete, y asi se les soluciona, sino me preguntan.    

* Para  los tests, tambien cambian el package por lo mismo y se tienen que fijar al importar las clases, si es que tienen un import de sus clases del tp (no junit ni las de java) de poner el nuevo paquete para importarse. Las clases de test las ponen en la carpeta donde esta TestApp.java y ya que estan pueden borrar TestApp. java tambien.    

* Una vez que tienen todo el tp metido ahi, abren eclipse y en workspace eligen el que habian usado para bajar el tp al principio, seguramente sea la carpeta workspace adentro de su carpeta de usuario. Si al elegir esa les aparece el tp1 importado entonces es esa, para estar seguros corran los tests aver si todo les anda bien en el proyecto.

* Cuando ya hicieron eso, les falta subir la branch a github, primero agregan sus cambios a git haciendo `git add .` luego hacen el commit con mensaje `git commit -m "Mensaje del commit, lo que quieran poner"` y por ultimo lo suben haciendo `git push origin suNombreDeBranch` y deberia subirse, para ver si esta bien entran en github y se fijan en donde dice ramas, o branches, y deberia aparecer la suya con el codigo que subieron.