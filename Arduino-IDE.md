Arduino IDE
===========

Com o lançamento da versão 1.6.4 o Arduino IDE adicionar suporte a placas de terceiro pode
ser feita pelo `Gerenciador de placas`. Este tutorial vai guiar você por este processo e ao
final você terá suporte a programação e upload de firmware no seu Arduino IDE.


Download
--------

Você pode baixar a ultima versão do Arduino IDE [aqui](https://www.arduino.cc/en/Main/Software).
Para agilizar veja abaixo como fazer o download usando linha de comando direto para a pasta onde
vamos fazer a instalação.

Vamos eleger um local para colocar a IDE:

```
cd ~/.local
```
Para descobrir para qual plataforma devemos baixar usamos:

```
uname -i
```

Para `x86_x64` use:

```
wget http://downloads.arduino.cc/arduino-1.6.5-r5-linux64.tar.xz
```

Para `i686` use:

```
wget http://downloads.arduino.cc/arduino-1.6.5-r5-linux32.tar.xz
```

Permissão
---------

usermod -a -G <grupo> <seu_usuario>