# Cursos Solyd — Projetos de Segurança da Informação

Repositório **feito de forma totalmente educacional** que reúne **todos os projetos
que eu for desenvolvendo no curso de Segurança da Informação da
[Solyd](https://solyd.com.br/)**.

Este repositório começou com o nome `TCP`, porque o primeiro projeto foi um servidor
e cliente TCP. Como a ideia agora é guardar tudo o que eu fizer no curso, ele foi
renomeado para **Cursos Solyd**. Cada curso/módulo que eu concluir vira uma pasta
nova dentro de `Projetos Solyd/`.

> ⚠️ **Aviso**
> Todo o código aqui tem **fins exclusivamente educacionais** e de estudo pessoal.
> As funcionalidades (incluindo o cliente SSH e o exemplo de *reverse shell*) devem
> ser usadas **apenas em máquinas e redes próprias ou em ambientes de laboratório
> com autorização**. Usar isso contra sistemas de terceiros sem permissão é ilegal.

## Módulos

| Módulo | Status | Conteúdo |
|---|---|---|
| [Fundamentos de Redes para Pentesters](Projetos%20Solyd/Fundamentos%20de%20Redes%20para%20Pentesters) | ✅ Feito | Sockets TCP, UDP e cliente SSH em Python e C |

> À medida que eu for avançando no curso, novos módulos aparecem aqui.

## Estrutura do projeto

```
cursos solyd/
└── Projetos Solyd/
    └── Fundamentos de Redes para Pentesters/
        ├── SERVER TCP/
        │   ├── server_tcp.py   # Servidor TCP que aceita uma conexão e troca mensagens
        │   ├── client_tcp.py   # Cliente TCP que conecta e envia uma requisição crua
        │   ├── server_tcp.c    # Versão em C do servidor TCP
        │   └── client.c        # Versão em C do cliente TCP
        ├── UDP/
        │   └── client_udp.py   # Cliente UDP que envia/recebe datagramas
        └── SSH/
            ├── ssh_client.py   # Cliente SSH (paramiko) com modo texto e reverse shell
            └── ssh_client.c    # Versão em C do cliente SSH
```

## O que foi feito até agora

### Fundamentos de Redes para Pentesters

Estudo na prática de como funcionam os protocolos de rede e a programação de
*sockets* (em Python e em C). O objetivo não é criar uma ferramenta de produção, e
sim entender o que acontece "por baixo" quando dois computadores conversam pela
rede.

**TCP (`SERVER TCP/`)**
- **`server_tcp.py`** — cria um socket `SOCK_STREAM`, faz `bind` na porta `4433`,
  escuta (`listen`) e aceita (`accept`) uma conexão. Depois entra em um laço
  recebendo (`recv`) e enviando (`send`) mensagens com o cliente.
- **`client_tcp.py`** — cria um socket TCP, conecta no servidor e envia um cabeçalho
  HTTP cru só para observar a troca de bytes na conexão.
- **`server_tcp.c` / `client.c`** — as mesmas ideias reescritas em C, usando
  Winsock no Windows e sockets POSIX no Linux.

**UDP (`UDP/`)**
- **`client_udp.py`** — usa um socket `SOCK_DGRAM` para enviar datagramas com
  `sendto` e recebê-los com `recvfrom`, mostrando como o UDP funciona **sem
  conexão** (diferente do TCP).

**SSH (`SSH/`)**
- **`ssh_client.py`** — cliente SSH usando a biblioteca `paramiko`. Pede host,
  usuário e senha, conecta e oferece dois modos:
  1. **Free Texting** — executar comandos no servidor remoto interativamente.
  2. **Reverse Shell** — exemplo de estudo de *reverse shell* com `netcat`.
- **`ssh_client.c`** — versão em C (em andamento).

## Como executar

Requisitos: Python 3 e, para o cliente SSH, a biblioteca `paramiko`.

```bash
# criar/ativar o ambiente virtual (opcional)
python -m venv venv
# instalar a dependência do SSH
pip install paramiko
```

Exemplo com TCP (em dois terminais):

```bash
cd "Projetos Solyd/Fundamentos de Redes para Pentesters/SERVER TCP"
# terminal 1
python server_tcp.py
# terminal 2
python client_tcp.py
```

## O que eu aprendi

- A diferença prática entre **TCP** (orientado a conexão, confiável, com
  `listen`/`accept`) e **UDP** (sem conexão, baseado em datagramas com
  `sendto`/`recvfrom`).
- Como criar **sockets** do zero: escolher família de endereço (`AF_INET`, IPv4) e
  tipo de socket (`SOCK_STREAM` para TCP, `SOCK_DGRAM` para UDP).
- O ciclo de vida de uma conexão TCP: `bind` → `listen` → `accept` → `recv`/`send`
  → `close`.
- Como os dados trafegam como **bytes** e a necessidade de fazer `encode`/`decode`
  (UTF-8) ao enviar e receber texto.
- A estrutura de uma **requisição HTTP crua**, enviando o cabeçalho manualmente
  pelo socket.
- Como usar a biblioteca **`paramiko`** para automatizar conexões **SSH** e
  executar comandos remotos com `exec_command`, lendo `stdout` e `stderr`.
- O conceito de **reverse shell** e por que ele é relevante em segurança da
  informação — entendendo o funcionamento para poder **defender** sistemas.
- A importância de **tratar erros** (`try/except`) e de fechar conexões corretamente.
