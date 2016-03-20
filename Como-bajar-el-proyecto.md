#Como bajar el proyecto
  
Si ya tienen la maquina virtual con el eclipse, maven y git instalados tienen que:
* Abrir una consola y escribir    `git config --global user.email "your_email@example.com"  `
* En la misma consola escriben `git config --global user.name "Nombre"`  
* Abren eclipse y se fijan la carpeta que les da como workspace predeterminado. Despues entran a esa misma desde la consola (se cambia de direccion con cd Carpeta) y adentro escriben    `sudo git clone https://github.com/juanisierra/dds-k3001-2016-grupo-3.git`  con eso se bajaron el proyecto a la carpeta
* Ahora navegan hasta la carpeta que se les acaba de crear y despues entran a tp1, ahi adentro escriben `mvn eclipse:eclipse` y una vez que hacen eso, abren el eclipse, y ponen File -> Import -> Maven existing proyect o algo asi, despues de eso eligen tp1.
* Con eso deberian tener tp1 como proyecto del eclipse. Les deberia aparecer a la izquierda, si quieren para chequear que todo este bien le pueden hacer click derecho al nombre del proyecto, ir a maven -> update proyect. Va a hacer unas cosas locas y al final no deberia aparecerles ningun warning en la parte de abajo de eclipse.