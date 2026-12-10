# Dossiê documental — HCUP CCS multinível para procedimentos ICD-9-CM

**Data de registro:** 10 de dezembro de 2026  
**Tipo:** análise técnica e documental de fonte aberta  
**Finalidade:** curadoria de dados históricos, qualidade de dados e reprodutibilidade de pesquisa  
**Natureza:** análise impessoal. Não constitui auditoria formal, diagnóstico médico, recomendação terapêutica, imputação de irregularidade ou endosso de organizações.

## 1. Objeto, escopo e proveniência

- **Arquivo examinado:** [`hcup_ccs_multi_icd9pcs.csv`](https://github.com/opioiddatalab/Codelists/blob/main/docs/procedure_codes/hcup_reference/clinical_classification/hcup_ccs_multi_icd9pcs.csv).
- **Repositório:** [`opioiddatalab/Codelists`](https://github.com/opioiddatalab/Codelists).
- **Mantenedor GitHub:** organização `opioiddatalab`; o README apresenta o acervo como listas de medicamentos, diagnósticos e procedimentos usadas em pesquisa com certidões de óbito, estatísticas vitais, prontuários eletrônicos e dados administrativos/seguros.
- **Origem conceitual:** Healthcare Cost and Utilization Project (HCUP), patrocinado pela Agency for Healthcare Research and Quality (AHRQ), Estados Unidos.
- **Função do arquivo:** correspondência entre códigos de procedimentos **ICD-9-CM** e rótulos/categorias de **Clinical Classifications Software (CCS)** em três níveis, para agrupamento analítico.
- **Não representa:** prontuários de pacientes, evidência de procedimentos realizados, classificação brasileira SIGTAP, faturamento SUS nem cadastro de prescrição de opioides.

A autoria do *repositório agregador* e a autoria do *sistema de classificação original* são distintas. A presença da tabela no repositório não implica colaboração institucional comprovada entre o mantenedor e a AHRQ.

## 2. Metadados e histórico verificáveis

| Campo | Observação |
| --- | --- |
| Branch inspecionada | `main` |
| Caminho no repositório | `docs/procedure_codes/hcup_reference/clinical_classification/hcup_ccs_multi_icd9pcs.csv` |
| Dimensão do arquivo | **526.049 bytes** |
| SHA-1 do objeto Git (*blob*) | `ab4b4fd921edf291784d1292b25e14db3758623b` |
| Commit identificado no histórico específico do arquivo | `8d03497823bef3f407470998fddfd03afa19063f` — 2020-11-05, mensagem “update folder name” |
| Repositório criado | 2020-10-23 |
| Último push informado para o repositório | 2021-03-26 |
| Licença exibida no repositório | MIT — copyright 2020 Opioid Data Lab |
| Status de análise | **Inspeção integral das linhas do CSV; conferência de metadados e de documentação oficial AHRQ** |

**Limite de proveniência:** o último commit que aparece para o caminho e o hash Git não demonstram, isoladamente, a versão de origem da classificação AHRQ ou equivalência bit a bit com o arquivo originalmente publicado pelo HCUP. Para essa comprovação são necessários manifesto de versão, fonte primária e comparação independente de arquivos. O hash Git não é um checksum SHA-256 do download.

## 3. Estrutura efetivamente encontrada no CSV

As **sete colunas**, na ordem do arquivo, são:

1. `ICD-9-CM CODE`
2. `CCS LVL 1`
3. `CCS LVL 1 LABEL`
4. `CCS LVL 2`
5. `CCS LVL 2 LABEL`
6. `CCS LVL 3`
7. `CCS LVL 3 LABEL`

### Inventário quantitativo — computado sobre o arquivo integral

| Indicador | Resultado |
| --- | ---: |
| Linhas de dados, excluído cabeçalho | **3.948** |
| Códigos ICD-9-CM distintos (após `trim`) | **3.948** |
| Número de campos por registro | **7** |
| Linhas com número de campos divergente | **0** |
| Códigos repetidos após normalização de espaços laterais | **0** |
| Grupos distintos de nível 1 | **16** |
| Categorias distintas de nível 2 | **206** |
| Categorias distintas de nível 3 preenchidas | **183** |
| Registros sem nível 3 / sem rótulo de nível 3 | **2.543** |
| Registros com nível 3 preenchido | **1.405** |
| Códigos que começam com `0` | **368** |
| Códigos com espaços laterais no campo original | **262** |

A ausência do nível 3 deve ser tratada como **estrutura de granularidade variável**, não como erro confirmado. O arquivo armazena alguns campos de nível 3 como espaço em branco (`' '`).

### Exemplos reproduzíveis da própria tabela

| Código | Nível 1 | Nível 2 | Nível 3 |
| --- | --- | --- | --- |
| `0121` | 1 — Operations on the nervous system | 1.1 — Incision and excision of CNS | 1.1.1 — Craniotomy and craniectomy |
| `0231` | 1 — Operations on the nervous system | 1.2 — Insertion/replacement/removal of extracranial ventricular shunt | Não preenchido |
| `0331` | 1 — Operations on the nervous system | 1.4 — Diagnostic spinal tap | Não preenchido |

Os exemplos reproduzem a classificação documental e **não fornecem instruções clínicas**.

## 4. Hierarquia: os 16 grupos gerais

1. Operations on the nervous system
2. Operations on the endocrine system
3. Operations on the eye
4. Operations on the ear
5. Operations on the nose; mouth; and pharynx
6. Operations on the respiratory system
7. Operations on the cardiovascular system
8. Operations on the hemic and lymphatic system
9. Operations on the digestive system
10. Operations on the urinary system
11. Operations on the male genital organs
12. Operations on the female genital organs
13. Obstetrical procedures
14. Operations on the musculoskeletal system
15. Operations on the integumentary system
16. Miscellaneous diagnostic and therapeutic procedures

**Precisão conceitual:** número de grupos e de categorias são contagens de valores distintos **presentes nesta tabela**. Não devem ser interpretados como limites universais de outras edições do CCS ou do CCSR.

## 5. Análise de qualidade de dados

**Resultado técnico observado:** CSV legível, sete campos por linha, sem repetição de códigos após remoção de espaços laterais e sem campos ausentes em níveis 1 e 2.

**Controles recomendados para importação:**

- Importar todos os campos como **texto**, especialmente o código, para preservar zeros à esquerda (`0121` não equivale à célula numérica `121`).
- Remover espaços laterais **apenas para padronização e comparação**, guardando o valor bruto para auditoria. A entrada `805 ` é exemplo de código apresentado com espaço.
- Tratar nível 3 vazio como `null`/ausente, sem fabricar subcategoria ou inferir outra classificação.
- Validar a hierarquia e a associação entre cada código/descrição e a fonte primária AHRQ antes de análises de produção.
- Fixar `commit`, caminho, data e hash do arquivo; executar testes automatizados de unicidade, cardinalidade de colunas, rótulos conflitantes e quebra de esquema.
- Usar o padrão CSV efetivo: o arquivo contém campos delimitados por vírgulas com **aspas simples e duplas**, exigindo parser compatível ou transformação controlada; não confiar que todo leitor de CSV reconhecerá aspas simples como delimitadores de texto.
- Evitar conversão de `CCS LVL 2` e `CCS LVL 3` para números de ponto flutuante (por exemplo, `1.1.1` é identificador hierárquico, não número decimal).

## 6. Validade temporal e aplicação científica

A **AHRQ/HCUP** declara que as ferramentas CCS para **ICD-9-CM não recebem novas atualizações** e devem ser aplicadas somente a dados administrativos com altas **anteriores a 01/10/2015**. Para dados posteriores, a escolha da classificação deve levar em consideração **ICD-10-CM/PCS e, quando aplicável, CCSR** e suas versões oficiais. Códigos e alterações históricas podem requerer revisão por ano de atendimento.

Isso implica que este CSV pode apoiar reconstrução de séries históricas, auditoria metodológica de classificações antigas e pesquisa documental, mas **não** autoriza codificação clínica moderna ou transposição automática para os sistemas nacionais de procedimentos do Brasil.

## 7. Relação com pesquisas sobre opioides

A organização mantenedora reúne listagens usadas em estudos de opioides, mas **este CSV específico não é um banco de dados de usuários de opioides, receitas, dependência química, overdose ou pacientes identificáveis**. Seu conteúdo é de classificação de procedimentos, de âmbito geral, envolvendo diversas especialidades. Para qualquer investigação epidemiológica, a definição de coortes, códigos de diagnóstico, tratamentos e resultados deve ser específica e validada separadamente.

## 8. Riscos e limitações documentados

| Aspecto | Situação |
| --- | --- |
| Integridade tabular básica | Verificada nesta leitura |
| Duplicidade de código | Não encontrada |
| Nível 3 incompleto | Estrutura observada; não implica falha |
| Aplicação pós-2015 como ICD-9-CM vigente | Inadequada segundo HCUP |
| Equivalência com CID-10 ou SIGTAP | Não demonstrada |
| Igualdade com a versão original oficial do HCUP | Não comprovada bit a bit |
| Revisão clínica da totalidade das 3.948 associações | Não realizada |
| Direitos de reutilização da tabela original | Exigem observação da fonte AHRQ/HCUP além da licença MIT do agregador |
| Informação sobre pacientes ou acesso a sistemas | Não presente no arquivo analisado |

A análise documental não encontrou base para imputar irregularidade ao repositório ou a seus mantenedores.

## 9. Protocolo proposto para replicação independente

1. Registrar URL do arquivo e commit da fonte.
2. Obter o CSV como texto, validar as sete colunas e registrar codificação.
3. Extrair códigos como strings, preservando zeros e conteúdo bruto.
4. Contar linhas, unicidade, valores distintos por nível e níveis opcionais vazios.
5. Comparar categorias com o material oficial HCUP correspondente ao intervalo histórico de pesquisa.
6. Documentar diferenças, versão e critérios de exclusão em relatório reproduzível.
7. Antes de qualquer publicação científica, revisar o uso apropriado dos dados, o contexto temporal e as condições de utilização dos materiais de terceiros.

## 10. Fontes

**Fonte inspecionada no GitHub:**
- [CSV HCUP CCS Multi-Level ICD-9-CM procedures](https://github.com/opioiddatalab/Codelists/blob/main/docs/procedure_codes/hcup_reference/clinical_classification/hcup_ccs_multi_icd9pcs.csv)
- [Repositório Codelists / README](https://github.com/opioiddatalab/Codelists)
- [Licença MIT do repositório agregador](https://github.com/opioiddatalab/Codelists/blob/main/LICENSE)
- [Histórico do arquivo](https://github.com/opioiddatalab/Codelists/commits/main/docs/procedure_codes/hcup_reference/clinical_classification/hcup_ccs_multi_icd9pcs.csv)

**Documentação institucional independente (AHRQ/HCUP):**
- [CCS for ICD-9-CM — página oficial e downloads](https://hcup-us.ahrq.gov/toolssoftware/ccs/ccs.jsp)
- [HCUP FAQ — atualização e limites de uso de ICD-9-CM](https://hcup-us.ahrq.gov/tech_assist/faq.jsp)
- [HCUP — documentação de procedimento PRCCSn](https://hcup-us.ahrq.gov/db/vars/prccsn/nrdnote.jsp)
- [CCSR — opções para classificações ICD-10](https://hcup-us.ahrq.gov/toolssoftware/ccsr/ccs_refined.jsp)

---

*Documento técnico de fonte aberta, sem identificação pessoal. A publicação registra resultados de leitura e metodologia, sem reproduzir o conjunto integral de dados ou reivindicar autoria da classificação HCUP.*
