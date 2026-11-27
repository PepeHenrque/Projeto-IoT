==================================================================
 CAMPUSSMART - COMO MONTAR E RODAR (ESP32 + RELE + APP)
 Projeto: Area de Trabalho\CampusSmart-Projeto-IoT\repo
==================================================================

------------------------------------------------------------------
 PARTE 1 - MONTAGEM COMPLETA (LADO DO VIN / 5 V)
------------------------------------------------------------------
Tudo na mesma fileira da placa (lado direito, do VIN):
  VIN . GND . D13 . D12 . D14 . D27 . D26 . D25 . D33 . D32 . D35 . D34 . VN . VP . EN
  (Pule o D12: ele e pino de boot do ESP32 e pode dar erro ao ligar).

Monte com o ESP32 DESLIGADO do USB.

Material usado (conta exata):
  - 10 cabos macho-femea (3 PIR + 4 OLED + 3 frente do rele)
  - 8 cabos macho-macho  (2 alimentacao + 1 LED presenca + 1 LED barreira do rele + 4 bateria/ventoinha)
  - 2 LEDs comuns (1 para o D27 com resistor + 1 vermelho em serie no IN do rele, sem resistor)
  - 1 resistor (220 ohm ou 330 ohm para o LED de presenca no D27)

1) Alimentacao (extensao na protoboard - fileira da direita, cada linha tem 5 furos):
   VIN do ESP32  -> cabo macho-macho -> fileira + (positivo 5 V - furo 1 de 5)
   GND do ESP32  -> cabo macho-macho -> fileira - (negativo GND - furo 1 de 5)

2) Sensor PIR (3 pinos - cabos macho-femea):
   VCC -> fileira +  (5 V - furo 2 de 5)
   OUT -> D13
   GND -> fileira -  (GND - furo 2 de 5)
   Ajustes do PIR: jumper na posicao H; potenciometro de TEMPO no minimo.
   Ao ligar, ele leva 30 s a 1 min "acordando" (pode dar disparos falsos).

3) Display OLED (4 pinos - cabos macho-femea) - CONFIRA a ordem na etiqueta:
   VCC -> fileira +  (5 V - furo 3 de 5)
   GND -> fileira -  (GND - furo 3 de 5)
   SCL -> D26
   SDA -> D25

4) LED de Presenca / "Luz da Sala" (1 cabo macho-macho + resistor 220 ohm):
   D27 -> cabo macho-macho -> resistor 220 ohm -> perna LONGA do LED (+)
   perna CURTA do LED (-) -> fileira -  (GND - furo 4 de 5)
   (as duas pernas do LED nunca na mesma coluna; se nao acender, inverta o LED)

5) Modulo Rele 1 Canal - Frente com 3 pinos (3 cabos macho-femea + 1 LED vermelho + 1 cabo macho-macho):
   VCC -> fileira +  (5 V - furo 4 de 5, sobra 1 furo livre)
   GND -> fileira -  (GND - furo 5 de 5, fecha os 5 furos)
   IN  -> perna LONGA (+) do LED vermelho -> perna CURTA (-) do LED vermelho -> D14
   (Motivo: o rele de 5 V nao desliga com 3,3 V direto do ESP32; o LED vermelho
    em serie, sem resistor, cria uma barreira de ~1,8 V que bloqueia a fuga de
    corrente quando o D14 esta em HIGH, e acende junto quando o rele liga.)

6) Bateria + Ventoinha - Parafusos azuis de tras do rele (4 cabos macho-macho):
   Olhando os 3 parafusos de tras do rele:
   - Parafuso do MEIO ("fim publico" / COM)      -> cabo macho-macho -> fio VERMELHO (+) da bateria
   - Parafuso da ESQUERDA ("normalmente aberto") -> cabo macho-macho -> fio VERMELHO (+) da ventoinha
   - Parafuso da DIREITA ("normalmente fechado") -> deixe VAZIO
   - Fios PRETOS (-) da bateria e da ventoinha   -> NAO entram no rele e NAO entram no GND do ESP32.
     Use 2 cabos macho-macho e espete os dois lado a lado na mesma linha vazia
     la embaixo na protoboard (ex: linha 22) para juntar um no outro.

7) No codigo (src\hardware\main.ino):
   WIFI_SSID / WIFI_PASS = sua rede (2,4 GHz)
   const int pinoSensor = 13;
   const int pinoRele1 = 14;
   const int pinoRele2 = -1;
   const bool RELE_ATIVO_EM_LOW = true;
   const int pinoLedPresenca = 27;
   const int pinoOledSCL = 26;
   const int pinoOledSDA = 25;   (com Wire.begin(pinoOledSDA, pinoOledSCL); no setup)

------------------------------------------------------------------
 PARTE 2 - COMO RODAR TUDO
------------------------------------------------------------------
1) Arduino IDE: abra src\hardware\main.ino (da pasta repo, NAO um sketch
   antigo), conecte o USB e clique em Carregar (->). Monitor Serial em 115200.
   Se "Connecting....." travar: segure o botao BOOT da placa.

2) VS Code: abra a pasta "repo" e aperte F5
   (escolha "CampusSmart: rodar back-end + app (porta 8000)").
   Para parar: quadrado vermelho (ou Shift+F5).

3) No computador: http://localhost:8000/
   No celular (MESMO Wi-Fi do PC): abra no PC http://localhost:8000/celular
   e aponte a camera do celular para o QR code.
   Nao use o "Encaminhar Porta" do VS Code (fica lento/caindo).
   Celular nao abre? Windows: Configuracoes > Rede e Internet > Wi-Fi >
   sua rede > perfil de rede PRIVADA, e permita o Python no firewall.

4) Banco de dados: http://localhost:8000/banco  (tabelas salas, telemetrias, avisos_oled)
   Conferir ESP32: http://localhost:8000/api/v1/device/status
   -> "esp32_online": true  e  "mqtt_conectado": true

------------------------------------------------------------------
 A TELA DO OLED (o que cada coisa significa)
------------------------------------------------------------------
  Ao ligar: "CAMPUS SMART" + barra andando = conectando no Wi-Fi.
  Cabecalho (faixa branca de cima):
    3 barrinhas cheias = Wi-Fi conectado | so o contorno = sem Wi-Fi
    bolinha cheia      = MQTT conectado  | bolinha piscando = tentando conectar
  Ventoinha desenhada: gira = AC ligado | parada = AC desligado
                       com X por cima = AC desligado pelo app
  ON / OFF grande + potencia (1100W ou 0W)
  Etiqueta AUTO / ON / OFF = modo da carga (preenchida = carga energizada)
  Bonequinho + "Ocupada" = presenca | "Vazia" = ninguem
  Barrinha ao lado de "Ocupada" (modo AUTO) = tempo que falta para desligar
  Mensagem nova do app: aparece em TELA CHEIA uns 3 s, depois rola na
  ultima linha.  (Acentos sao removidos: a fonte do display nao tem acento.)
  Previa: pasta CampusSmart-Projeto-IoT\previa-oled

Roteiro de teste/apresentacao:
  - Passar a mao no PIR -> sala "Ocupada", LED (D27) acende, rele estala e ventoinha gira (modo AUTO)
  - 30 s sem movimento -> LED apaga, rele estala e ventoinha para, sala "Vazia"
  - Controle: ON (ventoinha gira sempre) / OFF (para sempre) / AUTO (segue o sensor)
  - Desligar / Ligar ar-condicionado -> ventoinha obedece, LED de presenca continua normal, OLED mostra a mensagem
  - Mensagem para o display -> aparece no OLED em tela cheia
  - Tirar o ESP32 do USB -> em ~15 s o app mostra "Dispositivo offline"
  - Mostrar o banco: http://localhost:8000/banco (linhas novas a cada 2 s)

Plano B (sem a placa): no F5 escolha "CampusSmart: simulador do ESP32".
  Nao rode o simulador e o ESP32 real ao mesmo tempo.

O que dizer ao professor:
  PRONTO: sensor PIR, LED de presenca, rele + ventoinha fisica (simulando AC),
          OLED, app (ON/OFF/AUTO, cortar/ligar AC, mensagem), MQTT, offline, banco.
  Potencia (1100 W) e SIMULADA (nao ha sensor de corrente).
  Banco: projeto e MySQL (script do Miqueias); neste notebook sem MySQL o
  back-end usa o mesmo banco em SQLite (src\backend\sistema_iot.db).

------------------------------------------------------------------
 WI-FI DA FACULDADE (COMO CONECTAR O ESP32)
------------------------------------------------------------------
PASSO 1 - Descubra que tipo de rede e. Conecte o CELULAR nela e veja:

  TIPO A: pede USUARIO e SENHA na hora de conectar no Wi-Fi
          (aparece "Metodo EAP", "PEAP", "Identidade", "Certificado CA")
          -> e WPA2-Enterprise. O ESP32 CONSEGUE conectar. Siga o PASSO 2A.

  TIPO B: conecta direto (ou com senha simples) e DEPOIS abre uma PAGINA
          no navegador pedindo login / matricula / aceitar termos
          -> e "captive portal". O ESP32 NAO consegue passar dessa pagina.
          Siga o PASSO 2B.

  TIPO C: so senha normal, sem pagina de login -> igual a de casa:
          coloque nome e senha em WIFI_SSID / WIFI_PASS e pronto.

PASSO 2A - Rede com usuario e senha (WPA2-Enterprise) - no main.ino:
  1) Nome da rede:
       const char* WIFI_SSID = "NOME_EXATO_DA_REDE";
     (WIFI_PASS pode ficar como esta, nao e usado nesse modo)
  2) Tire as duas barras do comeco desta linha (descomentar):
       // #define USAR_WPA2_ENTERPRISE
     fica:
       #define USAR_WPA2_ENTERPRISE
  3) Preencha logo abaixo:
       const char* EAP_IDENTIDADE = "seu_usuario";   (normalmente igual ao usuario)
       const char* EAP_USUARIO    = "seu_usuario";   (matricula/login da faculdade)
       const char* EAP_SENHA      = "sua_senha";
  4) Grave na placa e olhe o Monitor Serial (115200):
       "[Wi-Fi] Conectado! IP: ..."      -> deu certo
       fica em "....." e "Nao conectou"  -> usuario/senha errados ou a rede
                                            exige certificado: use o PASSO 2B
  5) Depois de apresentar, comente de novo a linha (volte o "//") para usar
     o Wi-Fi de casa, e APAGUE sua senha antes de subir pro GitHub.

PASSO 2B - Rede com pagina de login (captive portal):
  Opcao 1 (mais facil): roteador do celular de um colega que tenha internet
          (2,4 GHz; no iPhone ligar "Maximizar compatibilidade").
          ESP32, notebook e celular do app TODOS nesse mesmo roteador.
  Opcao 2: pedir a TI para liberar o MAC do ESP32. O MAC aparece no
          Monitor Serial ao ligar: "[Wi-Fi] MAC do ESP32 (para a TI liberar): XX:XX:..."

Outros problemas comuns na faculdade:
  - Monitor Serial mostra "[MQTT] ... falhou (estado -2)": a rede bloqueia a
    porta do MQTT (1883). Use o roteador do celular (Opcao 1).
  - O QR code nao abre no celular, mas no PC funciona: a rede da faculdade
    costuma bloquear um aparelho de falar com outro. Mostre o app no PC
    (http://localhost:8000/, F12 > modo celular) ou use o roteador do celular.
  - Rede so 5 GHz: o ESP32 nao enxerga. Use o roteador do celular.

------------------------------------------------------------------
 PARTE 3 - SOLUCAO RAPIDA DE PROBLEMAS (RELE E VENTOINHA)
------------------------------------------------------------------
  - Ventoinha invertida (gira quando devia parar): volte RELE_ATIVO_EM_LOW = false
  - LED do rele acende mas nao faz "clique": confira se VCC do rele esta na fileira + ligada no VIN (5 V)
  - Rele faz "clique" mas ventoinha nao gira: confira parafusos MEIO (COM) e ESQUERDA (NO) e a bateria
  - Ventoinha nunca para (mesmo com LED do rele aceso): confira se o LED vermelho esta em serie no IN (perna LONGA no IN do rele, perna CURTA no D14); sem ele, o rele de 5 V nao desliga com 3,3 V do ESP32.
  - Ventoinha nunca para (com LED do rele apagado): ela esta no parafuso da DIREITA (NC) em vez do da ESQUERDA (NO)
  - ESP32 reinicia quando a ventoinha liga: confirme que a ventoinha usa apenas a bateria (nunca o VIN/3V3)

------------------------------------------------------------------
 ANTES DE SUBIR PRO GITHUB
------------------------------------------------------------------
  - Tire a senha do Wi-Fi do main.ino (volte para "SUA_SENHA_WIFI") e, se
    usou a rede da faculdade, apague tambem EAP_USUARIO e EAP_SENHA.
  - Comandos (na pasta repo):
      git add -A
      git commit -m "Integra front-end, back-end FastAPI e firmware ESP32 via MQTT"
      git push
  - Avise o grupo: o front que estava so no Trello foi para o repositorio,
    integrado ao back-end e ao ESP32, e ficou so a Sala 101.

Guia completo: repo\PASSO_A_PASSO.md
==================================================================