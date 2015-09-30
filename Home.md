# ArduKobuki - Kobuki controled by voice commands

## Summary
The project consists in the implementation of hardware and software that lets you control the Turtlebot robot navigation by simple voice commands such as "forward", "turn right", "stop", etc.
The robot is controlled by an Arduino, which receives voice commands from an Android client, via Bluetooth.

## What's done
  - Levantamento de requisitos e design da arquitetura do sistema
  - Controlar o robô Turtlebot via Arduino (ver secção Recursos)
  - Implementação de cliente móvel com comunicação Android <-> Arduino via Bluetooth
  - Adição de reconhecimento de voz à App 
  - Adição de envio de comandos para o Arduino
  - Desenvolvimento da biblioteca Arduino para controlar o robô com base nos comandos recebidos

## Used tech
  * Kobuki Turtlebot
  * Arduino + HC06 bluetooth module + breadboard
  * Wires/clabes
  * Smartphone/tablet

## Architecture Diagrams
Solution architecture:

{{:proj1415_3:arch.png?500|}}



Block diagram:

{{:proj1415_3:diagrama_de_blocos.png?500|}}

## Memória do projeto 


Project paper: 

[[http://www.slideshare.net/batistaluisfilipe/voice-interface-for-robot-instruction|Voice Interface for Robot Instructions]]

Video demo: 

[[https://www.youtube.com/watch?v=MuiPCSegu9s|Kobuki controlled by voice commands]]
## Recursos
[[http://ge.tt/api/1/files/556RAOL2/0/blob?download|Download do cliente Android]]

Libs used:

[Pocket Sphinx, for speech recognition](http://cmusphinx.sourceforge.net)
[[(http://cmusphinx.sourceforge.net)|Pocket Sphinx, para reconhecimento de voz]]

[[http://amarino-toolkit.net|Amarino, para comunicação bluetooth]]

Arduino - Kobuki connection:

![Arduino - Kobuki connection](http://i.imgur.com/SjBTjUf.jpg?4)

## Related projects
[Arduino and Android Voice control Robot](http://learnhowtomakerobot.blogspot.in/2014/11/arduino-and-android-voice-control-robot.html)