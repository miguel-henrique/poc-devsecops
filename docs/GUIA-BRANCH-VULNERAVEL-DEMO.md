# Branch de Demo Insegura (Checkov bloqueando)

Este guia descreve as vulnerabilidades intencionais adicionadas para demonstração acadêmica de DevSecOps, IaC e fail-fast.

Objetivo da branch:
- Fazer o gate do Checkov falhar de forma previsível.
- Interromper o fluxo antes do provisionamento (shift-left).
- Explicar de forma didática por que cada configuração é insegura.

## Como executar a demo

1. Garanta que você está na branch insegura.
2. Rode:

```bash
./dev-up.sh
```

3. O processo deve parar na etapa de análise estática com saída de bloqueio.

Para comparação (sem gate):

```bash
./dev-up.sh --skip-checkov
```

## Vulnerabilidades introduzidas

### 1) Containers executando como root (Dockerfile hardening quebrado)

- Arquivos:
	- `app/frontend/Dockerfile`
	- `app/backend/Dockerfile`
- Mudança:
	- Frontend com `USER root`.
	- Backend sem usuário não-root explícito.
- Risco:
	- Maior impacto em caso de comprometimento do processo dentro do container.
	- Aumenta superfície para escalonamento e abuso de permissões.
- Efeito esperado no Checkov:
	- Falhas relacionadas a execução como root e ausência de usuário dedicado.

### 2) Remoção de HEALTHCHECK nos Dockerfiles

- Arquivos:
	- `app/frontend/Dockerfile`
	- `app/backend/Dockerfile`
- Mudança:
	- Instruções `HEALTHCHECK` removidas.
- Risco:
	- Menor observabilidade e detecção tardia de serviços degradados.
	- Orquestração sem sinal claro de liveness/readiness.
- Efeito esperado no Checkov:
	- Falhas de baseline de hardening por ausência de `HEALTHCHECK`.

### 3) Containers privilegiados no Terraform (IaC insegura)

- Arquivos:
	- `terraform/modules/backend/main.tf`
	- `terraform/modules/database/main.tf`
	- `terraform/modules/frontend/main.tf`
- Mudança:
	- `privileged = true` nos recursos `docker_container`.
- Risco:
	- Quebra do princípio de menor privilégio.
	- Aumenta potencial de escape de container e impacto lateral no host.
- Efeito esperado no Checkov:
	- Achados de configuração insegura em recursos de runtime container.

## Melhoria de saída para demonstração

- Arquivos:
	- `scripts/dev-up.sh`
	- `scripts/dev-up-logs.sh`
- Mudança:
	- Adicionado bloco visual de bloqueio quando o Checkov falha.
- Benefício para a apresentação:
	- Mostra claramente o gate de segurança impedindo o deploy.
	- Reforça a narrativa de fail-fast e shift-left.

## Como voltar para o estado seguro

Reverter as mudanças abaixo:
- Restaurar usuário não-root e `HEALTHCHECK` nos Dockerfiles.
- Definir `privileged = false` nos módulos Terraform.

Depois validar:

```bash
make checkov
./dev-up.sh
```

## Observação metodológica (monografia)

Esta branch foi construída para experimentação controlada. Em ambiente real:
- não manter configurações inseguras persistentes;
- reforçar políticas por pre-commit e CI;
- combinar scanner de misconfiguration (Checkov) com scanner de segredos (por exemplo, GitGuardian/gitleaks) e revisões de código.
