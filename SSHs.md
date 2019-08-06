ssh-keygen -t rsa -f ~/.sshGC/id_rsa -C matizeitune

chmod 400 ~/.sshGC/id_rsa

En la instancia de GCloud agregar la pubkey que se creo

:~/.sshGC$ ssh matizeitune@IP_EXTERNA_INSTANCIA -i id_rsa