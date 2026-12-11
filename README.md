# 🔐 Simulação de Brute Force com Medusa

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-atacante-557C94?style=flat-square)
![Medusa](https://img.shields.io/badge/Foco-Medusa-059669?style=flat-square)
![Metasploitable 2](https://img.shields.io/badge/Alvo-Metasploitable%202-0f172a?style=flat-square)
![Laboratório](https://img.shields.io/badge/Rede-Host--Only-dc2626?style=flat-square)

> Guia de laboratório com o registro completo do processo — incluindo as dúvidas encontradas durante a execução e as respectivas respostas.

---

## ⚠️ Aviso — leia antes de começar

> **Somente laboratório próprio e isolado.**
>
> - Execute **apenas** nas suas máquinas virtuais, em rede **Host-Only** ou **Rede Interna**.
> - **Nunca** contra sistemas de terceiros ou sem autorização expressa.
> - Testes contra sistemas de terceiros sem autorização podem configurar crime e causar interrupções em serviços reais.
> - Ao final do estudo, **desligue o Metasploitable 2**: alvo vulnerável não fica ligado sem necessidade.

---

## 📖 Sobre o projeto

Este repositório documenta o desafio **"Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux"**, do bootcamp Santander Cibersegurança do Zero à Prática (DIO), módulo Pentest e Análise de Vulnerabilidades.

O projeto foi executado com o **Medusa** no **Kali Linux** contra o **Metasploitable 2**, seguindo a ordem do curso: tipos de ataque, ferramentas, montagem do ambiente, reconhecimento, criação de wordlists, força bruta com Medusa, cadeia SMB e validação do acesso. Cada etapa foi registrada com o que funcionou, o que travou e o que precisou ser investigado além do material da aula.

O método é sempre o mesmo:

1. **Reconhecer** — mapear o alvo com Nmap.
2. **Listar** — montar arquivos de usuários e senhas.
3. **Testar** — executar o ataque com a ferramenta certa.
4. **Validar** — confirmar cada sucesso com um login real.
5. **Registrar** — anotar tudo para o resultado ser reproduzível.
6. **Defender** — ligar cada ataque à defesa que o teria impedido.

---

## 🎯 Objetivo

Dominar as técnicas fundamentais de ethical hacking na prática: configurar um cenário de ataque controlado contra o Metasploitable 2, usar o Medusa para testar serviços FTP, SSH e SMB, investigar as limitações dos testes HTTP e validar cada acesso encontrado e documentar o processo de forma clara e reproduzível — incluindo as limitações das ferramentas e os falsos-positivos encontrados no caminho.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta | Uso neste projeto |
| --- | --- |
| Kali Linux | Estação de testes (atacante) |
| Metasploitable 2 | Alvo deliberadamente vulnerável |
| VirtualBox | Virtualização, rede Host-Only |
| Nmap | Descoberta de serviços e versões |
| **Medusa** | **Força bruta: FTP, SSH e SMB** |
| smbclient | Enumeração e validação de acesso SMB |
| enum4linux | Enumeração de informações SMB/Samba |

O curso apresenta ainda Hydra, Ncrack, John the Ripper, WPScan e Patator, cada um em aula própria. Neste laboratório, o foco foi o Medusa.

---

## 🗂️ Sumário

- [Ambiente do laboratório](#-ambiente-do-laboratório)
- [Portas, do zero](#-portas-do-zero)
- [Passo a passo executado](#-passo-a-passo-executado)
- [Dúvidas que apareceram no caminho](#-dúvidas-que-apareceram-no-caminho)
- [Registro de resultados](#-registro-de-resultados)
- [Defesa e mitigação](#%EF%B8%8F-defesa-e-mitigação)
- [Conclusão e aprendizados](#-conclusão-e-aprendizados)
- [Estrutura do repositório](#-estrutura-do-repositório)

---

## 🖥️ Ambiente do laboratório

| Máquina | Função | Configuração |
| --- | --- | --- |
| **Kali Linux** | Atacante | Medusa, Nmap e demais ferramentas já instaladas |
| **Metasploitable 2** | Alvo vulnerável | Login de console: `msfadmin / msfadmin` |

**Rede (VirtualBox):** nas duas VMs, *Configurações → Rede* no mesmo modo — **Host-Only** ou **Rede Interna** (com o mesmo nome). Evite NAT e Bridge: Bridge expõe o alvo vulnerável na rede real.

**Host-Only ou Rede Interna — qual a diferença:** em Host-Only, o host e as VMs se comunicam entre si, e as VMs também se comunicam entre elas; em Rede Interna, só as VMs da mesma rede interna se comunicam, sem comunicação direta com o host por essa interface. Host-Only não é isolamento absoluto do computador principal: o host participa da rede. Neste laboratório, o modo usado foi Host-Only (`vboxnet0`).

> **Ponto de atenção na montagem do ambiente:** na versão atual do VirtualBox, a rede Host-Only não vem criada por padrão. Se o campo **Nome** estiver "Não selecionado" e aparecer "Configurações inválidas detectadas", crie a rede antes: *Arquivo → Gerenciador de Redes Hospedeiras → Criar* (em versões novas, *Ferramentas → Rede*), com o DHCP habilitado. Depois volte em *Configurações → Rede → Adaptador 1* e escolha `vboxnet0` nas duas VMs. É uma vez só — e vale registrar no relatório, porque faz parte da montagem do ambiente.

![Configuração Host-Only com o campo Nome como "Não selecionado"](images/01-rede-host-only-nome-nao-selecionado.png)

Depois da rede criada, a configuração fica assim — Adaptador 1 em Host-Only, Nome `vboxnet0` e cabo virtual conectado:

![Adaptador 1 em Host-Only com vboxnet0 selecionado](images/08-rede-host-only-vboxnet0.png)

A rede criada aparece no Gerenciador de Redes Hospedeiras como `vboxnet0`:

![Gerenciador de Redes Hospedeiras com vboxnet0 criado](images/09-gerenciador-redes-vboxnet0.png)

**IPs deste laboratório (via DHCP do Host-Only):** Kali `192.168.56.101`, Metasploitable 2 `192.168.56.102`. Cada VM normalmente recebe um IP diferente — o DHCP distingue as máquinas pelo endereço MAC. Confirme sempre com `ip a` em cada VM; não presuma os valores.

![IPs confirmados com ifconfig nas duas VMs](images/02-ips-kali-e-metasploitable.png)

O `ifconfig` do Metasploitable confirma o alvo: `eth0` com `192.168.56.102`, MAC `08:00:27:9b:f2:48` — o mesmo MAC que o scan do Nmap reportou, confirmando que é a mesma máquina.

![ifconfig do Metasploitable com o IP 192.168.56.102](images/07-ip-metasploitable-ifconfig.png)

**Ordem para ligar:** primeiro o Metasploitable 2, depois o Kali.

```bash
# No Kali: confirmar as ferramentas
medusa -h
nmap --version

# Criar a pasta única do projeto
mkdir -p ~/lab-medusa && cd ~/lab-medusa
```

**Convenção usada em todo o guia:** os comandos usam `<IP_ALVO>` ou o IP real do laboratório (`192.168.56.102`); `<IP_KALI>` não é usado nos comandos. Os IPs reais das VMs foram descobertos com `ifconfig` (no Metasploitable 2) e `ip a` (no Kali). Não presuma valores. A única credencial citada é a padrão pública do Metasploitable 2: `msfadmin / msfadmin`.

**Descobrir e alcançar o alvo:**

```bash
# No console do Metasploitable 2 (após o login): IP do alvo
ifconfig

# No Kali: seu IP
ip a

# No Kali: o alvo responde?
ping -c 4 <IP_ALVO>
```

`ping` com resposta = alvo alcançável por ICMP. Isso confirma o alcance, não que todos os serviços estejam funcionando. `Destination Host Unreachable` = rede virtual errada: volte à configuração de rede, não insista nas ferramentas.

---

## 🔢 Portas, do zero

*Para quem está aprendendo do zero — e para quem vai ensinar depois.*

Uma dúvida comum no início do projeto é a origem dos números das portas pedidas no escaneamento — 21, 22, 80, 139 e 445. A resposta é mais simples do que parece.

### O que é uma porta?

O IP leva o pacote até a máquina certa. A **porta** diz a qual **serviço** dentro dela o pacote deve ser entregue. É como um endereço com apartamento: o IP é o prédio, a porta é o número do apartamento.

- Existem **65.536 valores possíveis de porta** (0 a 65535) por protocolo (TCP e UDP têm suas próprias); a porta 0 é reservada.
- As portas **0 a 1023** são as *well-known ports*: reservadas para serviços clássicos e definidas pela **IANA** (Internet Assigned Numbers Authority). É daí que vêm os números — eles são um padrão, não uma escolha aleatória.
- Um serviço **pode** rodar em outra porta, mas o padrão é o da tabela abaixo. Por isso o curso pede sempre as mesmas portas: são as portas padrão dos serviços que o Metasploitable 2 expõe.

### As portas que mais aparecem no laboratório

| Porta | Serviço | O que faz |
| --- | --- | --- |
| 21 | FTP | Transferência de arquivos (texto claro) |
| 22 | SSH | Acesso remoto seguro (o do Medusa) |
| 23 | Telnet | Acesso remoto antigo, em texto claro |
| 25 | SMTP | Envio de e-mail |
| 53 | DNS | Tradução de nomes em IPs |
| 80 | HTTP | Páginas web sem criptografia |
| 139 | NetBIOS Session Service | SMB antigo, por cima do NetBIOS |
| 443 | HTTPS | Páginas web com criptografia |
| 445 | SMB | Compartilhamento de arquivos/impressoras, direto por TCP |
| 3306 | MySQL | Banco de dados MySQL |
| 3389 | RDP | Área de trabalho remota do Windows |

Não é necessário decorar as 65.535 utilizáveis. Estas onze cobrem quase todo o laboratório.

### 139 e 445: por que os dois?

Os dois fazem a mesma coisa — compartilhar arquivos e impressoras — por caminhos diferentes:

- **139:** SMB por cima do NetBIOS, o jeito antigo.
- **445:** SMB direto por TCP, o jeito atual.

No Metasploitable 2 os dois aparecem abertos, porque o Samba escuta nos dois.

### O `-sV` não confia no número da porta

Um exemplo de comando é:

```bash
nmap -sV -p 21,22,80,445,139 <IP_ALVO>
```

- `-p 21,22,80,445,139`: olha só estas portas, sem espaço depois da vírgula.
- `-sV`: **investiga cada porta examinada** e tenta identificar o serviço e a versão, inclusive em porta não padrão quando essa porta foi examinada.

Exemplo no Metasploitable 2: na 22 ele mostra `OpenSSH 4.7p1`; na 21, `vsftpd 2.3.4`. É o `-sV` que transforma "porta aberta" em "serviço e versão identificados", e é essa identificação que se anota no relatório — incluindo faixas ou identificações genéricas, como o `Samba smbd 3.X – 4.X`, quando não for possível determinar a versão exata. Um serviço em porta não padrão só é identificado se essa porta for examinada.

---

## 📋 Passo a passo executado

### Tipos de ataque

- **Força bruta:** testa combinações de usuários e senhas conforme as listas fornecidas, em sequência ou em paralelo, conforme a configuração (neste laboratório, com `-t 6` no FTP/SSH e `-t 4` no SMB).
- **Dicionário:** usa uma lista de senhas comuns e prováveis.
- **Password spraying:** poucas senhas, muitos usuários — uma senha por vez, para reduzir o padrão de tentativas que trava contas. Isso diminui o risco, mas não garante evitar bloqueios.
- **Credential stuffing:** pares de usuário e senha vazados, testados como estão. Não foi executado neste laboratório — só definido aqui; os testes do Medusa foram força bruta/dicionário sobre listas.

### Criação das listas de usuários e senhas

Um item por linha, sem espaços no fim. Os arquivos usados neste laboratório estão em [`wordlists/`](wordlists/).

```bash
# Criar a pasta (se ainda não existir)
mkdir -p wordlists

# Usuários
echo -e "user\nmsfadmin\nadmin\nroot" > wordlists/users.txt

# Senhas
echo -e "123456\npassword\nqwerty\nmsfadmin\nadmin" > wordlists/senhas.txt

# Conferir antes de usar
cat wordlists/users.txt
cat wordlists/senhas.txt
```

> No laboratório, os arquivos foram criados na pasta pessoal do Kali — por isso os prints mostram só o nome do arquivo. A partir da raiz deste repositório, use os caminhos com `wordlists/`.

> Regra de ouro: se a senha certa não está na lista, nenhuma ferramenta a encontra. Ferramenta não compensa wordlist. Confira sempre com `cat` antes de atacar e use `wc -l` e `sort -u` para limpar a lista.

### Reconhecimento com Nmap

```bash
nmap -sV -p 21,22,80,445,139 <IP_ALVO>
```

![Tabela completa do Nmap com serviços e versões](images/06-nmap-servicos-e-versoes.png)

> Scan repetido, com os mesmos serviços e versões (11,47 s).

| Porta | Serviço | Versão identificada pelo Nmap | Uso neste projeto |
| --- | --- | --- | --- |
| 21 | FTP | vsftpd 2.3.4 | Medusa |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) | Medusa |
| 80 | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 | Não atacado — limitação do Medusa |
| 139 | NetBIOS | Samba smbd 3.X – 4.X (workgroup: WORKGROUP) | Cadeia SMB |
| 445 | SMB | Samba smbd 3.X – 4.X (workgroup: WORKGROUP) | Cadeia SMB |

> O comando acima cobre 21, 22, 80, 139 e 445. A porta 3306 (MySQL) não foi incluída nesta execução. Registre porta, serviço e versão de cada linha `open`. Porta `closed`/`filtered` não se força: trabalha-se com o que está aberto e confirmado.

![Teste manual de FTP: login incorreto e login com msfadmin](images/03-ftp-manual-login.png)

> Teste manual do FTP, realizado após a execução do Medusa: a primeira tentativa (usuário `msfconfig`) retornou `530 Login incorrect`; a segunda, com `msfadmin`, retornou `230 Login successful` — confirmando manualmente a credencial encontrada pelo Medusa.

### Medusa — FTP (porta 21)

O Medusa testa combinações usuário × senha contra um serviço (módulo), com estrutura fixa. A leitura do comando é: contra qual máquina, com quais listas, em qual serviço, com quantas tentativas ao mesmo tempo.

```bash
medusa -h <IP_ALVO> -U wordlists/users.txt -P wordlists/senhas.txt -M ftp -t 6
```

Executado no laboratório com `-P pass.txt` (o arquivo de senhas do curso, mesmo conteúdo de `wordlists/senhas.txt`).

| Parâmetro | Significado |
| --- | --- |
| `-h` / `-H` | Host único / arquivo de hosts |
| `-u` / `-U` | Usuário único / arquivo de usuários |
| `-p` / `-P` | Senha única / arquivo de senhas |
| `-M` | Módulo (exemplos usados neste laboratório): `ssh`, `ftp`, `telnet`, `http`, `smbnt`, `web-form`. Liste os seus: `medusa -d` |
| `-t` | Número de logins testados simultaneamente — 6 nas execuções FTP/SSH, 4 no teste SMB |
| `-f` | Interrompe a verificação daquele host após a primeira credencial válida |
| `-F` | Interrompe a auditoria inteira após a primeira credencial válida em qualquer host |
| `-O` | Arquivo de log da auditoria |

![Criação das listas e comando Medusa para FTP](images/04-criacao-das-wordlists-e-medusa-ftp.png)

O primeiro ataque executado até o fim neste laboratório foi o FTP, com o seguinte resultado:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]
```

![Resultado do Medusa contra FTP](images/05-medusa-ftp-account-found.png)

O acesso foi confirmado com login FTP usando essa credencial — sem a validação, o `[SUCCESS]` é apenas uma linha na tela.

```bash
# Validação com login real
ftp 192.168.56.102
# usuário msfadmin, senha msfadmin — esperado: 230 Login successful
```

### Medusa — SSH (porta 22)

```bash
medusa -h <IP_ALVO> -U wordlists/users.txt -P wordlists/senhas.txt -M ssh -t 6
```

Executado no laboratório com `-P pass.txt` (o arquivo de senhas do curso, mesmo conteúdo de `wordlists/senhas.txt`), com o seguinte resultado:

```
ACCOUNT FOUND: [ssh] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]
```

![Resultado do Medusa contra SSH](images/17-medusa-ssh-account-found.png)

> Resultado confirmado pelo próprio Medusa (`ACCOUNT FOUND`).

#### Validação do acesso SSH

O login direto confirma a credencial encontrada:

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.56.102
whoami
```

O login simples (`ssh msfadmin@<IP_ALVO>`) falha com `no matching host key type found`, porque o OpenSSH 4.7 do alvo só oferece chaves `ssh-rsa` e `ssh-dss`, desativadas por padrão no cliente atual. A opção `-o HostKeyAlgorithms=+ssh-rsa` reativa o algoritmo só para esta conexão. A senha é `msfadmin` e o login foi concluído — o prompt `msfadmin@metasploitable:~$` confirma o acesso.

![Validação SSH com login](images/20-ssh-login-validacao.png)

### Cadeia SMB — enumeração, lista e teste de credenciais

*Status: cadeia completa — enumeração, preparação de listas, teste de credenciais e validação.*

A ideia em uma frase: a saída de uma etapa alimenta a próxima — **enumerar** o SMB descobre usuários → os usuários viram a **lista** → a lista alimenta o **teste de credenciais** → o teste aponta a credencial → o **smbclient confirma** o acesso. Nenhum passo se pula.

#### Etapa 1 — Enumerar

Antes de atacar, descubra o que o alvo mostra de graça:

```bash
# Compartilhamentos visíveis sem login
smbclient -L 192.168.56.102 -N

# Usuários e compartilhamentos, via Nmap
nmap --script smb-enum-users,smb-enum-shares -p 445 192.168.56.102

# Alternativa dedicada (enumera tudo: usuários, grupos, shares, políticas)
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

> O `tee enum4_output.txt` salva a saída completa em arquivo, ao mesmo tempo que mostra na tela — é o registro que acompanha o relatório.

**Resultado neste laboratório:**

- **Nbtstat (resultado da enumeração NetBIOS):** host `METASPLOITABLE`, workgroup `WORKGROUP`; serviços Workstation, Messenger e File Server.
- **Sessão nula permitida:** o servidor aceita sessões com usuário e senha vazios.
- **Sistema:** Samba 3.0.20-Debian, OS 4.9 (obtido via srvinfo; o smbclient não retornou o SO).
- **Usuários enumerados:** 35 contas, incluindo `msfadmin`, `user`, `root`, `service`, `mysql`, `postgres` e `tomcat55`.
- **Compartilhamentos:** `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`. O `tmp` permite mapeamento e listagem sem autenticação; `print$`, `opt` e `ADMIN$` negados na enumeração anônima. O `ADMIN$` foi acessado depois, com autenticação — o resultado do teste registra `ADMIN$ - Access Allowed`.
- **Política de senha:** complexidade desativada, sem limite de tentativas. O comprimento mínimo divergiu entre as saídas (5 em uma delas, 0 segundo o rpcclient), por isso não foi tratado como conclusão definitiva.

![Enumeração: início do enum4linux e informações do alvo](images/10-enum4linux-inicio.png)

![Enumeração: Nbtstat, sessão nula e informações do sistema](images/11-enum4linux-nbtstat-sessao.png)

![Enumeração: lista de usuários](images/12-enum4linux-usuarios.png)

![Enumeração: usuários com RIDs](images/13-enum4linux-usuarios-rids.png)

![Enumeração: compartilhamentos e política de senha](images/14-enum4linux-shares-politica.png)

![Enumeração: política de senha e grupos](images/15-enum4linux-politica-grupos.png)

![Enumeração: SID, usuários por SID e fim da execução](images/16-enum4linux-sid-fim.png)

**Para quem está começando:** anote os nomes de usuário que aparecerem. São os primeiros da lista da próxima etapa. Se a enumeração não retornar nada, volte ao Nmap e confirme se as portas 139/445 estão `open` — não se ataca porta fechada.

#### Etapa 2 — Montar a lista de usuários

O arquivo é [`wordlists/users-corp.txt`](wordlists/users-corp.txt), montado a partir da enumeração: os 35 usuários confirmados pelo enum4linux, mais os genéricos `admin`, `administrator` e `suporte` — 38 linhas no total. Regras:

1. Os 35 usuários confirmados pela enumeração, mais os genéricos `admin`, `administrator` e `suporte` — a lista final fica em ordem alfabética por causa do `sort -u`.
2. Um usuário por linha, sem espaços no fim.
3. Confira sempre antes de usar:

```bash
# Conferir o conteúdo
cat wordlists/users-corp.txt

# Tirar duplicados e contar
sort -u wordlists/users-corp.txt -o wordlists/users-corp.txt
wc -l wordlists/users-corp.txt
# Esperado: 38
```

> O `sort -u` remove duplicados: se a lista tiver linhas repetidas, a contagem final fica menor que a inicial.

> Na execução, o teste usou uma lista curta: [`wordlists/smb_users.txt`](wordlists/smb_users.txt) (`user`, `msfadmin`, `service`) com [`wordlists/senhas.spray.txt`](wordlists/senhas.spray.txt) (`password`, `123456`, `Welcome123`, `msfadmin`) — 3 usuários × 4 senhas.

#### Etapa 3 — Password spraying

Diferentemente do brute force tradicional, o password spraying testa poucas senhas contra vários usuários, geralmente uma senha por vez: **poucas senhas, muitos usuários**. A execução pode ser mais lenta, mas ainda pode gerar alertas e evidências nos logs. A forma estrita é uma senha por execução:

```bash
medusa -h 192.168.56.102 -U wordlists/smb_users.txt -p msfadmin -M smbnt -t 4 -O resultado-spray.txt
```

Na execução deste laboratório, as 4 senhas foram testadas de uma vez, com a lista de senhas (`-P`):

```bash
# Lista curta (3 usuários) com 4 senhas — 12 combinações de uma vez
medusa -h 192.168.56.102 -U wordlists/smb_users.txt -P wordlists/senhas.spray.txt -M smbnt -t 4 -O resultado-spray.txt
```

> A diferença importa: com `-P` e uma lista de senhas, o Medusa testa todas as combinações entre usuários e senhas; com `-p` e uma senha só, cada execução é um spraying no sentido estrito — uma senha contra todos os usuários.

> 3 usuários × 4 senhas — 12 combinações, um único acerto:

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

![Resultado do teste de credenciais SMB](images/19-spraying-smb-account-found.png)

#### Etapa 4 — Validar com smbclient

O teste apontou, o smbclient confirma. Sem esta confirmação, o achado é só indício:

> **Ordem de execução:** a validação com `smbclient` foi executada antes do teste de credenciais, como confirmação independente da credencial já encontrada no FTP e no SSH. Na cadeia, ela é apresentada como etapa de validação porque é ela que confirma o acesso SMB.

```bash
# Listar os compartilhamentos já autenticado
smbclient -L 192.168.56.102 -U msfadmin

# Entrar em um compartilhamento retornado (só leitura no estudo)
smbclient //192.168.56.102/<SHARE> -U msfadmin
# Dentro: ls / get <arquivo> / exit
```

> **Listar não é entrar:** `smbclient -L` apenas enumera os compartilhamentos visíveis com aquela credencial — é o que foi executado e validado neste laboratório. Entrar em um compartilhamento (`smbclient //servidor/compartilhamento`) é outra operação, que abre o conteúdo do share.

O `smbclient -L` com `msfadmin` listou os compartilhamentos — `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin` (Home Directories) — confirmando o acesso SMB com a credencial:

![Validação SMB com smbclient](images/18-smbclient-validacao.png)

| Erro | Significado |
| --- | --- |
| `NT_STATUS_LOGON_FAILURE` | Credencial errada ou digitada com espaço |
| `NT_STATUS_ACCESS_DENIED` | Login ok, sem permissão naquele share |
| `NT_STATUS_CONNECTION_REFUSED` | SMB fechado ou VM desligada — confira o Nmap e a rede |

### Erros encontrados — e como resolver

| Erro | Causa | Solução |
| --- | --- | --- |
| `Configurações inválidas detectadas` / Nome "Não selecionado" | A rede host-only não existe no VirtualBox novo | Criar em *Arquivo → Gerenciador de Redes Hospedeiras → Criar*, com DHCP ligado |
| `comando não encontrado` e prompt `dquote>` parado ao criar a lista com `echo` | Aspa dupla sobrando no início do comando: o shell abre o prompt `dquote>` esperando o fechamento da aspa | `Ctrl+C` para sair e digitar de novo, sem a aspa no início |
| `no matching host key type found` ao logar por SSH | O OpenSSH 4.7 do alvo só oferece `ssh-rsa` e `ssh-dss`, desativados por padrão no cliente atual | `ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@<IP_ALVO>` |
| Dúvida sobre as VMs ficarem com o mesmo IP | DHCP distingue as máquinas pelo MAC | Cada VM normalmente recebe um IP diferente; confirmar com `ip a` em cada uma |

---

## ❓ Dúvidas que apareceram no caminho

*As dúvidas abaixo surgiram durante a execução do laboratório. São dúvidas comuns de quem está começando — e é normal tê-las.*

### As VMs ficam com o mesmo IP?

Não. O DHCP normalmente entrega um IP diferente para cada máquina, e distingue cada uma pelo endereço MAC — cada VM tem um MAC único. Neste laboratório, o Kali ficou com `192.168.56.101` e o Metasploitable com `192.168.56.102`. Depois de ligar as duas, confira com `ip a` em cada uma. Se os IPs forem diferentes, está certo.

### O que o Host-Only protege — e quais são seus limites?

Em grande parte, na configuração deste guia. Quando a VM usa exclusivamente Host-Only, ela se comunica com o host e com outras VMs da mesma rede virtual, sem acesso direto à internet por essa interface. O Metasploitable não ataca, apenas espera conexões. Isso não é uma garantia absoluta: a proteção depende das VMs estarem configuradas corretamente — outras interfaces (NAT, Bridge ou secundárias) e as regras do firewall do host mudam o cenário — e o `ss -tlnp` mostra apenas os sockets TCP em escuta, não toda a superfície do host. Antes de treinar, confira o que escuta em todas as redes (`0.0.0.0`) e feche o que não for necessário.

### O que é a porta 139?

É o NetBIOS Session Service, o serviço antigo de compartilhamento de arquivos do Windows. É da mesma família do 445: o 139 é o SMB por cima do NetBIOS (o jeito antigo) e o 445 é o SMB direto por TCP (o jeito atual). No Metasploitable 2 os dois aparecem abertos porque o Samba escuta nos dois.

### O que o `-sV` mostra, afinal?

Serviço e versão identificados pelo Nmap. Ele investiga cada porta examinada e tenta identificar o serviço e a versão, sem confiar só no número. Por exemplo, no Metasploitable ele mostra `OpenSSH 4.7p1` na 22 e `vsftpd 2.3.4` na 21. Um serviço em porta não padrão só é identificado se essa porta for examinada.

### O comando abriu um tal de `dquote>`. E agora?

É o shell esperando o fechamento de uma aspa. Ele não executa nada até fechar. Aperte `Ctrl+C` para sair e digite de novo. Neste laboratório, a causa foi uma aspa dupla sobrando no início do comando `echo` que criava a lista: com ela, o shell entendeu `"echo -e "` como se fosse o nome do comando — por isso o `comando não encontrado` — e abriu o prompt `dquote>` esperando a aspa fechar. Sem a aspa sobrando, o comando executou normalmente.

---

## 📝 Registro de resultados

| Serviço | Usuário | Senha encontrada | Método | Validado? |
| --- | --- | --- | --- | --- |
| FTP / 21 | msfadmin | msfadmin | Medusa | `ftp` — validado |
| SSH / 22 | msfadmin | msfadmin | Medusa | `ssh` — validado com login |
| SMB / 445 | msfadmin | msfadmin | Medusa SMBNT — teste de múltiplas credenciais (12 combinações) | Teste de credenciais + smbclient — validados |

Guarde junto (fora do repositório): saídas do Nmap, arquivos `resultado-*.txt` e as wordlists usadas. Sem eles, o resultado não é reproduzível. Os arquivos `resultado-*.txt` e `enum4_output.txt` estão no `.gitignore` e não vão para o repositório publicado.

> **Atenção:** a senha do laboratório é a padrão pública do Metasploitable 2 (`msfadmin / msfadmin`). O exercício é encontrá-la pelo ataque — não presumir o valor sem testar.

---

## 🛡️ Defesa e mitigação

| Ataque / técnica | Defesa |
| --- | --- |
| Brute force / dicionário | Senha longa e única, bloqueio progressivo, Fail2ban |
| Password spraying | MFA, senha corporativa sem termos óbvios, alerta por falhas distribuídas |
| Credential stuffing | Nunca reutilizar senha; gerenciador de senhas; MFA |
| Cracking offline (John — técnica complementar, não executada neste laboratório) | Hash lento (bcrypt/Argon2), senha longa |
| Enumeração SMB | Desativar sessão nula, restringir SMB por firewall |
| Conta padrão | Trocar/remover contas de fábrica na instalação |
| FTP / Telnet | Desativar; usar SFTP/SSH com chaves |

---

## 📚 Conclusão e aprendizados

- **A rede Host-Only precisa ser criada manualmente no VirtualBox atual.** Sem ela, o campo Nome fica "Não selecionado" e a configuração trava. Montar o ambiente faz parte do laboratório, não é um detalhe.
- **Uma aspa a mais impede o comando de executar.** O shell abre o prompt `dquote>` e espera o fechamento da aspa. A saída é `Ctrl+C`, e a correção é digitar o comando sem a aspa sobrando.
- **O Medusa tem limitações em formulários web.** O módulo `-M http` serve para HTTP Basic Auth, NTLM e Digest, e não processa formulários de login — para formulários existe o módulo separado `-M web-form`, que exige configurar os parâmetros da requisição e da resposta esperada. Por isso o ataque web não faz parte deste laboratório. A aula extra do curso sobre limitações do Medusa e a descrição do desafio mencionam essa limitação e os falsos-positivos que ela gera.
- **A lista decide o resultado.** Se a senha certa não está na lista, nenhuma ferramenta a encontra. Conferir a lista com `cat` antes de atacar evita rodar o ataque inteiro em vão.
- **Documentar durante a execução, não depois.** Comandos, saídas e erros anotados na hora tornam o resultado reproduzível e o relatório fiel ao que foi feito.
- **O isolamento protege o laboratório.** Em Host-Only, com as VMs usando exclusivamente essa rede, o alvo não tem acesso direto à internet por essa interface, e o treino acontece sem expor outros dispositivos — desde que as VMs estejam configuradas corretamente.

**Status:** laboratório concluído — FTP, SSH e cadeia SMB executados e validados.

---

## 📁 Estrutura do repositório

```
.
├── README.md                    # Este guia
├── .gitignore                   # Ignora arquivos gerados e de sistema
├── wordlists/
│   ├── users.txt                # Usuários do laboratório
│   ├── senhas.txt               # Senhas do laboratório
│   ├── users-corp.txt           # Usuários para a cadeia SMB (lista completa, 38 linhas)
│   ├── smb_users.txt            # Usuários usados no teste de credenciais (3 linhas)
│   └── senhas.spray.txt         # Senhas usadas no teste de credenciais (4 linhas)
└── images/
    ├── 01-rede-host-only-nome-nao-selecionado.png  # Erro ao configurar o Host-Only
    ├── 02-ips-kali-e-metasploitable.png            # IPs confirmados com ifconfig
    ├── 03-ftp-manual-login.png                     # Teste manual de FTP: login incorreto e login com msfadmin
    ├── 04-criacao-das-wordlists-e-medusa-ftp.png   # Criação das listas e comando Medusa
    ├── 05-medusa-ftp-account-found.png             # Resultado: ACCOUNT FOUND [SUCCESS]
    ├── 06-nmap-servicos-e-versoes.png              # Tabela completa do Nmap
    ├── 07-ip-metasploitable-ifconfig.png           # IP do Metasploitable confirmado
    ├── 08-rede-host-only-vboxnet0.png              # Adaptador 1 em Host-Only com vboxnet0
    ├── 09-gerenciador-redes-vboxnet0.png           # vboxnet0 criado no Gerenciador de Redes
    ├── 10-enum4linux-inicio.png                    # Enumeração: início e informações do alvo
    ├── 11-enum4linux-nbtstat-sessao.png            # Enumeração: Nbtstat, sessão nula e SO
    ├── 12-enum4linux-usuarios.png                  # Enumeração: lista de usuários
    ├── 13-enum4linux-usuarios-rids.png             # Enumeração: usuários com RIDs
    ├── 14-enum4linux-shares-politica.png           # Enumeração: shares e política de senha
    ├── 15-enum4linux-politica-grupos.png           # Enumeração: política de senha e grupos
    ├── 16-enum4linux-sid-fim.png                   # Enumeração: SID e fim da execução
    ├── 17-medusa-ssh-account-found.png             # Resultado do Medusa contra SSH
    ├── 18-smbclient-validacao.png                  # Validação SMB com smbclient
    ├── 19-spraying-smb-account-found.png           # Resultado do teste de credenciais SMB
    └── 20-ssh-login-validacao.png                  # Validação SSH com login
```

> Nota: as imagens 01, 02, 04 e 05 foram recriadas digitalmente a partir das fotos originais do laboratório, com o mesmo conteúdo — comandos, saídas e IPs idênticos aos registrados. As imagens 03, 06, 17, 18, 19 e 20 são prints de tela feitos no laboratório. As imagens 07 a 16 também são prints de tela feitos no laboratório (07: `ifconfig` do Metasploitable; 08 e 09: telas do VirtualBox; 10 a 16: enumeração com enum4linux). As fotos originais foram preservadas.

---

## 📌 Fechamento

Ferramenta muda, método fica. **Reconhecer, listar, testar, validar, registrar e defender** — nesta ordem, em qualquer cenário de laboratório.

Este guia foi escrito durante o aprendizado e permanece aberto: cada dúvida nova que surgir no caminho pode virar uma seção nova. Se ele ajudar a montar o laboratório ou a esclarecer um passo que parecia confuso, já cumpriu o seu papel.

---

## 📚 Referências

- IANA — Service Name and Transport Protocol Port Number Registry: https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml
- Medusa — Foofus Networks: http://www.foofus.net/jmk/medusa/medusa.html
- Nmap — Nmap Reference Guide: https://nmap.org/book/
- Metasploitable 2 — Rapid7 Documentation: https://docs.rapid7.com/metasploit/metasploitable-2/
- Kali Linux: https://www.kali.org/
- VirtualBox: https://www.virtualbox.org/
- OpenSSH 8.8 — notas da versão (desativação do `ssh-rsa` com SHA-1 por padrão): https://www.openssh.com/txt/release-8.8
- DIO — Desafio "Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux", bootcamp Santander — Cibersegurança do Zero à Prática: https://web.dio.me/lab/criando-um-ataque-de-brute-force-de-senhas-com-medusa-e-kali-linux/learning/f43c7f6d-87fa-4f84-9471-a3dc3cc6fac7?back=/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica
