~~NOTOC~~

====== Projeto 3 - Robô Controlado por Voz ======

===== Objetivo =====
O projeto consiste na implementação de hardware e software que permite controlar a navegação do robô Turtlebot por comandos de voz simples, tais como "em frente", "virar à direita", "parar", etc.
O robô é controlado por um Arduino, o qual recebe comandos de voz de um cliente Android, via Bluetooth.

===== Tarefas realizadas =====
  - Levantamento de requisitos e design da arquitetura do sistema
  - Controlar o robô Turtlebot via Arduino (ver secção Recursos)
  - Implementação de cliente móvel com comunicação Android <-> Arduino via Bluetooth
  - Adição de reconhecimento de voz à App 
  - Adição de envio de comandos para o Arduino
  - Desenvolvimento da biblioteca Arduino para controlar o robô com base nos comandos recebidos

===== Equipamento utilizado =====
  * Kobuki Turtlebot
  * Arduino + módulo bluetooth HC06 + componentes + bboard
  * Cablagem
  * Smartphone/tablet

===== Diagramas de Arquitetura =====
Arquitetura da solução:

{{:proj1415_3:arch.png?500|}}



Diagrama de blocos:

{{:proj1415_3:diagrama_de_blocos.png?500|}}

===== Memória do projeto =====


Artigo do projeto: 

[[http://www.slideshare.net/batistaluisfilipe/voice-interface-for-robot-instruction|Voice Interface for Robot Instructions]]

Vídeo de demostração do projeto: 

[[https://www.youtube.com/watch?v=MuiPCSegu9s|Kobuki controlled by voice commands]]
===== Recursos =====
[[http://ge.tt/api/1/files/556RAOL2/0/blob?download|Download do cliente Android]]

Repositório do projeto:

[[https://github.com/lfbatista/ArduKobuki|GitHub: ArduKobuki]]

Bibliotecas usadas:

[[http://cmusphinx.sourceforge.net|Pocket Sphinx, para reconhecimento de voz]]

[[http://amarino-toolkit.net|Amarino, para comunicação bluetooth]]

Ligação Arduino - Kobuki:

{{http://i.imgur.com/SjBTjUf.jpg?455}}

===== Projetos Relacionados =====
[[http://learnhowtomakerobot.blogspot.in/2014/11/arduino-and-android-voice-control-robot.html|Arduino and Android Voice control Robot]]