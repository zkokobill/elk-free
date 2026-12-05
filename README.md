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

### CREATION DU ROLE kibana
ansible-galaxy role init roles/kibana

### VERIFICATION DE L'INSTALLATION DE KIBANA
ansible kibana -m command -a "dpkg -l kibana"

### CREATION DU ROLE elasticsearch
ansible-galaxy role init roles/elasticsearch

### CREATION DU ROLE KAFKA
ansible-galaxy role init roles/kafka

### VERIFICATION DE L'INSTALLATION DE KAFKA
ansible kibana -m command -a "dpkg -l kibana"

### LANCEMENT DU SCRIPT ANSIBLE
Vous devez être dans le dossier ansible pour lancer la commande directement
ansible-playbook site.yml
