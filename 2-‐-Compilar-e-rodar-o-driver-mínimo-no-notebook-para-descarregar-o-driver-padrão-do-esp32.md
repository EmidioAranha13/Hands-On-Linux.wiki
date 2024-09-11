1) Encontre o que falta no probe.c para ele compilar.

R = 
 - Corrigir o nome do modulo no Makefile
 - Corrigir as variáveis não declaradas de idVendor e idProduct
 - Compilar com make.

2) Objetivo Final

Conseguir que a mensagem "SmartLamp: Dispositivo conectado ...\n" apareca no dmesg no momento que o dispositivo é inserido na porta usb, indicando que o driver foi carregado naquele momento.

![image](https://github.com/user-attachments/assets/ca8ea1f7-5de4-4056-8240-8c5924910f91)


3) Descreva quais comandos de terminal você usou para descarregar o driver padrão do esp32:

R = Em ordem:

 - `make` -> Debugar o erro de compilação -> `make`
 - `sudo insmod probe.ko` -> Instalar o módulo 
 - `sudo dmesg` -> Verificar mensagem

4) Descreva brevemente quais comandos de terminal foram necessários para encontrar os ids do smartlamp:

R = `usb-devices`

Em seguida, verificar o nome do USB e separá-lo dos devices referentes ao Linux -> obter os valores Vendor=*** ProdID=*** obtidos do output do comando.

5) Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, idéias, sugestões ou qualquer coisa que contribuiu para a realização da task)

 - João Pedro Abensur Amoedo: Debugou o output do comando make, escreveu do código e manuseou os comandos no terminal, obteve os valores de Vendor e Product ID, instalação e verificação das mensagens do módulo utilizando insmod e dmesg.
 - Luiz Eduardo: Colaboração com ideias para debugar e obtenção dos valores Vendor e Product ID do esp32.