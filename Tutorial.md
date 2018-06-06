## Tutorial para reprogramar o firmware do ESP8266-12E
  
### 1. Obter o firmware
* Obtenha o firmware MicroPython através [desse link](http://micropython.org/download#esp8266), ou
* Baixe os binários do firmware AT ou MicroPython contidos na [pasta Firmware](https://github.com/lucaspwo/ESP/tree/master/Firmware) dentro deste repositório.  

_Recomendado:_
Em caso de utilizar MicroPython, instalar a [versão 1.8.7](http://micropython.org/resources/firmware/esp8266-20170108-v1.8.7.bin) (mais estável).


### 2. Apagar a memória flash
_Assumindo que o Python 2.7 está instalado_
* Instalar o pip (caso já não esteja incluído no pacote Python) através das instruções no site [https://pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/), ou executando `sudo apt-get install python-pip` no CLI
* Instalar o esptool:  
`pip install esptool`
* Apagar a memória do ESP:  
`esptool.py --port [PORTA] erase_flash`

_Dica 1:_ Dependendo da plataforma (Windows/Prompt ou Linux/Terminal), pode ser necessário **remover** a extensão `.py` para executar o esptool.

_Dica 2:_ Pode ser necessário reiniciar a placa em modo de gravação, segurando o botão FLASH enquanto reinicia com o botão RST ou manter o pino referente ao GPIO 0 em nível lógico baixo (GND), para iniciar o processo de escrita do firmware.
  
  
### 3. Instalar o novo firmware
`esptool.py --port [PORTA] --baud 460800 write_flash --flash_size=detect -fm dio 0 [FIRMWARE]`
  
  
### 4. Comunicar via serial
* No Ubuntu:  
`sudo apt-get install screen`  
`screen [PORTA] 115200`
* No Windows:  
Instalar o [MobaXterm](https://mobaxterm.mobatek.net/download-home-edition.html).


### 5. Adicionar as placas ESP no Arduino IDE
Inserir `http://arduino.esp8266.com/stable/package_esp8266com_index.json` em Arquivo > Preferências (ou `CTRL + ,`) no campo "URLs Adicionais para Gerenciadores de Placas".