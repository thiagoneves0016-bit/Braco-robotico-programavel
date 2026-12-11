[README.md](https://github.com/user-attachments/files/36192325/README.md)
# Manipulador Robótico Autônomo – Pick and Place com Arduino

Braço robótico em acrílico com **3 articulações + garra**, acionado por **4 servomotores SG90** e controlado por um **Arduino Uno**. Depois de iniciado, o braço pega um cubo no **ponto de coleta (X)**, leva até o **ponto de destino (Y)**, solta o cubo e recolhe o braço. O ciclo inteiro roda sem intervenção do operador.

Projeto da **Atividade Integradora de Robótica**, Engenharia Mecânica, UNIUBE, 2026.

## 🎥 Vídeo do projeto funcionando

▶️ **[Assista no YouTube](https://youtube.com/shorts/WhpBP_3Lv2U)**

---

## Funcionalidades

- **Ciclo automático (Pick and Place):** começa sozinho ao ligar ou resetar a placa, depois de uma contagem regressiva.
- **Movimento suave:** os servos andam 1 grau por vez. Isso evita trancos, picos de corrente e queda do cubo.
- **Braço sincronizado:** os servos B e C se movem juntos, passo a passo.
- **Partida sem tranco:** no primeiro *attach*, cada servo já recebe o ângulo da pose inicial e não salta para 90°.
- **Parada de segurança:** qualquer tecla enviada pelo Monitor Serial cancela a contagem ou interrompe o movimento na hora.
- **Modo manual para calibração:** cada servo pode ser comandado pelo Monitor Serial para encontrar os ângulos ideais.
- **Parâmetros centralizados:** ângulos, velocidade, pausas e opções de repetição ficam juntos no início do código.

## Hardware

| Componente | Qtd. | Observação |
|---|---|---|
| Arduino Uno | 1 | Controlador |
| Servomotor SG90 | 4 | Base, braço (2) e garra |
| Estrutura em acrílico + garra | 1 | Kit de braço robótico |
| Fonte externa 5 V / ~2 A | 1 | Alimentação dos servos |
| Capacitor eletrolítico 470–1000 µF | 1 | Recomendado, em paralelo com a alimentação dos servos |
| Protoboard e jumpers | – | Ligações |

### Ligações

| Servo | Função | Pino do Arduino |
|---|---|---|
| A | Base (giro) | D3 |
| B | Braço (avanço/altura) | D5 |
| C | Braço (avanço/altura) | D6 |
| D | Garra (abre/fecha) | D9 |

> ⚠️ Alimente os servos pela **fonte externa de 5 V**, não pelo pino 5 V do Arduino, e ligue o **GND da fonte ao GND do Arduino**. Sem isso, a queda de tensão pode reiniciar a placa durante o movimento.

## Como usar

1. Abra o código na **Arduino IDE**. A biblioteca `Servo.h` já vem com a IDE.
2. Carregue o programa no Arduino Uno.
3. Coloque o cubo no ponto de coleta.
4. Ligue ou resete a placa. Depois de uma contagem de **5 segundos**, a sequência roda sozinha.
5. Para acompanhar ou interromper, abra o **Monitor Serial a 115200 baud**.

### Sequência executada

| Etapa | Ação |
|---|---|
| 0 | Posição inicial: braço recuado e base no ponto de coleta |
| 1 | Garra abre |
| 2 | Braço avança até o cubo |
| 3 | Garra fecha e pega o cubo |
| 4 | Braço recua com o cubo |
| 5 | Base gira até o ponto de destino |
| 6 | Braço avança até o ponto de soltar |
| 7 | Garra abre e solta o cubo |
| 8 | Braço recua |
| 9 | Garra fecha e o ciclo termina |

### Comandos pelo Monitor Serial

Envie o comando seguido de **Enter**. Maiúsculas e minúsculas funcionam igual.

| Comando | Efeito |
|---|---|
| `A90` | Move o servo A para 90° (vale de 0 a 180, para A, B, C ou D) |
| `A+` | Liga (*attach*) o servo A |
| `A-` | Desliga (*detach*) o servo A |
| `P` | Executa a sequência completa |
| qualquer tecla | Durante a contagem ou a sequência, **aborta** o movimento |

## Calibração

Os ajustes ficam no bloco `AJUSTES DA SEQUENCIA` do código. Use os comandos manuais (`b60`, `c90`, `d23`…) para encontrar cada ângulo e depois grave os valores nas constantes:

| Constante | Valor atual | Significado |
|---|---|---|
| `B_RECUADO` / `B_FRENTE` | 40 / 120 | Braço recolhido / estendido (no servo B, ângulo maior abaixa o braço) |
| `C_RECUADO` / `C_FRENTE` | 0 / 50 | Posições do servo C |
| `GARRA_ABERTA` / `GARRA_FECHADA` | 6 / 23 | Garra aberta / segurando o cubo (não force o servo) |
| `BASE_INICIO` | 45 | Ângulo da base no ponto de coleta |
| `GIRO` / `DIRECAO` | 70 / 1 | Quanto a base gira e em que sentido (destino = 115°) |
| `VOLTAR_BASE` | false | `true` faz a base voltar ao ponto de coleta no fim |
| `PASSO_MS` | 15 | Tempo por grau (maior = movimento mais lento) |
| `ESPERA_MS` | 600 | Pausa entre etapas |
| `AUTO_INICIO` / `ATRASO_INICIO_S` | true / 5 | Início automático e contagem regressiva |
| `REPETIR` / `PAUSA_CICLOS_MS` | false / 3000 | Repetir o ciclo em loop e pausa entre ciclos |
| `PULSO_MIN` / `PULSO_MAX` | 500 / 2500 µs | Faixa de pulso dos servos |

## Estrutura do código

- `setup()`: inicia a serial, faz a contagem regressiva e roda a sequência automática.
- `loop()`: lê os comandos da serial e cuida da repetição automática, quando ela está ativada.
- `sequenciaGarra()`: executa as etapas 0 a 9 do Pick and Place.
- `moveSuave()` / `moveBraco()`: movimento incremental de um servo / dos servos B e C juntos.
- `espera()` / `verificaAborto()`: pausas que continuam verificando o comando de parada.
- `processaComando()`, `moveServo()`, `ligaServo()`, `desligaServo()`: modo manual.

## Equipe

Alexandre Camilo Junior · Camilo Santiago De Andrade · João Vitor Mansur Rosim · Luís Henrique Araújo Mendes · Mikael Dos Reis Bittencourt · Otavio Augusto Pinheiro Marega · Rafael Fernandes Silva · Thiago Neves Linhares Papa
