# Simulação de Testes de Autenticação com Medusa (Kali Linux + Metasploitable 2)

Projeto prático desenvolvido para o desafio de cibersegurança da DIO, utilizando **Kali Linux** e **Metasploitable 2** em rede **Host-Only** no VirtualBox para validar testes controlados de autenticação via **Medusa** em **SSH**, **FTP** e **SMB** (`smbnt`), além de registrar limitações observadas e medidas de mitigação.

> **Aviso ético e de escopo:** Todos os testes foram executados exclusivamente em laboratório local isolado (rede Host-Only), sem exposição externa ou autorização fora do ambiente controlado.

---

## Arquitetura do Laboratório

| Componente | Função | Endereço / Rede |
| :--- | :--- | :--- |
| **Kali Linux** | Máquina atacante / auditoria (Medusa v2.3) | Rede Host-Only (VirtualBox) |
| **Metasploitable 2** | Alvo vulnerável (SSH, FTP, SMB) | `192.168.56.101` (Host-Only) |

---

## Execução dos Testes (Medusa)

Todos os comandos foram executados a partir do terminal do Kali Linux contra `192.168.56.101` com `-t 1` para manter o controle da taxa de requisições.

### 1. SSH (`-M ssh`) — Validação negativa e positiva

* **Tentativa inválida (controle de falha):**
  ```bash
  medusa -h 192.168.56.101 -u msfadmin -p S123456n -M ssh -t 1
