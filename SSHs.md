Si quiero tener la key en algun lugar aparte por las dudas:
ssh-keygen -t rsa -f ~/.sshGC/id_rsa -C matizeitune

ACLARACIÓN: tener cuidado si en ese directorio ya tenes un id_rsa por que te lo va a sobreescribir , ponerle otro nombre a ese archivo en ese caso

Si tengo la key en el lugar por default:
ssh-keygen -t rsa -f ~/.ssh/id_rsa -C matizeitune

chmod 400 ~/.sshGC/id_rsa

En la instancia de GCloud agregar la pubkey que se creo

:~/.sshGC$ ssh matizeitune@IP_EXTERNA_INSTANCIA -i id_rsa

ACLARACION: si pusimos la carpeta por default de ssh no hay que poner ese -i