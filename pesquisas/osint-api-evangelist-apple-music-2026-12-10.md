# Dossiê OSINT — API Evangelist / Apple Music

**Data de referência:** 10 de dezembro de 2026  
**Autor do levantamento:** RDA / OptimusGuard  
**Método:** análise passiva de documentação pública e metadados do GitHub.  
**Estado:** relatório preliminar verificável; pesquisa aprofundada solicitada anteriormente não foi concluída, portanto este documento não a apresenta como realizada.

## 1. Resumo executivo

O repositório [api-evangelist/apple-music](https://github.com/api-evangelist/apple-music) é um **perfil independente de terceiro** sobre a superfície pública de API da Apple Music. Não é o repositório oficial da Apple, não distribui um cliente Apple Music e não demonstra qualquer acesso privilegiado à conta de usuários, ao backend da Apple ou aos servidores de streaming.

O mantenedor afirma que a documentação foi composta a partir de fontes acessíveis publicamente, que os artefatos efetivos foram publicados em [APIs.io](https://apis.io/providers/apple-music/) e que o repositório é um ponto de referência e solicitação de correções. Assim como o perfil `api-evangelist/workit-health`, a relação com o serviço descrito é de **catalogação**, não de filiação empresarial ou operação conjunta.

## 2. Dados de proveniência confirmados via API do GitHub

| Campo | Valor |
| --- | --- |
| Repositório | `api-evangelist/apple-music` |
| Proprietário | Organização GitHub `api-evangelist` |
| ID GitHub | `1233332239` |
| Visibilidade | Pública |
| Estado | **Arquivado** |
| Branch padrão | `main` |
| Criado | 2026-05-08 21:02:32 UTC |
| Último push informado | 2026-12-07 07:51:02 UTC |
| Atualização de metadados | 2026-12-09 15:48:01 UTC |
| Estrelas / forks na consulta | 0 / 0 |
| Licença detectada na API | Nenhuma declarada (`null`) |
| Arquivos observados na raiz | `README.md` e `.gitignore` |

**Interpretação:** o estado arquivado é um fato; a causa do arquivamento **não foi documentada** nas evidências consultadas. Não há fundamento para atribuí-lo a investigação, incidente, violação ou solicitação da Apple. Metadados `updated_at` e `pushed_at` não são sinônimos.

## 3. O que o README efetivamente declara

- Repositório de terceiro, não afiliado nem endossado pela Apple.
- Catalogação de **6 entradas de API** no APIs.io: API geral, Catalog, Charts, Library, Search e Storefronts.
- Coleções de requisições, regras de governança, artefatos de segurança/autenticação, planos, limites e FinOps publicados no APIs.io; a presença de um item de catálogo não significa que o fornecedor tenha publicado um arquivo oficial com aquela nomenclatura.
- **Kin Score de 27,8**, rotulado “thin”, rubrica `0.25.0`, pontuado em 2026-10-23.
- **Agent readiness de 19,6**. São indicadores da documentação pública calculados pelo catálogo, não notas oficiais da Apple e tampouco auditorias de segurança.
- Ausência declarada de instalador, binário ou software para download no repositório.

A página descreve **seis entradas de catálogo**, que não devem ser confundidas com seis serviços autônomos oficialmente lançados pela Apple.

## 4. Arquitetura de integração legítima

Fontes canônicas da Apple:
- [Apple Music API](https://developer.apple.com/documentation/applemusicapi)
- [MusicKit](https://developer.apple.com/musickit/)
- [Documentação do MusicKit](https://developer.apple.com/documentation/musickit)
- [Apple Music](https://www.apple.com/apple-music/)

**Camadas conceituais:**

1. **Catálogo público:** consultas autenticadas por token de desenvolvedor, conforme as exigências atuais da Apple.
2. **Recursos personalizados:** bibliotecas, recomendações e recursos específicos do usuário requerem autorização adequada e, quando exigido, token de usuário MusicKit.
3. **Reprodução:** usar SDKs e métodos de reprodução oficialmente permitidos; acesso a metadados da API não concede direito a capturar, redistribuir ou contornar DRM de faixas.
4. **Segurança:** proteger chave privada do desenvolvedor, gerar JWT assinado em backend seguro, armazenar tokens com controles de acesso, não enviá-los a repositórios ou ao frontend sem necessidade.
5. **Conformidade:** respeitar termos da Apple, licenciamento de conteúdo, consentimentos e limites de requisição.

**Importante:** o repositório API Evangelist não substitui a documentação oficial para comportamento de endpoints, escopos, limites ou requisitos de produção.

## 5. Relação com o catálogo API Evangelist

| Entidade | Relação documentada | O que não pode ser inferido |
| --- | --- | --- |
| `api-evangelist/apple-music` | Perfil GitHub sobre API pública da Apple Music | Não é propriedade ou extensão oficial da Apple |
| `apis.io/providers/apple-music` | Página de catalogação referida pelo README | Não é endpoint oficial da Apple |
| `api-evangelist/workit-health` | Outro perfil independente mantido pela mesma organização GitHub | Não prova integração entre Workit Health e Apple Music |
| `providers.apievangelist.com` | Projeto relacionado ao catálogo de provedores | Não prova acesso a contas ou dados pessoais |
| `github.com/Ra855-wq/Ra855-wq` | Repositório de destino deste relatório | Não há afiliação institucional documentada com as entidades acima |

## 6. Matriz de risco e achados

| Referência | Avaliação | Evidência |
| --- | --- | --- |
| Perfil de terceiro confundido com canal oficial | Atenção | README nega afiliação e endosso |
| Estado arquivado | Confirmado | Campo GitHub `archived=true` |
| Motivo do arquivamento | Não verificado | Nenhum comunicado causal analisado |
| Exposição de credenciais Apple no repositório | **Não constatada nesta revisão limitada** | Raiz contém apenas README e .gitignore; não é auditoria histórica de segredos |
| Kin Score como medida de segurança da Apple | Interpretação incorreta | Rubrica avalia artefatos publicados |
| Acesso a biblioteca musical de terceiros sem autorização | Não demonstrado | Não há evidência de acesso não autorizado |
| Uso do conteúdo de mídia fora das regras de licença | Risco a prevenir | Integradores precisam obedecer às condições oficiais |

## 7. Cronologia e diligências seguintes

- **2026-05-08:** criação pública do repositório.
- **2026-10-23:** data da pontuação informada no README.
- **2026-12-07:** último push informado pela API GitHub.
- **2026-12-09:** atualização de metadados informada pela API.
- **2026-12-10:** consolidação deste dossiê.

**Pendente:** inspecionar cronologia de commits e histórico de alterações em detalhe; identificar comunicado público sobre o arquivamento; conferir artefatos de APIs.io individualmente contra Apple Developer; comparar versões antigas das declarações; validar as condições de licenciamento de reutilização dos conteúdos. A ausência de confirmação não representa evidência de irregularidade.

## 8. Referências primárias

1. [GitHub — perfil investigado](https://github.com/api-evangelist/apple-music)
2. [GitHub REST — metadados](https://api.github.com/repos/api-evangelist/apple-music)
3. [README do perfil](https://github.com/api-evangelist/apple-music/blob/main/README.md)
4. [APIs.io — Apple Music](https://apis.io/providers/apple-music/)
5. [Apple Developer — Apple Music API](https://developer.apple.com/documentation/applemusicapi)
6. [Apple Developer — MusicKit](https://developer.apple.com/musickit/)
7. [API Evangelist — perfil Workit Health](https://github.com/api-evangelist/workit-health)
8. [API Evangelist — rubrica de pontuação](https://github.com/api-evangelist/kin-score)

---

*Documento de fontes abertas. Não implica acusação, incidente de segurança, auditoria independente nem vínculo institucional. Preserve as datas das observações quando citar os resultados.*
