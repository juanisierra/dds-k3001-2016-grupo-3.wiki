#Como bajar el proyecto
  
Si ya tienen la maquina virtual con el eclipse, maven y git instalados tienen que:
* Abrir una consola y escribir    `git config --global user.email "your_email@example.com"  `
* En la misma consola escriben `git config --global user.name "Nombre"`  
* Abren eclipse y se fijan la carpeta que les da como workspace predeterminado. Despues entran a esa misma desde la consola (se cambia de direccion con cd Carpeta) y adentro escriben    `sudo git clone https://github.com/juanisierra/dds-k3001-2016-grupo-3.git`  con eso se bajaron el proyecto a la carpeta
* Por las dudas hagan click derecho en la carpeta que se les acaba de crear, van a propiedades, permisos y los de escitura se los dan a todos.    
* Abren el eclipse, y ponen File -> Import -> Maven existing proyect o algo asi, despues de eso eligen tp1, Ahora navegan hasta la carpeta dds-k3001-2016-grupo-3 y despues entran a tp1, ahi adentro escriben `mvn eclipse:eclipse`.    
* Ahora tienen que cargar el jdk 1.8 en eclipse asi que lo abren, van a WIndow->Preferences, a la izquierda eligen java, Installed JRes, y ponen donde dice search, ahora vuelven para atras las carpetas hasta que no puedan mas, y ahi entrarn a usr, despues a lib y a jvm, ahi le dan a ok y cuando les carguen las otas jdk eligen la que dice jdk1.8.0_73
* Con eso deberian tener tp1 como proyecto del eclipse. Les deberia aparecer a la izquierda, si quieren para chequear que todo este bien le pueden hacer click derecho al nombre del proyecto, ir a maven -> update proyect. Va a hacer unas cosas locas y al final no deberia aparecerles ningun warning en la parte de abajo de eclipse.    
* Por ultimo para probar que les funcione todo bien, entran desde la consola a la carpeta tp1 y ahi adentro ejecutan `mvn test` les deberia bajar unas cosas y despues aparecerles TEST y si dice que ninguno falla estan bien.