Installation via vagrant up


!!! Le vagrant vas modifier le fichier wsgi.py de geonode, regarder pour une autre méthode (ou placer dans un autre dossier) !!!

Ce connecter au serveur grâce a vagrant ssh

Tester l'adresse localhost:1780

Si le site répond, désactiver apache2 et tomcat7. (sudo service apache2 stop  /  sudo service tomcat7 stop)

Passer en venv.

     sudo su
     export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python
     export WORKON_HOME=/home/.venvs
     source /usr/local/bin/virtualenvwrapper.sh
     export PIP_DOWNLOAD_CACHE=$HOME/.pip-downloads
     workon geonode

Ce déplacer dans /var/www/geonode

Crée une nouvelle branch de test. (git checkout -b 'branch_name')

Crée un super user python manage.py createsuperuser

-----------------------------------------------------

### Version 1 : (ne fonctionne pas correctement)

Démarrer le serveur grâce au : paver start

(le site devrais être accessible sur localhost:1780) 


### Version 2 : 

Démarre geoserver : paver start_geoserver

Démarrer geonode : python manage.py runserver 0.0.0.0:8000

Le site est accessible sur localhost:1708

-----------------------------------------------------

Ceci démarré geoserver suivit de geonode.

CTRL+C pour stopper le serveur + paver stop

Pour modifier le code en directe démarrer un autre terminal en utilisant la méthode plus haut.
(Ce remettre en venv également sur ce nouveau terminal)