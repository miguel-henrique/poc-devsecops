# Branch Secure-Fix (Checkov passando)

Este guia documenta a branch de correção que contrasta com a branch vulnerável.

Objetivo:
- Restaurar o baseline de hardening em Dockerfiles.
- Reforçar menor privilégio no runtime definido por IaC.
- Mostrar o gate do Checkov aprovado antes do provisionamento.

## O que foi corrigido

1. Dockerfiles
- app/backend/Dockerfile
  - usuário não-root restaurado (`appuser`)
  - `HEALTHCHECK` restaurado
- app/frontend/Dockerfile
  - usuário não-root restaurado (`nginx`)
  - `HEALTHCHECK` restaurado

2. Terraform (docker_container)
- terraform/modules/backend/main.tf: `privileged = false`
- terraform/modules/database/main.tf: `privileged = false`
- terraform/modules/frontend/main.tf: `privileged = false`

## Como validar

```bash
./dev-up.sh
```

Resultado esperado:
- Checkov passa e o fluxo prossegue para `terraform apply`.

## Narrativa sugerida para apresentação

1. Rodar branch vulnerável e mostrar bloqueio fail-fast.
2. Trocar para secure-fix e rodar novamente.
3. Mostrar o mesmo gate aprovando após correções de hardening e privilégio mínimo.
