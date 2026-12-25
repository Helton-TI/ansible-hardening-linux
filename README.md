# Ansible — Hardening de Servidor Linux

Playbook Ansible que aplica hardening básico em servidor Linux de forma idempotente:
- atualização de pacotes;
- SSH sem login root e sem autenticação por senha (só chave);
- fail2ban instalado e habilitado.

## Uso
```bash
# ajuste inventory/hosts.ini com seu servidor
ansible-playbook playbooks/hardening.yml
```

## Tecnologias
Ansible, Linux, SSH, segurança da informação, automação.
