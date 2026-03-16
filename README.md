# Laboratório de Configuração Segura de SSH (Hardening)

Este repositório contém o passo a passo de um laboratório de infraestrutura focado na configuração e endurecimento (hardening) do protocolo SSH entre máquinas virtuais Linux (Ubuntu Server) em ambiente QEMU/KVM.

## 📋 Objetivos do Lab
* Instalação e verificação do serviço SSH.
* Geração de pares de chaves criptográficas (Ed25519).
* Distribuição automatizada de chaves públicas.
* Desativação de autenticação por senha (Hardening).
* Bloqueio de acesso direto ao usuário Root.

---

## 🛠️ Tecnologias Utilizadas
* **VM Servidor:** Ubuntu Server 24.04 LTS
* **VM Cliente 01:** Ubuntu Server 24.04 LTS
* **VM Cliente 02 (Tentativa negada de login com senha):** Kali Linux
* **Virtualização:** QEMU/KVM (Virt-Manager)

---

## 🚀 Execução do Projeto

### 1. Instalação e verificação do SSH(Faça esse processo na máquina que você queira acessar via SSH)
Para instalar o serviço SSH vamos seguir os seguintes comandos:
```
sudo apt update
sudo apt install openssh-server -y
```
Pós instalação verifique se o serviço está ativo com o seguinte comando:
```
sudo systemctl status ssh
```
O serviço tem que constar como "active(running)" como no exemplo da screenshot abaixo:

**Status do SSH no Servidor:**
![Status do SSH](screenshots/ssh-status.png)

Isso mostra que o serviço está ativo, caso não estiver assim, rode os seguintes comandos:
```
# Isso inicia manualmente o SSH.
sudo systemctl start ssh

# Isso faz com que o SSH inicie junto com o sistema.
sudo systemctl enable ssh
```

### 2. Geração e Gerenciamento de Chaves(Faça esse processo na sua máquina)
 Vamos gerar um par de chaves utilizando o algoritmo **ED25519**, que é mais atual e seguro, rode os seguintes comandos:
```
ssh-keygen -t ed25519 -C "seu_email@exemplo.com"
```
"-t ed25519" define tipo de chave.

'-C "seu_email@exemplo.com" ' é um comentário para identificar a chave.

Após gerar as chaves vamos verificar se de tudo certo com o seguinte comando:
```
ls ~/.ssh
```
Esse comando lista as chaves criadas, segue o exemplo da screenshot abaixo:

**Listagem de chaves geradas:**
![Lista de Chaves](screenshots/list-ssh-key.png)

A chave com final `.pub` é sua chave pública e ela que vamos utilizar e pode ser utilizada em outros serviços, a outra sem o final `.pub` é sua chave privada(NÃO COMPARTILHE ESSA CHAVE COM NINGUÉM)

### 3. Autenticação sem Senha(Faça esse processo na sua máquina)
Agora vamos enviar a chave SSH para a máquina que queremos acessar com o seguinte comando:
```
ssh-copy-id usuario_server@ip_do_server
```
"usuario_server" substitua pelo usuário da máquina que você queira acessar.
"ip_do_server" substitua pelo IP da máquina que você queira acessar.

Agora após enviar a chave tente o acesso com a SSH-key com o seguinte comando:
```
ssh usuario_server@ip_do_server
```
Após confirmar o comando o login tem que ser direto como na screenshot abaixo:

**Acesso realizado com sucesso via chave:**
![Acesso com Chave](screenshots/acess-ssh-key.png)

### 4. Hardening (Faça esse processo na máquina que você queira acessar via SSH)
Agora elevar o nível de segurança vamos desabilitar o acesso por senha e deixar somente o acesso via SSH-key, rode o seguinte comando:
```
sudo nano /etc/ssh/sshd_config
```

vamos realizar as seguintes alterações no arquivo `/etc/ssh/sshd_config` do servidor:
* `PasswordAuthentication no`: Impede qualquer tentativa de login por senha.
* `PermitRootLogin no`: Impede o acesso direto como superusuário.
* `PermitEmptyPasswords no`: Impede o acesso com usuários que não possuam senha.
* `KbdInteractiveAuthentication no`: Desativa login interativo via teclado
* `UsePAM no`: Desativa o PAM(Pluggable Authentication Modules) no SSH.
* `X11Forwarding no`: Impede redirecionamento gráfico via SSH.
*  Vamos adicionar uma tag no final do arquivo  `AuthenticationMethods publickey `: Isso define que o método de acesso seja via chave SSH 

Após todas as alterações reinicie o SSH:
```
sudo systemctl restart ssh
```


**ATENÇÂO:** remova o "#" na frente das tags que fizemos alterações para elas funcionarem, pois o "#" faz com elas fiquem como comentários.

### 5. Validação de Segurança
Para testar se o bloqueio de senha estava funcionando, eu tentei acessar o servidor através de uma VM Kali Linux que não possuía a chave autorizada. O servidor recusou a conexão imediatamente, nem chegando a pedir a senha.

**Tentativa de acesso negada (Somente chave pública permitida):**

![Acesso Negado](screenshots/denied-ssh-login-password.png)

---

## 📝 Conclusão
O laboratório demonstra como a transição do modelo de "Senha" para "Chave Pública" mitiga ataques de força bruta e eleva o padrão de segurança do SSH.

---
**Desenvolvido para fins de estudo em Administração de Sistemas Linux.**

