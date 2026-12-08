# 🌡️ Projeto 1 - IoT com Arduino: Controle de Temperatura

Projeto de Internet das Coisas que lê a temperatura com um sensor analógico e aciona LED, motor e buzzer conforme a faixa de temperatura.

![Esquema do projeto](Projeto_IOT_Arduino_Temperatura.png)

## ⚙️ Como funciona

O sensor de temperatura é lido no pino analógico A0. A tensão lida é convertida para graus Celsius e o valor também é enviado ao monitor serial (9600 baud).

| Temperatura | LED (pino 8) | Motor (pino 7) | Buzzer (pino 12) |
|---|---|---|---|
| Abaixo de 30 °C | Desligado | Desligado | Desligado |
| De 30 °C a 50 °C | Desligado | Ligado | Desligado |
| Acima de 50 °C | Ligado | Ligado | Ligado |

## 🧰 Componentes

- Placa Arduino
- Sensor de temperatura analógico (pino A0)
- LED, motor e buzzer

## 📁 Arquivos

- Projeto_IOT_Arduino_Temperatura.ino: código do Arduino (C++)
- Projeto_IOT_Arduino_Temperatura.png: esquema de montagem

## ▶️ Como usar

1. Monte o circuito conforme a imagem.
2. Abra o arquivo .ino na Arduino IDE.
3. Envie o código para a placa.
4. Abra o Monitor Serial a 9600 baud para acompanhar a temperatura.

## 👤 Autor

Prof. Miguelleme - [GitHub](https://github.com/ProfMiguelleme)
