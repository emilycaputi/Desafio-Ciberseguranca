# Notas Finais — Desafio de Cibersegurança

## Adaptação do Escopo

O desafio prevê flexibilidade na escolha dos cenários. Neste laboratório foram cobertos **SSH**, **FTP** e **SMB** no **Metasploitable 2**.

## Medidas de Mitigação

* **Credenciais e autenticação:** eliminar senhas padrão, exigir políticas de complexidade/rotação e priorizar autenticação por chave SSH (desativando login por senha quando aplicável).
* **Detecção e bloqueio:** aplicar *rate limiting*, bloqueio temporário de conta e ferramentas como **Fail2ban** ou **IDS/IPS** para identificar repetição de falhas.
* **Superfície de ataque:** desativar ou segmentar protocolos legados/inseguros (como FTP em texto claro e versões antigas de SMB), restringindo acesso administrativo por VPN ou *allowlist* de IP.
* **Monitoramento:** centralizar logs de autenticação (`auth.log`, eventos SMB/FTP) com alertas para picos de `ACCOUNT CHECK` / falhas consecutivas.
