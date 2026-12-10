# Security Policy

## 1. Escopo / Scope

Este repositório é um acervo de pesquisa documental de fontes abertas (OSINT). Não opera serviços clínicos, APIs de terceiros ou infraestrutura da Apple. Não representa as organizações estudadas.

## 2. Versões suportadas / Supported Versions

| Componente | Política |
| --- | --- |
| Branch main | Referência documental atual |
| Revisões históricas | Preservadas para rastreabilidade |
| Software executável | Não há produto executável mantido neste acervo |

Não são prometidos prazos de suporte ou atualizações de segurança.

## 3. Proteção de informações

- Não publicar dados pessoais, prontuários, credenciais, tokens, chaves privadas ou material confidencial.
- Evitar identificação pessoal desnecessária nos documentos.
- Utilizar fontes públicas e referências verificáveis.
- Distinguir evidências, declarações de terceiros, hipóteses e limitações.
- Não realizar testes intrusivos em sistemas de terceiros sem autorização expressa.

## 4. Comunicação responsável / Reporting a Vulnerability

Para problemas de segurança deste repositório, utilize o recurso de reporte privado do GitHub, se habilitado: [Security](../../security). Não publique segredos ou detalhes exploráveis em issues públicas. Caso o canal privado não esteja disponível, não envie informações sensíveis por canais públicos.

Problemas em serviços de terceiros devem ser encaminhados aos respectivos mantenedores pelos canais oficiais. Para produtos Apple, consulte [Apple Security Research](https://security.apple.com/).

Correções documentais não sensíveis podem ser apresentadas por issue, quando disponível. Não há compromisso de prazo de resposta.

## 5. Triagem e tratamento

```mermaid
flowchart TD
 A[Recebimento de relato] --> B[Classificação e escopo]
 B --> C{Pertence ao acervo?}
 C -->|Sim| D[Verificar evidência e impacto]
 C -->|Não| E[Orientar canal oficial do responsável]
 D --> F[Correção ou contenção quando aplicável]
 F --> G[Registrar revisão sem expor dados sensíveis]
```

Fluxo proposto de tratamento, não garantia de serviço de resposta a incidentes.

## 6. Integridade e publicação

Registrar fontes, datas e versões; revisar conteúdo antes da publicação; evitar alegações não verificadas; preservar histórico de alterações. Se houver exposição de segredo, revogar ou rotacionar a credencial e avaliar remoção do histórico, pois apagar o arquivo atual não elimina cópias anteriores.

## 7. Limitações

O repositório é público. Esta política não garante anonimato, ausência de riscos, conformidade certificada ou auditoria independente. Metadados de commits podem identificar seus autores. A política não autoriza acesso a sistemas de terceiros.

[Índice de pesquisas](./pesquisas/index.md) · [Página principal](./README.md)
