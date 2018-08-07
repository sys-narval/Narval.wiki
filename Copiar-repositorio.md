# Creación copia de repositorio 
## Copia del repositorio
Primero se crea un directorio donde almacenar el proyecto, después de esto abrimos la ubicación y la terminal de Git en este lugar y realizamos el siguiente comando.

```bash
git clone https://github.com/<UserName>/Narval.git
```
Movemos branch master 
```bash
cd Narval/
```
Declaramos el repositorio padre 
```bash
 git remote add upstream https://github.com/sys-narval/Narval.git
```
Crear ssh key de cada uno de User
```bash
 ssh-keygen.exe -b 4096 -t rsa -N <Password> -C "<UserMail>"
```
inicia ssh key
```bash 
$ eval $(ssh-agent -s)
```
A continuación se agrega la key a git
```bash
ssh-add.exe <Direccion del archivo de la key>.ssh/id_rsa
```


