# Laboratório de Auditoria de Autenticação com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte do desafio **Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**, da plataforma DIO.

O objetivo é demonstrar, em um ambiente controlado, os riscos associados a credenciais fracas ou padrão, utilizando ferramentas de auditoria de segurança.

## Tecnologias utilizadas

- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Medusa 2.3
- Nmap

## Ambiente de laboratório

O laboratório utiliza duas máquinas virtuais:

| Máquina | Endereço IP observado | Função |
|---|---|---|
| Kali Linux | 192.168.56.101 | Máquina de auditoria |
| Metasploitable 2 | 192.168.56.102 | Ambiente vulnerável de testes |

Os endereços apresentados correspondem às máquinas utilizadas durante os testes.

O laboratório deve operar em uma rede isolada, sem exposição da máquina vulnerável à internet ou a dispositivos externos ao ambiente de testes.

## Testes realizados

### 1. Verificação de conectividade

Foi realizado um teste de comunicação entre o Kali Linux e o Metasploitable 2 utilizando:

```bash
ping -c 4 192.168.56.102
```

**Resultado:** quatro pacotes enviados, quatro recebidos e nenhuma perda.

### 2. Identificação de serviços com Nmap

Comando executado:

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102
```

Serviços identificados:

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 | SMB | Samba smbd 3.X–4.X |
| 445 | SMB | Samba smbd 3.X–4.X |

### 3. Teste de autenticação com Medusa

Foi utilizado o Medusa 2.3 para testar combinações de credenciais no serviço SMB do Metasploitable 2.

O resultado observado indicou autenticação bem-sucedida com as credenciais padrão `msfadmin` / `msfadmin`.

O retorno apresentado pela ferramenta incluiu:

`SUCCESS (ADMIN$ - Access Allowed)`

Esse resultado demonstra o risco de manter credenciais conhecidas em serviços de rede. A mensagem não constitui, isoladamente, comprovação de controle administrativo completo do sistema.

## Análise de segurança

Os resultados demonstram a importância de:

- Substituir credenciais padrão antes de colocar serviços em produção.
- Utilizar senhas fortes e exclusivas.
- Implementar limitação de tentativas de autenticação.
- Monitorar tentativas repetidas de acesso.
- Restringir serviços de rede a usuários e máquinas autorizados.
- Atualizar softwares e reduzir a exposição de serviços desnecessários.


## Evidências

### 1. Teste de autenticação com Medusa
![Teste com Medusa](01-teste-medusa.webp.png)

### 2. Versão do Medusa
![Versão do Medusa](02-versao-medusa.webp.png)

### 3. Varredura de serviços com Nmap
![Varredura com Nmap](03-varredura-nmap.webp.webp)


## Conclusão

O laboratório permitiu praticar conceitos de virtualização, redes Linux, identificação de serviços e auditoria de autenticação.

A atividade demonstrou como credenciais padrão podem comprometer a segurança de serviços e reforçou a importância da aplicação de medidas preventivas.

## Aviso ético

Todos os procedimentos descritos destinam-se exclusivamente a ambientes próprios ou expressamente autorizados para testes de segurança.
