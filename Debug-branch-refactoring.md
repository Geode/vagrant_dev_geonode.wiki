Installation via vagrant up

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

(Crée un super user)

Démarrer le serveur grâce au : paver start

Ceci démarre geoserver suivit de geonode.

CTRL+C pour stopper le serveur + paver stop

