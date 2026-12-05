# elk-free
elk


##### CREATION DU ROLE FILEBEAT
ansible-galaxy role init roles/filebeat

#### VERIFICATION DE LA PRESENCE DE FILEBEAT SUR LA MACHINE 
ansible filebeat -m command -a "filebeat version"