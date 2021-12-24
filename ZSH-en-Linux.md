# Instalando y configurando ZSH y OH-MY-ZSH en Linux.


ZSH es otra shell como Bash pero tiene funciones de usabilidad mas avanzadas que Bash y que algunos otros shells no tienen. 

Podemos hacer una integracion con el sistema de control de versiones de Git usando complementos, lo cual es una excelente y potente herramienta para los desarrolladores de software.

ZSH es mucho más personalizable que Bash y tiene una gran compatibilidad con temas y complementos lo que nos permite llegar a un nivel de personalización muy avanzado.

## Instalando ZSH Shell.

ZSH está disponible en los repositorios de paquetes de Linux. Debemos primero actualizar el repositorio del sistema operativo con el siguiente comando. Copialo, pegalo en tu terminal y aprieta la tecla enter:


`sudo apt-get update`


![Update os](https://github.com/Mow3d/imageassets/blob/main/zsh_1.png)


Una vez actualizado, vamos a instalar ZSH con el siguiente comando:

`sudo apt-get install zsh`

![Install ZSH](https://github.com/Mow3d/imageassets/blob/main/zsh_2.png)

Ahora debes presionar la tecla **y**, despues presiona la tecla **enter**.

![](https://github.com/Mow3d/imageassets/blob/main/zsh_3.png)

Y eso ha sido todo, ya ZSH debe jaber quedado instalado. Para comprobar vamos a correr el siguiente comando en la consola, esto deberia mostrarnos la version de ZSH instalada>

`zsh --version`

![ZSH Version](https://github.com/Mow3d/imageassets/blob/main/zsh_5.png)

Al presionar enter deberiamos ver este resultado.

![ZSH version](https://github.com/Mow3d/imageassets/blob/main/zsh_6.png)

## Estableciendo ZSH como el Shell por defecto.

Ahora vamos a dejar a ZSH como nuestra shell por defecto, asi al abrir nuestra consola va a iniciar directamente con ZSH. Para eso ejecutamos el siguiente comando.

`whereis zsh`

![](https://github.com/Mow3d/imageassets/blob/main/zsh_7.png)

Al ejecutar el comando deberiamos tener un resultado como muestra la imagen abajo, donde vemos al inicio de la linea que muestra la siguiente ruta --> zsh: /usr/bin/zsh

![](https://github.com/Mow3d/imageassets/blob/main/zsh_8.png)


Ahora para establecer ZSH como la shell por defecto vamos a ejecutar el siguiente comando

`sudo usermod -s /usr/bin/zsh $(whoami)`

![](https://github.com/Mow3d/imageassets/blob/main/zsh_10.png)

Ahora vamos a reiniciar nuestro computador. Puedes hacerlo desde el boton de Restart o Reiniciar en el menu o ejecutar el siguiente comando en consola.

`sudo reboot`