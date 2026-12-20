# Auditoria de Segurança com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO), com o objetivo de estudar técnicas de auditoria de segurança, reconhecimento de serviços e análise de autenticação em um ambiente controlado.

## Objetivos

- Configurar um laboratório utilizando máquinas virtuais.
- Identificar serviços de rede com Nmap.
- Conhecer e utilizar a ferramenta Medusa.
- Criar wordlists para fins educacionais.
- Compreender os riscos de senhas fracas.
- Estudar medidas de prevenção contra ataques de força bruta.

## Ambiente utilizado

| Ferramenta | Descrição |
|---|---|
| Kali Linux | Sistema operacional para auditoria |
| Metasploitable 2 | Máquina virtual vulnerável |
| VirtualBox | Virtualização |
| Nmap | Reconhecimento de serviços |
| Medusa 2.2 | Ferramenta de auditoria de autenticação |

## Configuração de rede

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.104 |
| Metasploitable 2 | 192.168.56.101 |

A comunicação entre as máquinas foi validada utilizando o comando:

```bash
ping -c 4 192.168.56.101
```

O resultado apresentou quatro pacotes recebidos e nenhuma perda.

## Reconhecimento de serviços

Foi realizada uma varredura utilizando:

```bash
nmap -sV 192.168.56.101
```

Foram identificados serviços como FTP, SSH, Telnet, HTTP, SMB, MySQL e PostgreSQL.

O resultado completo está disponível em `reconhecimento.txt`.

## Medusa

Foi instalada e verificada a versão 2.2 do Medusa:

```bash
medusa -V
```

O módulo FTP foi consultado utilizando:

```bash
medusa -M ftp -q
```

O módulo foi reconhecido corretamente, demonstrando sua disponibilidade para auditorias de autenticação FTP.

## Wordlist

Foram criadas listas de senhas fictícias para estudos em laboratório.

Os arquivos estão disponíveis no diretório:

`wordlist/`

## Evidências

As capturas de tela serão organizadas no diretório:

`images/`

## Medidas de prevenção

- Utilizar senhas fortes e exclusivas.
- Implementar políticas de bloqueio após tentativas consecutivas.
- Utilizar autenticação multifator.
- Monitorar tentativas de autenticação.
- Desabilitar serviços desnecessários.
- Manter sistemas e serviços atualizados.
- Preferir protocolos seguros, como SFTP e SSH.

## Conclusão

O projeto permitiu compreender a configuração de um ambiente de auditoria, o reconhecimento de serviços de rede e a utilização inicial do Medusa.

A prática demonstrou a importância de identificar serviços expostos, avaliar mecanismos de autenticação e aplicar medidas preventivas para reduzir riscos de acesso não autorizado.

**Projeto desenvolvido para fins educacionais em ambiente virtual isolado.**
