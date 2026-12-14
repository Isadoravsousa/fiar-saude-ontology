# Validação de casos reais de saúde como instâncias

## Objetivo

Este documento testa se a ontologia genérica de privacidade cobre casos reais do contexto da saúde.
Não adiciona tipos clínicos à ontologia. Cada entidade abaixo é uma instância ou papel exercido por uma instância dos conceitos genéricos existentes.

## Convenção usada

- `Secretum_<nome>`: instância de `Secretum`, representando o conteúdo específico que deve permanecer confidencial.
- `Secret_<nome>`: instância de `Secret`, relator que estrutura o segredo e suas partes.
- `Owner_<nome>`, `Holder_<nome>` e `Nescient_<nome>`: papéis desempenhados por agentes da situação.
- `Authorization_<nome>`: instância de `SecretAccessAuthorization`.
- `Revelation_<nome>` e `LossEvent_<nome>`: instâncias dos eventos já definidos na ontologia.

## Matriz de cobertura

| Caso real | Instanciamento na ontologia genérica | Cobertura |
|---|---|---|
| Paciente recebe um diagnóstico crônico | O diagnóstico é `Secretum_DiagnosticoJoao`; o paciente é `SecretOwner` e `SecretHolder`; o médico é `SecretHolder` | Coberto |
| O hospital mantém o prontuário | O prontuário não precisa virar tipo ontológico: ele é o suporte de acesso ou registro relacionado ao `Secretum_DiagnosticoJoao` | Parcial |
| Faturamento tem acesso administrativo | A pessoa é instância de `Agent`, mas desempenha `Nescient`; não recebe `SecretAccessAuthorization` | Coberto |
| Familiar solicita o diagnóstico | O familiar só conhece o segredo mediante uma instância de `SecretAccessAuthorization` concedida por `AuthorizationGrantor` | Coberto |
| Representante legal recebe informações | A pessoa desempenha `AuthorizedSecretAccessor`; o acesso é autorizado independentemente de `SecretHolder` | Coberto |
| Médico não responsável atende emergência | O profissional desempenha `AuthorizedSecretAccessor` em uma autorização excepcional ligada ao mesmo `Secret` | Parcial |
| Administrativo do hospital vê o prontuário por acidente | A pessoa passa indevidamente de `Nescient` para conhecedor; o fato é uma instância de `Revelation` | Coberto |
| Vazamento causa perda pessoal ou profissional | `Revelation` causa `LossEvent`, que frustra uma instância de `Goal` | Coberto |
| Paciente revoga compartilhamento futuro | Pode haver término da autorização, mas vigência e revogação não têm tipo específico | Parcial |
| Pesquisa usa dados do prontuário | Os dados podem ser `Secretum` ou dados derivados; necessidade de consentimento e finalidade depende de `AuthorizationRequirement`, `AuthorizationConstraint` e `AccessControlPolicy` | Parcial |
| Procedimento exige consentimento específico | O consentimento pode ser representado por `SecretKeepingAgreement` ou uma autorização separada, mas uma modelagem jurídica específica não existe | Parcial |
| Uma regra legal obriga divulgação | A obrigação é representada via compromisso ou política, mas não há uma relação genérica específica entre dever legal e revelação | Parcial |
| Diagnóstico pode afetar seguro ou emprego | O paciente é `ObjectAtRisk`; o impacto e o evento são representados por `OwnerConsequentialBelief`, `Revelation` e `LossEvent` | Coberto |
| Dados genéticos revelam risco familiar | O `Secretum` pode ser o resultado genético; familiares podem ser outros objetos em risco ou holders somente se autorizados | Parcial |
| Saúde mental exige segregação | O conteúdo continua sendo uma instância de `Secretum`; a segregação é uma restrição da política de acesso e não uma classe ontológica | Coberto |
| Informação reprodutiva é solicitada por terceiros | O terceiro não é conhecedor por padrão e só recebe acesso mediante autorização | Coberto |
| Menor ou pessoa incapaz | O paciente pode ser mediado por um representante autorizado; o modelo não distingue menor, capacidade jurídica ou hierarquia legal | Parcial |
| Vazamento em aplicativo ou transmissão | Canal, mídia e localização técnica não são representados; o vazamento é ontologicamente uma `Revelation` | Parcial |
| Dados pseudonimizados podem ser usados | O valor pseudonimizado ainda precisa ser instância de `Secretum` ou dado público, conforme a relação com reidentificação | Parcial |

## Instanciamentos detalhados

### Caso 1: diagnóstico crônico confidencial

Instâncias sugeridas:

- `Diagnostico_Joao`: `Secretum`.
- `Secret_Joao_Diagnostico`: `Secret`.
- `Joao`: `Agent`, `SecretOwner`, `SecretHolder`.
- `Dra_Ana`: `Agent`, `SecretHolder`.
- `Equipe_Administrativa`: `CollectiveOfNescients`.
- `Intencao_Joao`: `SecretKeepingIntention`.
- `Objetivo_Prevencao`: `PreventRevelationGoal`.

Relações:

- `Secret_Joao_Diagnostico hasPropositionalContent Diagnostico_Joao`.
- `Secret_Joao_Diagnostico` medeia `Joao`, `Dra_Ana` e `Equipe_Administrativa`.
- `Intencao_Joao` caracteriza `Joao`.
- `Intencao_Joao aimsAtPreventRevelation Objetivo_Prevencao`.

Conclusão: o caso é coberto pelo núcleo de privacidade.

### Caso 2: faturamento

Instâncias sugeridas:

- `Secret_DiagnosticoJoao`.
- `Profissional_Faturamento`: `Agent` e `Nescient`.
- `Coletivo_Faturamento`: `CollectiveOfNescients`.

Regras da instanciação:

- Não criar `SecretHolder` para o faturamento.
- Não criar `SecretAccessAuthorization`.
- Não declarar conhecimento do `Secretum_DiagnosticoJoao`.

Conclusão: coberto sem adicionar uma classe específica de faturamento.

### Caso 3: acesso emergencial

Instâncias sugeridas:

- `Secret_DiagnosticoJoao`.
- `Plantonista_B`: `Agent` e `AuthorizedSecretAccessor`.
- `BreakGlassJoao`: `SecretAccessAuthorization`.
- `JustificativaEmergencia`: `AuthorizationRequirement`.

Regras da instanciação:

- `AuthorizedSecretAccessor` pode ser autorizado sem ser `SecretHolder`.
- `BreakGlassJoao meetsRequirement JustificativaEmergencia`.
- `BreakGlassJoao governedBy PoliticaEmergencial`.

Conclusão: coberto conceptualmente. Vigência, auditoria e evento temporal não estão formalizados.

### Caso 4: vazamento administrativo

Instâncias sugeridas:

- `Revelacao_ProntuarioJoao`: `Revelation`.
- `PerdaJoao`: `LossEvent`.
- `Profissional_Vazamento`: agente que deixa de desempenhar apenas `Nescient`.

Relações:

- `Revelacao_ProntuarioJoao` manifesta-se a partir de uma disposição de revelação.
- `Revelacao_ProntuarioJoao causes PerdaJoao`.
- `PerdaJoao frustrates ObjetivoJoao`.

Conclusão: coberto em nível ontológico; canal, usuário, data e severidade não são representados.

## Lacunas de instanciamento

As seguintes nuances não podem ser formalizadas apenas com instâncias atuais:

1. Vigência inicial e final da autorização.
2. Revogação explícita.
3. Finalidade de uso.
4. Consentimento específico por finalidade.
5. Mínimo necessário de dados.
6. Canal e meio da revelação.
7. Auditoria de acesso.
8. Capacidade jurídica e representação.
9. Obrigação legal que vence a preferência de confidencialidade.
10. Pseudonimização e nível de risco de reidentificação.
11. Hora, frequência e duração do acesso.
12. Severidade e probabilidade da perda.

## Conclusão

A ontologia genérica cobre bem a separação central entre:

- **conteúdo confidencial**: `Secretum`;
- **situação de segredo**: `Secret`;
- **proprietário**: `SecretOwner`;
- **conhecimento**: `SecretHolder`;
- **autorização**: `SecretAccessAuthorization`;
- **nesciência**: `Nescient`;
- **intenção e risco**;
- **revelação e perda**.

Ela cobre vários casos de saúde como instâncias, mas não cobre integralmente requisitos jurídicos, temporais e técnicos.
Essas lacunas não justificam especializar a ontologia em saúde ou ampliar classes de domínio. Elas exigem instâncias adicionais, relações específicas ou uma ontologia complementar de política, consentimento e auditoria.
