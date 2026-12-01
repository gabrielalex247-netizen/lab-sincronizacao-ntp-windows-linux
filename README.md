# lab-sincronizacao-ntp-windows-linux
Configuracao e verificacao de sincronizacao de relogios via protocolo NTP no Windows (w32tm) e Linux/WSL (ntpsec).
# Sincronizacao de Relogios com NTP (Windows e Linux/WSL)

Laboratorio pratico da disciplina de Sistemas Distribuidos (Analise e Desenvolvimento de Sistemas), abordando a importancia da sincronia de relogios entre sistemas e a configuracao/verificacao do protocolo NTP (Network Time Protocol) em ambientes Windows e Linux.

---

## Contexto Tecnico

Em sistemas distribuidos, a diferenca de horario entre maquinas pode comprometer ordenacao de eventos, registros de log, autenticacao e consistencia de dados. Neste laboratorio, foi realizada a configuracao e a consulta de sincronizacao temporal em dois ambientes:

* Windows via Prompt de Comando (CMD) executado como Administrador utilizando o servico w32tm.
* Linux (Ubuntu via WSL) utilizando o pacote ntpsec e verificacao via ntpq.

---

## Comandos Executados

### 1. Windows (CMD como Administrador)

# Configura sincronizacao manual apontando para o pool NTP
w32tm /config /syncfromflags:manual /manualpeerlist:0.pool.ntp.org

# Reinicia o servico de Horario do Windows para aplicar a configuracao
net stop w32time
net start w32time

# Forca nova sincronizacao e consulta o status atual
w32tm /resync /rediscover
w32tm /query /status

### 2. Linux / WSL (Ubuntu)

# Instalacao do Ubuntu via WSL (quando necessario)
wsl --install

# Atualizacao de pacote em relacao ao roteiro (ntpsec no lugar de ntp)
sudo apt install ntpsec -y

# Consulta da tabela de peers e fontes NTP
ntpq -p

---

## Evidencias de Execucao

### Sincronizacao NTP no Windows
![Sincronizacao NTP no Windows](<Captura de tela 2026-10-02 083105.png>)

### Verificacao da sincronizacao NTP via Linux
![Verificacao da sincronizacao NTP via Linux](<Captura de tela 2026-10-02 112126.png>)

---

## Tecnologias e Conceitos

* NTP (Network Time Protocol) e sincronia de relogios em sistemas distribuidos
* Windows CMD e servico w32tm
* WSL, Linux (Ubuntu) e ntpsec / ntpq
