# Projeto Despertador-Calculadora

## Objetivo
O foco desse projeto foi desenvolver um despertador utilizando a plataforma Arduino, que trabalha em conjunto com um aplicativo Android [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=en), que envia os dados do celular para a porta serial do despertador.

## Requisitos do sistema
Para a realização deste projeto, foram necessários cumprir os seguintes pré-requisitos:
1. O projeto deve usar um display (7 segmentos, LCD texto, LCD gráfico), ***o qual é utilizado para mostrar mostrar a conta para que o despertador pare de tocar***;
2. O projeto deve controlar pelo menos um LED, ***utilizado para mostrar se já existe algum valor armazendo na memória EEPROM (algum horário para despertar)*** ;
3. O projeto deve fazer beep com um buzer ou um autofalante, ***o projeto fica apitando pelo buzzer quando der a hora de despertar***;
4. O projeto deve ter uma modalidade de entrada do tipo botão ou teclado, ***utilizamos a matriz de botões para que seja possível digitar o resultado da conta para desligar o despertador***;
5. O projeto deve se comunicar com algum dispositivo (protocolos USART, SPI, e/ou
I2C), ***será utilizado o módulo de tempo real, que utiliza o protocolo I2C***;
6. O projeto deve logar alguma variável de maneira permanente (EEPROM, MMC
Card), ***é armazedo na EEPROM o horário que o despertador deve ser ligado***;
7. O projeto deve permitir entradas via porta serial (computador controlando o
dispositivo), ***utilizamos o módulo de bluetooth para enviar para o dispositivo o horário a ser gravado na EEPROM e consequentemente, será o horário para despertar***.

## Funcionamento
Através do aplicativo Serial Bluetooth Terminal, envia-se o horário que o dispositivo deve despertar, via Bluetooth. Ao fazê-lo, um sinal será enviado para o Módulo Bluetooth do projeto, indicando o horário selecionado. Este horário será salvo na EEPROM do Arduino e, quando o horário selecionado for igual ao horário atual, indicado pelo Módulo RTC, o Módulo Buzzer  começará a emitir sons de alarme.

As mensagens para comunicação do dispositivo com o usuário serão exibidas no Display LCD, como a conta, o resultado, mensagem de erro e mensagem de acerto.

Para desligar o alerta do despertador, o usuário deverá responder à três contas corretamente, que será exibida no Display LCD. A conta é gerada randomicamente, utilizando o tempo real como semente. Pode ser uma soma ou multiplicação, com operandos que variam de 1 à 99. O usuário deve digitar o resultado das contas no Teclado Matricial e apertar, ou a tecla '*', ou '#', ou 'A', ou 'B' ou 'C', para confirmar o resultado.

## Materiais e Métodos
Para projetar o circuito serão utilizados os seguintes materiais:
- 1 Arduino Mega 2560
- 1 LCD 16x2
- 1 Módulo Buzzer
- 1 Módulo Bluetooth HC-06
- 1 Módulo RTC (Real Time Clock)
- 1 LED 5mm
- 1 Teclado Matricial
- 3 Resistores
- Vários Jumpers

O código do programa foi feito em C++, utilizando o Arduino IDE.

## Desenvolvimento

Nesta seção serão apresentados os métodos desenvolvidos para cada atividade do sistema.

No resultado final, os módulos estão intercalados, mas, para o melhor entendimento de cada funcionalidade dos módulos, aqui eles serão explicados separadamente. O sistema Despertador-Calculadora é composto pelos seguintes módulos: Bluetooth, Botões, Buzzer, EEPROM, LCD e RTC.

### Módulo Bluetooth
### Módulo Botões
### Módulo Buzzer
### Módulo EEPROM
### Módulo LCD

O módulo LCD é o responsável por exibir as informações ao usuário, como mensagens, as contas e o resultado digitado pelo mesmo. Ele é composto por 2 linhas e 16 colunas. Os pinos utilizados para o componente LCD são 12, 11, 28, 29, 30 e o 31.

Para manipularmos esse componente, utilizamos a variável lcd. Sua instanciação é feita através do construtor lcd(), devendo ser passado por parâmetro os pinos a serem utilizados pelo mesmo, como pode ser visto abaixo. Para tanto, faz-se necessário a importação da biblioteca LiquidCrystal.h.

    // Define os pinos que serão utilizados para ligação ao display
    LiquidCrystal lcd(12, 11, 28, 29, 30, 31);

Sua inicialização é feita no setup, atravéz da função begin(), que recebe o número de colunas e linhas.

    // Define o número de colunas e linhas do LCD
    lcd.begin(16, 2);

Outras funções da biblioteca LiquidCrystal que foram utilizadas para a implementação do Despertador-Calculadora foram: clear(), que limpa a tela LCD; setCursor(), que recebe a coluna e a linha onde o cursor deve ser posicionado para a escrita; e a função print(), que recebe uma string e imprime a mesma na tela LCD.

        // Limpa a tela
        lcd.clear();
        // Posiciona o cursor na coluna 3, linha 0;
        lcd.setCursor(3, 0);
        // Envia o texto entre aspas para o LCD
        lcd.print("FRANK É LEGAL");


### Módulo RTC

    #include <stdio.h>
