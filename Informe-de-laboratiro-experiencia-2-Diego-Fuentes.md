## Resumen 

En el presente reporte, se detalla la metodologia experimental de la experiencia N°2 del laboratorio de topicos, donde se explica la conexión de una placa de arduino y una protoboard, ademas de los codigos utilizados en la experiencia. Finalmente en la seccion de anexos, se reponden unas preguntas propuestas por el profesor.  
## Procedimiento experimental 
La experiencia de laboratorio comienza con una introducción de la experiencia por parte del profesor de laboratorio. 

La parte practica de la experiencia comienza conectando una placa de arduino a un computador portátil, en donde se da la configuración inicial a la placa y se selecciona la salida del pc. 

Luego de esto se conecta una protoboard a la placa de arduino, y en la protoboard se conecta un LED y una resistencia en el pin 13. El resultado de esto es comprobar el correcto funcionamiento del equipo, en este caso el LED se enciende y  apaga de manera constante. La configuración del montaje explicado se encuentra en la Imagen 1.

![imagen 1](https://scontent.fscl7-1.fna.fbcdn.net/v/t1.0-9/72545089_10219979337264931_8520003633838817280_o.jpg?_nc_cat=106&_nc_eui2=AeE_WolJkBpwxkxGeT7TLrjBLqwjbVLrFSXd_unoO3FQFFces1QeHAa11LQRAiMuPlgO1GZ58dMMCiBb5HAIJu4M-Ref8qBWdfEzqda26udySA&_nc_oc=AQlB7Zq95kyJAsTeIQgpfODPEEYFrL-OBL0M_Z4vNqKLOtz11naoC3hTB4zbSCxwM_g&_nc_ht=scontent.fscl7-1.fna&oh=951a4da17f38e0e2b9835ce5b412b030&oe=5E2CE207)
Imagen 1.

Luego de esto se programa en la placa arduino el código básico "Blink", este código crea un parpadeo en el LED donde se puede regular el tiempo donde el LED permanece prendido y apagado. El código del programa se puede encontrar en el siguiente link: 
[Codigo Blink](https://github.com/DiegoFuentes28/Informe-de-laboratorio-/commit/8e753cfa8c11e8b73fb4924ef274eca137c782e4)

Luego de esto al código se ingreso una función "For" en donde mediante un contador se puede variar el tiempo donde el led se enciende y se apaga de manera escalar, es decir se puede variar el tiempo con cada ciclo. En el caso del código creado el tiempo de desfase va aumentado de igual manera cuando el LED esta prendido o apagado. 

El codigo se encuentra en el siguiente link: 
[Codigo Blink For](https://github.com/DiegoFuentes28/Informe-de-laboratorio-/commit/9ca84cc7f339ce9c8e6cd6b17977ee42a007c3a0#diff-468bdcdbfc0f52d77d570465a8a843a2)



Finalmente se ingresa un potenciometro en la protoboard utilizando el mismo código en donde la función del dispositivo es variar la intensidad de la luminosidad del LED. El potenciometro es de accionamiento manual. La configuración de la conexión se encuentra a continuación. 

![Imagen 2](https://scontent.fscl7-1.fna.fbcdn.net/v/t1.0-9/72613958_10219989201991543_1170826046442831872_n.jpg?_nc_cat=103&_nc_eui2=AeHTxyv7TrlZL43UW_UMTFQAEoibtmVpxwPb4nEQU8d_uJ0CB6Dks1lKzaeoT0oxE5X5TMff9WefG5geUPR5o-4QG-vxCE04k44MUCYubkeAAQ&_nc_oc=AQlO8skGaW3f9hWlXriSWoNjb-apxEl52Wrwcu4_PpKCGAobVMkoM9oGq6zL67KZmWY&_nc_ht=scontent.fscl7-1.fna&oh=8450644cc129480c0280de3429d1543b&oe=5E2D0CD7)

Finalmente se muestran los circutos de potencia de las dos configuraciones realizadas:

![Circuito de potencia 1](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72755548_10220008450952755_4803619482591297536_n.jpg?_nc_cat=111&_nc_oc=AQlzh4n2HX3q1CIPq__7SIKtCEmJvZXEGI7JYhmETHIjJinD1z2mkhhawPyxXKugbk8&_nc_ht=scontent-scl2-1.xx&oh=50319933bb379edb84a51726e54db189&oe=5E2B5E17) 

Circuito de potencia 1.

![Circuito de potencia 2](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72701651_10220008451952780_158573306419609600_n.jpg?_nc_cat=107&_nc_oc=AQlApf429OHewYHBgxan1GLT5v3K9N-jpuksMjY1Uz74THhtgdVYoJDaMqEiB1XfAyg&_nc_ht=scontent-scl2-1.xx&oh=d89d06a3939d45704c1e29897872f0b1&oe=5E5F989C)

Circuito de potencia 2.
## Anexos 

¿Que es un led, como funciona?, ¿que es un diodo y cual es la potencia de funcionaiento?. 

Un led es un diodo semiconductor que, cuando recibe tensión, genera luz. Un diodo, a su vez, es una válvula de dos electrodos que permite el paso de la corriente eléctrica en un único sentido. La potencia donde un LED comienza a lucir es aproximadamente 2,5 volts. 


Velocidad del reloj del arduino y ¿como funciona el reloj de cuarzo?.


El sistema de reloj determina la velocidad de trabajo del microcontrolador. Con 16 MHZ se ejecuta una instrucción en 62,5 nanosegundos (1/16 Mhz), correspondiente a 1 ciclo de máquina. Los relojes a cuarzo inducen corriente a un mineral de cuarzo el cual vibra cada una cantidad de tiempo contante, creando asi la unidad temporal de los relojes. 




