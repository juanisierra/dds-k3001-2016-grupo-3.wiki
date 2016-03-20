#Instalar el resto de las cosas

* Para instalar java abren una consola (Ctrl + alt + t) y escriben estas lineas, una por una y le van dando enter:    
    `sudo add-apt-repository ppa:webupd8team/java`    
    `sudo apt-get update`       
    `sudo apt-get install oracle-java8-installer`    
    `sudo update-java-alternatives -s java-8-oracle`     
* Si lo lograron, al escribir `java -version` deberia mostrarles la version que tienen.
* El eclipse se lo bajan de [acá](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/2/eclipse-java-mars-2-linux-gtk.tar.gz&mirror_id=1) y una vez que lo tienen lo descomprimen en cualquier carpeta y ya lo tienen instalado.    

* Les falta bajarse el maven, que lo hacen en una consola escribiendo    
`sudo apt-get mvn`    
y lo prueban poniendo `mvn -v` si les da la version de java y noseque esta bien.    
* Lo ultimo para instalar es git, lo bajan poniendo `sudo apt-get install git`    

* Despues de todo eso fijense [esta pagina](http://uqbar-wiki.org/index.php?title=Configuraciones_generales_para_cualquier_Eclipse) que les dice las configuraciones basicas para eclipse, si no les aparece alguna no hay drama, es porque todavia no instalaron eso. 
* Ultima cosa, van a una consola y escriben `sudo update-alternatives --config java` y les va a dar una lista de cosas, fijense el numero de la que dice jdk1.8 y varias cosas mas, escriban ese numero y denle enter.    

Si llegaron hasta aca y les anda todo maasomenos tienen todo lo que necesitan por lo menos para empezar el tp, fijense donde puse como bajar el tp para bajarselo.