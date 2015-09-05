Arduino IDE addon
=================

Com o lançamento da versão 1.6.4 o Arduino IDE adicionar suporte a placas de terceiro pode
ser feita pelo `Gerenciador de placas`. Este tutorial vai guiar você por este processo e ao
final você terá suporte a programação e upload de firmware no seu Arduino IDE.

Se você ainda não tem a versão mais nova [instale aqui](Arduino-IDE).

Arduino IDE
-----------

Abra a IDE do Arduino, abra a janela de preferencias (Arquivo > Preferências).

Adicione a seguinte linha:

```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```

No campo `Additional Boards Manager URLs:` como na imagem abaixo.

![preferencias](https://raw.githubusercontent.com/Garagem-Hacker/senseiot/master/images/preferencias.png)

Agora abra a janela de Gerenciamento de placas (Tools > Boards > Boards Manager).

Procure por `esp` e pressione `Instalar` como na figura abaixo:

![manager](https://raw.githubusercontent.com/Garagem-Hacker/senseiot/master/images/manager.png)

[Baseado em installing-the-esp8266-arduino-addon](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/installing-the-esp8266-arduino-addon).

Licenciado com: [Creative Commons CC BY-NC-SA 3.0](http://creativecommons.org/licenses/by-nc-sa/3.0/)