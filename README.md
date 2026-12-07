# Carrinho Autônomo por Identificação de Cores

Projeto acadêmico de desenvolvimento de um carrinho robótico autônomo, com o objetivo de aplicar conceitos de programação, lógica computacional, eletrônica e automação.

O projeto consiste no desenvolvimento de um sistema capaz de controlar automaticamente a movimentação do carrinho sobre uma pista, utilizando sensores e componentes eletrônicos integrados a um Arduino.

Além da movimentação autônoma, o carrinho possui um sistema de identificação de cores por meio de um sensor RGB, responsável por interpretar as cores de um semáforo e executar ações específicas:

- **Verde:** permite que o carrinho continue em movimento.
- **Amarelo:** realiza uma parada temporária de 5 segundos e depois retoma o movimento.
- **Vermelho:** interrompe a movimentação do carrinho.

## Objetivos

- Aplicar conceitos de programação, eletrônica e automação.
- Implementar um sistema de movimentação autônoma.
- Desenvolver a identificação e interpretação de cores.
- Integrar sensores, motores e microcontroladores.
- Trabalhar com desenvolvimento e integração de hardware e software.

## Tecnologias

- Linguagem C
- Arduino IDE
- Arduino UNO R3

## Componentes eletrônicos

| Quantidade | Componente |
|---|---|
| 2 | Motores DC de 6V com rodas |
| 1 | Roda boba (rodízio giratório) |
| 1 | Arduino UNO R3 com cabo USB |
| 1 | Driver Ponte H L298N |
| 2 | Sensores infravermelhos |
| 1 | Sensor RGB TCS230 |
| 1 | Sensor ultrassônico HC-SR04 |
| 1 | Mini protoboard de 170 pontos |
| 2 | Clipes para bateria de 11V |
| 2 | Baterias recarregáveis de 3,7V |
| Diversos | Jumpers macho-macho, fêmea-fêmea e macho-fêmea |
| 1 | Conector de bateria para Arduino e Shield |

## Funcionamento

O carrinho utiliza sensores infravermelhos para auxiliar na navegação pela pista, enquanto o sensor RGB TCS230 identifica as cores do semáforo.

O sensor ultrassônico HC-SR04 permite a detecção de obstáculos, complementando o sistema de automação.

O controle dos motores é realizado pelo driver L298N, recebendo comandos do Arduino UNO R3.

## Status do Projeto

**Concluído**

## Palavras-chave

Robótica, Robô Autônomo, Arduino, Automação, Linguagem C, Sensor RGB, TCS230, Sensor Infravermelho, HC-SR04, Controle de Motores, Eletrônica.
