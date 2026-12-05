# elk-free
elk




##### CREATION DU ROLE FILEBEAT
ansible-galaxy role init roles/filebeat

#### VERIFICATION DE LA PRESENCE DE FILEBEAT SUR LA MACHINE 
ansible filebeat -m command -a "filebeat version"

#### CREATION DU ROLE LOGSTASH
ansible-galaxy role init roles/logstash

### VERIFICATION DE LA PRESENCE DE LOGSTASH
ansible logstash -m command -a "/usr/share/logstash/bin/logstash --version"

### LANCEMENT DU SCRIPT ANSIBLE
Vous devez être dans le dossier ansible pour lancer la commande directement
