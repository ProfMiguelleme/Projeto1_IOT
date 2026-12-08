<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,100:00C2A8&height=150&section=header&text=IoT%20com%20Arduino&fontSize=36&fontColor=ffffff&fontAlignY=42" alt="IoT com Arduino" width="100%">
</p>

<p align="center">Controle de temperatura: o Arduino lê um sensor analógico e aciona LED, motor e buzzer conforme a faixa de temperatura.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/IoT-0A66C2?style=for-the-badge" alt="IoT">
</p>

![Esquema do projeto](Projeto_IOT_Arduino_Temperatura.png)

## ⚙️ Como funciona

O sensor de temperatura é lido no pino analógico A0. A tensão lida é convertida para graus Celsius e o valor também é enviado ao monitor serial (9600 baud).

| Temperatura | LED (pino 8) | Motor (pino 7) | Buzzer (pino 12) |
|---|---|---|---|
| Abaixo de 30 °C | Desligado | Desligado | Desligado |
| De 30 °C a 50 °C | Desligado | Ligado | Desligado |
| Acima de 50 °C | Ligado | Ligado | Ligado |

## 🧰 Componentes

- 🔌 Placa Arduino
- 🌡️ Sensor de temperatura analógico (pino A0)
- 💡 LED, motor e buzzer

## 📁 Arquivos

- Projeto_IOT_Arduino_Temperatura.ino: código do Arduino (C++)
- Projeto_IOT_Arduino_Temperatura.png: esquema de montagem

## ▶️ Como usar

1. Monte o circuito conforme a imagem.
2. Abra o arquivo .ino na Arduino IDE.
3. Envie o código para a placa.
4. Abra o Monitor Serial a 9600 baud para acompanhar a temperatura.

## 👤 Autor

**Prof. Miguelleme** - Professor e consultor em Inteligência de Negócio e IoT

<p>
  <a href="https://www.linkedin.com/in/miguelleme"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:Miguel.a.leme@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://github.com/ProfMiguelleme"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,100:00C2A8&height=90&section=footer" alt="" width="100%">
</p>
