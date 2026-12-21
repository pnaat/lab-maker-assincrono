# 13 - I2S Senoide (ESP32)

Exemplo ESP-IDF gerando uma senoide de 440Hz de duas formas simultaneas no
ESP32 classico, pra comparar no osciloscopio: saida analogica real do DAC
interno e saida digital via I2S padrao.

## Duas pegadinhas de hardware nessa migracao (S3 -> ESP32 classico)

**1) DAC via DMA e I2S TX brigam pelo mesmo periferico.** ESP32 classico
(diferente do S2/S3) **tem DAC interno real** (GPIO25/GPIO26). Dava pra
pensar em usar `dac_continuous` (DAC alimentado por DMA a partir de um
buffer de amostras) - mas esse driver usa o periferico **I2S0** por baixo,
e so pode haver um dono de cada vez. Como o canal digital tambem precisa de
I2S0, os dois **nao podem coexistir**.

Solucao: o canal analogico usa **`dac_cosine`**, gerador de cosseno
**puramente em hardware, no dominio RTC** - nao toca em I2S nem em DMA,
libera o I2S0 inteiro pro canal digital.

**2) O modo "PDM linha DAC" do projeto original (S3) nao existe no ESP32
classico.** O projeto original usava I2S PDM TX em modo DAC-line
(`I2S_PDM_TX_SLOT_DAC_DEFAULT_CONFIG`), que so existe em hardware I2S
versao 2 (S2/S3/C3). O ESP32 classico usa I2S versao 1, que nao tem esse
modo - e tambem nao tem o filtro PCM2PDM em hardware, entao nao daria pra
simplesmente escrever amostras PCM num stream PDM raw sem implementar
modulacao sigma-delta por software.

Solucao: o canal digital usa **I2S padrao (STD/PCM)**, com 3 fios
(BCLK/WS/DOUT), escrevendo as amostras PCM da senoide diretamente - essa
e literalmente a saida I2S que geraria essa mesma senoide num DAC externo.

## Fiacao

```
GPIO25 (DAC_CHAN_0) ------------------- saida analogica real (osciloscopio)

GPIO4  (I2S DOUT)   ------------------- saida digital PCM/I2S (osciloscopio)
GPIO2  (I2S BCLK)   ------------------- bit clock (nao precisa sondar, so ligar se for decodificar)
GPIO18 (I2S WS)     ------------------- word select / L-R clock (idem)
```

- **GPIO25**: senoide analogica de verdade, direto do DAC interno via
  `dac_cosine`. Ligar direto na ponta de prova.
- **GPIO4 (DOUT)**: e o pino mais interessante pra comparar com o
  analogico - trem de bits serializados representando cada amostra PCM da
  senoide. Sozinho no osciloscopio ja da pra ver a atividade digital indo
  no mesmo ritmo da senoide; pra decodificar de verdade (ex: com um DAC
  I2S externo tipo PCM5102) precisa tambem do BCLK e do WS.
- **GPIO2 (BCLK)** e **GPIO18 (WS)**: sinais de suporte do protocolo I2S,
  tem que ficar livres (nao usar pra outra funcao), mas nao sao o alvo
  principal da comparacao.
- GND do ESP32 e do circuito de medicao tem que ser comum.

## Build e flash

```bash
. $IDF_PATH/export.sh   # se ainda nao tiver o ambiente carregado
cd i2s-senoide
idf.py set-target esp32
idf.py build
idf.py -p <porta_serial> flash monitor
```

## Verificar o sinal

Com o osciloscopio (2 canais):
- **GPIO25**: senoide continua de ~440Hz, amplitude fixa (controlada por
  atenuacao de hardware, nao por `WAVE_AMPLITUDE`).
- **GPIO4**: trem de pulsos digitais (PCM serializado) na mesma frequencia
  de nota.

Parametros ajustaveis no topo de `main/main.c`: `SAMPLE_RATE_HZ`,
`TONE_FREQ_HZ` (afeta os dois canais), `WAVE_AMPLITUDE` (so afeta o buffer
PCM/I2S), `I2S_BCLK_GPIO`, `I2S_WS_GPIO`, `I2S_DOUT_GPIO`, `DAC_ANALOG_CHAN`.
