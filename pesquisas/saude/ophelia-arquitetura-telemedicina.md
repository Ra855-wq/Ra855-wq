# Ophelia Health — arquitetura assistencial de telemedicina

Data: 2026-12-10. Estudo documental impessoal, sem endosso comercial ou recomendação clínica.

## 1. Leitura do diagrama SVG fornecido

O diagrama organiza o transtorno por uso de opioides (OUD) em três eixos: apoio e campanhas (855-HOW-TO-QUIT), tratamento digital (Ophelia e Workit Health) e pesquisa e dados (Opioid Data Lab/Codelists). API Evangelist aparece como catalogador independente de Workit Health. A disposição visual não comprova subordinação, integração de sistemas ou transferência de dados entre entidades.

```mermaid
flowchart TD
 OUD[Transtorno por uso de opioides] -.-> A[Apoio e campanhas]
 OUD -.-> B[Tratamento digital]
 OUD -.-> C[Pesquisa e dados]
 A -.-> D[855-HOW-TO-QUIT]
 B -.-> E[Ophelia Health]
 B -.-> F[Workit Health]
 C -.-> G[Opioid Data Lab]
 H[API Evangelist] -->|Catalogação independente| F
```

Linhas pontilhadas representam agrupamento temático, não relações contratuais.

## 2. Ophelia e telemedicina

Ophelia apresenta-se como prestadora de cuidado remoto para transtorno por uso de opioides nos Estados Unidos, com avaliação profissional, acompanhamento e tratamento medicamentoso quando indicado. O modelo assistencial de referência pode ser organizado em entrada digital e elegibilidade, consulta remota, plano terapêutico, coordenação de prescrição e farmácia e seguimento longitudinal. A buprenorfina/naloxona é uma opção de tratamento sob avaliação clínica. Este texto não estabelece posologia nem critérios individuais de prescrição.

## 3. Arquitetura funcional de referência (proposta analítica, não backend confirmado)

| Camada | Função esperada |
|---|---|
| Interface | Cadastro, agendamento, comunicação e consultas |
| Identidade e consentimento | Autenticação, autorização por função e registro de consentimentos |
| Assistência | Avaliação clínica, prontuário, plano e acompanhamento |
| Integrações | Farmácias, prescrição eletrônica e fontes pagadoras quando aplicável |
| Governança | Auditoria de acessos, retenção, privacidade e segurança |
| Pesquisa | Indicadores agregados e análise sob governança apropriada |

Controles recomendados para um sistema de referência: criptografia em trânsito e repouso, privilégio mínimo, autenticação multifator, segregação de dados, trilhas de auditoria, gestão de incidentes e minimização de dados. Interoperabilidade via HL7 FHIR pode ser avaliada em projeto próprio, sem pressupor que Ophelia a implemente. Nos EUA, considerar HIPAA e, quando aplicável, 42 CFR Part 2 e regras de prescrição e licenciamento; no Brasil, avaliar LGPD e regulamentação profissional vigente. Não há certificação de conformidade inferida neste relatório.

## 4. Limitações e proveniência

O SVG é um mapa conceitual fornecido para análise, não documentação técnica oficial da empresa. Não foram examinados servidores, código proprietário, contratos, APIs privadas ou dados de pacientes. A arquitetura funcional acima é uma proposta de referência. As páginas externas abaixo são referências para consulta e não foram revalidadas nesta publicação. Não há evidência apresentada de integração entre Ophelia, Workit Health, campanhas e Opioid Data Lab.

## 5. Referências

- [Ophelia Health](https://ophelia.com/)
- [Workit Health](https://www.workithealth.com/)
- [Perfil independente Workit Health](https://github.com/api-evangelist/workit-health)
- [Opioid Data Lab](https://github.com/opioiddatalab/Codelists)
- [Campanha LBB](https://lbbonline.com/news/free-addiction-phoneline-uses-opioid-pill-codes-as-extension-numbers-to-get-help)
- [HL7 FHIR](https://hl7.org/fhir/)
- [HHS — HIPAA](https://www.hhs.gov/hipaa/index.html)

Documento de caráter educacional e documental, sem identificação pessoal.
