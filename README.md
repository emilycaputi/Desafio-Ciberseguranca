# Simulação de Testes de Autenticação com Medusa (Kali Linux + Metasploitable 2)

Projeto prático do desafio de cibersegurança da DIO, usando **Kali Linux** e **Metasploitable 2** em rede **Host-Only** no VirtualBox para validar testes controlados de autenticação via **Medusa** (`-t 1`) em **SSH**, **FTP** e **SMB** (`smbnt`).

> **Aviso ético e de escopo:** Execução restrita a laboratório local isolado (Host-Only), sem exposição externa.

## Arquitetura

| Componente | Função | Endereço / Rede |
| :--- | :--- | :--- |
| **Kali Linux** | Auditoria / execução (Medusa v2.3) | Rede Host-Only (VirtualBox) |
| **Metasploitable 2** | Alvo vulnerável (SSH, FTP, SMB) | `192.168.56.101` (Host-Only) |

## Resumo dos Testes e Evidências

* **SSH (`-M ssh`):** falha controlada com `S123456n` e acesso validado com `msfadmin` — `images/ssh-teste.png`
* **FTP (`-M ftp`):** acesso validado com `msfadmin` — `images/ftp-teste.png`
* **SMB (`-M smbnt`):** acesso validado com `msfadmin` (`ADMIN$`), além do registro de falha ao usar *process substitution* (`<(...)`) — `images/smb-teste.png`

## Documentação Complementar

* Comandos e logs completos: [`notes/command.md`](notes/command.md)
* Adaptação do escopo e medidas de mitigação: [`notes/notasFinais.md`](notes/notasFinais.md)

## Estrutura do Repositório

```text
.
├── README.md
├── images/
│   ├── ssh-teste.png
│   └── ftp-teste.png
└── notes/
    ├── command.md
    └── notasFinais.md
