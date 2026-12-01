# "BeeTract" - ESP32 – Reprodutor Automático de Áudio com Sensor LDR

Sistema embarcado desenvolvido com ESP32 para reprodução automática de arquivos de áudio de acordo com a luminosidade do ambiente.

O dispositivo utiliza um sensor LDR para identificar se é dia ou noite. Quando detecta luminosidade correspondente ao período diurno, reproduz um arquivo WAV armazenado na memória flash (SPIFFS). Após a reprodução, ou quando identifica ausência de luminosidade, entra em modo Deep Sleep por 10 minutos antes de realizar uma nova verificação.

## Sumário

1. [Funcionalidades](#funcionalidades)
2. [Hardware utilizado](#hardware-utilizado)
3. [Ligações (pinagem)](#ligações-pinagem)
4. [Dependências e ambiente](#dependências-e-ambiente)
5. [Funcionamento](#funcionamento)
6. [Fluxograma](#fluxograma)
7. [Configurações](#configurações)
8. [Arquivo de áudio](#arquivo-de-áudio)
9. [Referência das funções](#referência-das-funções)
10. [Monitoramento Serial](#monitoramento-serial)
11. [Consumo de energia e Deep Sleep](#consumo-de-energia-e-deep-sleep)
12. [Limitações e pontos de atenção](#limitações-e-pontos-de-atenção)
13. [Melhorias sugeridas](#melhorias-sugeridas)
14. [Solução de problemas](#solução-de-problemas)
15. [Objetivo do projeto](#objetivo-do-projeto)

---

## Funcionalidades

- **Detecção de luminosidade:** utiliza um sensor LDR para identificar condições de dia e noite.
- **Reprodução automática:** reproduz o áudio quando as condições de luminosidade são adequadas.
- **Armazenamento interno:** utiliza SPIFFS para armazenar o arquivo de áudio.
- **Economia de energia:** utiliza Deep Sleep para reduzir o consumo energético.
- **Reprodução PCM:** utiliza o DAC interno do ESP32 para gerar o sinal de áudio.
- **Fade-out:** aplica uma transição suave ao final da reprodução para reduzir ruídos e estalos.

O ESP32 **não fica ligado continuamente**: a cada ciclo ele reinicia do zero (`setup()` roda de novo), executa a lógica uma vez e entra em Deep Sleep. Por isso o `loop()` é vazio.

## Hardware utilizado

| Componente | Conexão ESP32 |
|---|---|
| Sensor LDR (saída digital) | GPIO 27 |
| Saída de áudio DAC | GPIO 25 |
| Alimentação | 3.3V / GND |

Lista de materiais:

- 1x ESP32 (DevKit v1 ou similar, com GPIO 25 e 27 disponíveis)
- 1x módulo LDR com saída digital (tipo LM393)
- 1x amplificador de áudio (ex.: PAM8403) e alto-falante
- Capacitor de acoplamento (ex.: 10 µF) entre DAC e amplificador (recomendado, remove o nível DC)
- Fonte de alimentação / bateria adequada

### Observações sobre o hardware

- O GPIO 27 recebe o sinal digital do módulo LDR.
- O GPIO 25 utiliza o DAC interno do ESP32 para gerar o sinal de áudio.
- A saída DAC deve ser conectada a um circuito amplificador compatível antes de alimentar um alto-falante. **Não ligue o alto-falante direto no GPIO 25**: o DAC tem pouca corrente de saída.
- O sensor LDR deve fornecer um sinal digital compatível com 3.3V.

**Importante:** o código foi desenvolvido para o ESP32 clássico, que possui DAC interno nos GPIOs 25 e 26. Outros modelos, como ESP32-S3, ESP32-C3 e ESP32-S2, não oferecem a mesma compatibilidade com `dacWrite()`.

## Ligações (pinagem)

```
ESP32 GPIO25 ──► [capacitor] ──► Entrada do amplificador ──► Alto-falante
ESP32 GPIO27 ◄── DO do módulo LDR
ESP32 3V3    ──► VCC do módulo LDR
ESP32 GND    ──► GND (LDR + amplificador)
```

## Dependências e ambiente

- **Bibliotecas** (já incluídas no core do ESP32 para Arduino): `Arduino.h`, `SPIFFS.h`, `esp_sleep.h`
- **Serial:** 115200 baud
- **Esquema de partição:** precisa ter partição SPIFFS (o padrão "Default 4MB with spiffs" serve)
- **Upload do áudio:** ferramenta de upload do SPIFFS (ver [Arquivo de áudio](#arquivo-de-áudio))

## Funcionamento

1. O ESP32 inicializa e configura a comunicação serial.
2. O sensor LDR realiza a leitura da luminosidade.
3. Se detectar noite, o dispositivo não reproduz o áudio e entra em Deep Sleep.
4. Se detectar dia, verifica a disponibilidade do sistema de arquivos SPIFFS.
5. Localiza e abre o arquivo `/test.wav`.
6. Reproduz o áudio pelo DAC interno (ver [Arquivo de áudio](#arquivo-de-áudio) sobre a taxa de amostragem).
7. Aplica um Fade-out ao término da reprodução.
8. Fecha o arquivo e desmonta o SPIFFS.
9. Entra em Deep Sleep por 10 minutos.
10. Reinicia automaticamente e repete o processo.

Em qualquer falha (SPIFFS, arquivo ausente, erro ao abrir), o ciclo também termina em Deep Sleep.

## Fluxograma

```
        ┌──────────────┐
        │  Acorda      │  (power-on ou timer)
        └──────┬───────┘
               ▼
        ┌──────────────┐   NOITE
        │ Lê o LDR     ├──────────────► dormir()
        └──────┬───────┘
               │ DIA
               ▼
        ┌──────────────┐   falhou
        │ SPIFFS.begin ├──────────────► dormir()
        └──────┬───────┘
               ▼
        ┌────────────────┐  não existe
        │ Arquivo existe?├────────────► dormir()
        └──────┬─────────┘
               ▼
        ┌──────────────┐   falhou
        │ Abre arquivo ├──────────────► dormir()
        └──────┬───────┘
               ▼
        ┌──────────────┐
        │ tocarAudio() │
        └──────┬───────┘
               ▼
        close() + SPIFFS.end()
               ▼
           dormir()
```

## Configurações

As principais configurações podem ser alteradas diretamente no código:

| Parâmetro | Valor | Descrição |
|---|---|---|
| `nome_arquivo` | `/test.wav` | Caminho do arquivo de áudio |
| `dacPin` | 25 | GPIO utilizado pelo DAC |
| `ldrPin` | 27 | GPIO do sensor LDR |
| `sampleRate` | 16000 | Taxa de amostragem usada no cálculo do delay (ver observação abaixo) |
| `headerSize` | 44 | Tamanho do cabeçalho WAV ignorado |
| `INTERVALO_US` | 10 minutos | Intervalo entre verificações |
| `LDR_DIA` | LOW | Nível lógico correspondente ao dia |

### Ajuste do sensor LDR

A configuração atual considera:

- LOW: Dia.
- HIGH: Noite.

Caso o módulo LDR utilizado apresente comportamento inverso, basta alterar:

`const int LDR_DIA = LOW;`

Para:

`const int LDR_DIA = HIGH;`

O ponto de corte entre dia e noite é ajustado no **potenciômetro** do módulo LDR.

### Intervalo de Deep Sleep

O intervalo está configurado para 10 minutos:

`const uint64_t INTERVALO_US = 10ULL * 60ULL * 1000000ULL;`

Fórmula: `minutos * 60 * 1.000.000`. Os sufixos `ULL` são obrigatórios para evitar overflow de 32 bits. O valor pode ser alterado conforme a necessidade.

## Arquivo de áudio

O projeto utiliza um arquivo chamado `test.wav`, armazenado na memória SPIFFS.

Caminho esperado:

`/test.wav`

Características esperadas do áudio:

- Formato WAV.
- PCM sem compressão.
- 8 bits por amostra (unsigned).
- Mono.
- Taxa de amostragem de **11.025 Hz**. (Se posto em 16.000 Hz o áudio fica ligeiramente mais rápido.)
- Cabeçalho WAV de 44 bytes.

**Atenção:** o código atual não interpreta o cabeçalho WAV. Ele simplesmente ignora os primeiros 44 bytes e reproduz o restante como amostras PCM de 8 bits. Portanto, o arquivo precisa respeitar essas características.

### Por que 11.025 Hz se o código usa `sampleRate = 16000`?

O código espera 62 µs entre amostras (1.000.000 / 16000), mas a leitura byte a byte do SPIFFS (`available()` + `read()`) e o `dacWrite()` somam um tempo extra a cada amostra. Na prática, o ritmo real de reprodução fica em torno de 11 kHz, e é por isso que um arquivo de 11.025 Hz soa na velocidade correta. Esse valor depende do ESP32 e da versão do core, então vale testar de ouvido se mudar de placa ou de versão.

### Conversão com FFmpeg

```bash
ffmpeg -i entrada.mp3 -ac 1 -ar 11025 -acodec pcm_u8 test.wav
```

### Envio para o ESP32

1. Crie a pasta `data/` dentro do projeto.
2. Coloque `test.wav` dentro dela (o arquivo será `/test.wav` no SPIFFS).
3. Faça o upload do filesystem (PlatformIO: *Upload Filesystem Image*; Arduino IDE: plugin *ESP32 Sketch Data Upload*).

O tamanho do áudio é limitado pela partição SPIFFS (~1,5 MB no esquema padrão). A 11.025 Hz / 8 bits são cerca de 11 KB por segundo, ou seja, aproximadamente 2 minutos de áudio no máximo.

## Referência das funções

### `void dormir()`

Coloca o ESP32 em Deep Sleep.

1. Imprime a mensagem de sleep no Serial.
2. `Serial.flush()` garante que o texto foi enviado antes de desligar.
3. `esp_sleep_enable_timer_wakeup(INTERVALO_US)` programa o despertar.
4. `esp_deep_sleep_start()` entra em Deep Sleep. **Esta função não retorna**: quando o ESP32 acorda, ele reinicia em `setup()`.

Por isso, depois de chamar `dormir()` dentro de um `if`, o resto do `setup()` nunca é executado naquele ciclo.

### `bool estaDeDia()`

Lê o LDR com `digitalRead(ldrPin)`, imprime o valor no Serial e retorna `true` se a leitura for igual a `LDR_DIA`.

### `void tocarAudio()`

Reproduz o arquivo aberto em `audioFile`.

1. `audioFile.seek(headerSize)` pula o cabeçalho WAV.
2. Enquanto houver bytes (`available()`), lê 1 byte, escreve no DAC com `dacWrite()` e espera `1000000 / sampleRate` µs.
3. **Fade-out:** desce o DAC de 128 até 0 em passos de 1, com 200 µs entre cada. Isso evita o "estalo" ao encerrar, já que o ponto de repouso do áudio unsigned de 8 bits é 128.

### `void setup()`

Ponto de entrada de cada ciclo (executa a cada despertar):

1. Inicia o Serial (115200) e espera 500 ms.
2. Configura o LDR como entrada.
3. Se for noite, dorme.
4. Monta o SPIFFS (`begin(true)`).
5. Verifica se `/test.wav` existe.
6. Abre o arquivo.
7. Toca o áudio.
8. Fecha arquivo, desmonta SPIFFS e dorme.

### `void loop()`

Vazio de propósito. Nunca é alcançado, pois `setup()` termina sempre em Deep Sleep.

## Monitoramento Serial

O projeto disponibiliza mensagens de depuração pela porta serial, utilizando baud rate de 115200.

As mensagens permitem acompanhar:

- Inicialização do ESP32.
- Leitura do sensor LDR.
- Detecção de dia ou noite.
- Montagem do SPIFFS.
- Localização do arquivo de áudio.
- Início e término da reprodução.
- Entrada no modo Deep Sleep.

| Mensagem | Significado |
|---|---|
| `=== ACORDEI ===` | Início do ciclo |
| `[LDR] Leitura: HIGH/LOW` | Valor bruto do sensor |
| `[LDR] Noite detectada. Não vou reproduzir.` | Vai dormir sem tocar |
| `[LDR] Dia detectado. Verificando áudio...` | Segue para o SPIFFS |
| `[ERRO] Falha ao montar SPIFFS.` | Problema de partição/flash |
| `[ERRO] Arquivo /test.wav não encontrado!` | Áudio não foi enviado ao SPIFFS |
| `[ERRO] Não foi possível abrir o arquivo.` | Falha ao abrir |
| `[AUDIO] Reprodução iniciada.` | Começou a tocar |
| `[AUDIO] Fim.` | Terminou |
| `[SLEEP] Dormindo por 5 minutos...` | Entrando em Deep Sleep (texto desatualizado, ver abaixo) |

## Consumo de energia e Deep Sleep

- Em Deep Sleep, só o RTC e o timer ficam ativos (cerca de 10 a 150 µA no chip, dependendo da placa; DevKits com regulador e conversor USB consomem bem mais).
- Toda a RAM é perdida: variáveis voltam ao valor inicial a cada despertar.
- Para bateria de longa duração, prefira uma placa com baixo consumo em repouso ou o ESP32 "pelado".
- O módulo LDR continua alimentado durante o sleep e consome corrente (o LED do módulo, por exemplo). Se importar, alimente-o por um GPIO ou remova o LED.

## Limitações e pontos de atenção

### Mensagem de sleep desatualizada

O `Serial.println` ainda diz `"Dormindo por 5 minutos..."`, mas o intervalo real configurado em `INTERVALO_US` é de **10 minutos**. Basta corrigir o texto da mensagem.

### `SPIFFS.begin(true)` pode apagar dados

O parâmetro `true` formata a partição se a montagem falhar. Se por algum motivo a montagem falhar, **o áudio é perdido** e o erro seguinte será "arquivo não encontrado". Para evitar a formatação automática, use `SPIFFS.begin(false)`.

### Velocidade de reprodução depende da leitura byte a byte

Como explicado em [Arquivo de áudio](#arquivo-de-áudio), a taxa real é definida pelo tempo de leitura do SPIFFS somado ao delay, e não só por `sampleRate`. Isso funciona, mas é um ajuste empírico.

### Sem validação do cabeçalho WAV

O código assume cabeçalho de 44 bytes e formato 8-bit/mono. Arquivos com chunks extras (`LIST`, metadados) ou outro formato vão gerar ruído.

### Fade-out sempre começa em 128

Se a última amostra do áudio não estiver perto de 128, haverá um pequeno salto no início do fade. O ideal é partir do último valor lido.

### Leitura do LDR é única

Apenas uma leitura digital decide dia ou noite. Variações momentâneas (sombra, nuvem, lanterna) podem causar falso positivo/negativo.

### Sem controle de volume

O DAC envia a amplitude original do arquivo. O volume deve ser controlado no amplificador ou normalizando o áudio antes.

### Compatibilidade de DAC

Só os GPIOs 25 e 26 têm DAC no ESP32 clássico. Em ESP32-S2/S3/C3 o código precisaria de I2S/PWM.

## Melhorias sugeridas

### Ler em buffer com temporização precisa

Deixa a taxa de reprodução igual ao `sampleRate` configurado e reduz o uso de CPU. **Se usar esta versão, o arquivo de áudio deve ter a mesma taxa de `sampleRate`** (ex.: 16.000 Hz, ou ajuste `sampleRate` para 11025).

```cpp
void tocarAudio() {
  audioFile.seek(headerSize);
  const size_t TAM = 512;
  uint8_t buf[TAM];
  const uint32_t periodo = 1000000UL / sampleRate;

  uint32_t proximo = micros();
  uint8_t ultimo = 128;

  while (audioFile.available()) {
    size_t n = audioFile.read(buf, TAM);
    for (size_t i = 0; i < n; i++) {
      dacWrite(dacPin, buf[i]);
      ultimo = buf[i];
      proximo += periodo;
      while ((int32_t)(micros() - proximo) < 0) { }
    }
  }

  // Fade-out a partir do último valor
  for (int v = ultimo; v >= 0; v--) {
    dacWrite(dacPin, v);
    delayMicroseconds(200);
  }
}
```

### Outras ideias

- Média de várias leituras do LDR (ou entrada analógica com histerese).
- Usar I2S + DAC interno para áudio de melhor qualidade.
- Aceitar WAV 16 bits e converter na hora.
- Parar de tocar se escurecer no meio da reprodução.
- Usar `ext0`/`ext1` wake-up para acordar por mudança do LDR, em vez de só por timer.

## Solução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| Sempre diz "Noite" | `LDR_DIA` invertido ou potenciômetro desregulado | Troque para `HIGH` ou ajuste o potenciômetro |
| Reinicia em loop | Falha antes do sleep ou alimentação instável | Veja o Serial; confira a fonte |
| `Falha ao montar SPIFFS` | Sem partição SPIFFS | Escolha esquema de partição com SPIFFS |
| `Arquivo não encontrado` | Áudio não enviado ao filesystem | Faça o upload da pasta `data/` |
| Áudio só chiado/ruído | Formato errado (16 bits, estéreo etc.) | Reconverta com `pcm_u8`, mono, 11025 Hz |
| Áudio rápido demais | Arquivo em 16 kHz com o código atual | Reconverta para 11025 Hz |
| Áudio lento e grave | Arquivo em taxa menor que a real | Confira a taxa do arquivo |
| Estalo no final | Fade-out não parte do último valor | Use a melhoria sugerida |
| Volume baixo/distorcido | Falta de amplificador ou áudio sem normalizar | Use amplificador e normalize o WAV |
| Não acorda após o sleep | Valor de `INTERVALO_US` errado | Confira o cálculo (ULL) |

## Objetivo do projeto

Desenvolver um dispositivo autônomo de reprodução de áudio, capaz de operar com baixo consumo energético e sem necessidade de intervenção humana, utilizando a luminosidade ambiente como condição para execução.

---

**Tecnologias:** Arduino Framework, ESP32, SPIFFS, DAC, LDR e ESP32 Deep Sleep.
