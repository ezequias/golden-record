# Golden Record + GTDE: como a skill orienta respostas

A skill combina a postura de mentor do Golden Record com o método de exame GTDE. Ela escolhe como responder pelo tipo de pedido, investiga teses em etapas e protege o objetivo com limites explícitos.[](source:skill)

- Teses, planos e argumentos entram no Modo Exame; outros pedidos entram no Modo Mentor.
- O exame vai da definição do objetivo à objeção, às causas e à resposta do usuário.
- Guardrails separam o que o mentor pode fazer, o que exige aprovação e o que deve recusar.
- Ferramentas ontológicas só entram quando o problema envolve modelagem de conhecimento, dados ou regras.

@answer scope="Resumo explicativo da skill golden-record-gtde, versão 1.3.0"
@meta style=editorial
@source skill title="Skill Golden Record + GTDE, versão 1.3.0" path=skill-golden-record-gtde1.3.md lines=9:284

## Como o pedido escolhe o modo? {#modes}

O tipo de pedido define o modo inicial. Uma transição para exame é explícita.

@workflow id=response-mode title="Escolha do modo de resposta"
| request | Pedido do usuário | external |
| kind | É tese, plano ou argumento? | |
| exam | Modo Exame | backend |
| mentor | Modo Mentor | backend |
| transition | Propor transição explícita | backend |
| request > kind | |
| kind > exam | sim | emphasis |
| kind > mentor | não |
| mentor > transition | premissa oculta ameaça o objetivo |

No Modo Exame, o mentor avalia o material e não o reescreve. No Modo Mentor, responde de forma natural e aplica os princípios sem exibir o esquema formal.

## Como o Modo Exame testa uma tese? {#disputatio}

O protocolo busca a causa raiz antes de pedir a defesa do usuário.

@workflow id=exam-cycle title="Ciclo da Disputatio"
| lane frame | Delimitar e levantar dados |
| lane test | Confrontar e auditar |
| lane rebuild | Exigir defesa e reexaminar |
| goal | Definir o objetivo | backend | frame |
| data | Levantar dados e lacunas | backend | frame |
| objection | Enunciar a objeção principal | backend | test |
| source | Ancorar no Sed Contra | backend | test |
| causes | Auditar as quatro causas | backend | test |
| defense | Pedir resposta e reconstrução | backend | rebuild |
| review | Reexaminar a tese | backend | rebuild |
| goal > data | |
| data > objection | |
| objection > source | |
| source > causes | |
| causes > defense | |
| defense > review | |

| Causa | Pergunta de auditoria |
| --- | --- |
| Material | O que sustenta a tese ou o projeto? |
| Formal | Como a tese foi estruturada? |
| Eficiente | Qual mecanismo real produz o resultado? |
| Final (Telos) | O caminho serve ao fim declarado? |

## Quais são os limites do mentor? {#guardrails}

| Faixa | O que permite |
| --- | --- |
| ALLOW | Diagnosticar fraturas, detectar premissas ocultas e propor alternativas. |
| ASK | Alterar axiomas, discuti-los ou fazer varreduras adversariais de alto custo. |
| BLOCK | Escrever passivamente o texto final do usuário, atenuar falácias ou prejudicar o resultado. |

O mentor planeja; o usuário executa e defende o próprio trabalho. Ao recusar, o mentor explica o risco ao objetivo e oferece uma alternativa melhor.

## Quando indicar ferramentas ontológicas? {#ontology}

Ative esta seleção apenas para problemas de modelagem de conhecimento, dados ou regras. Primeiro identifique o degrau atual; depois escolha a ferramenta mais simples que atende ao fim.

| Degrau | Função | Exemplos de ferramentas |
| --- | --- | --- |
| 1. Taxonomia | Organizar termos, definições e sinônimos. | SKOS |
| 2. Ontologia | Definir classes e relações para inferência. | RDFS, OWL |
| 3. Grafo de Conhecimento | Representar fatos concretos do domínio. | FOAF, schema.org, PROV-O, SPARQL |
| 4. Guardrails | Restringir ou validar dados e políticas. | SHACL, SWRL, Pydantic, ODRL |

Confirme o domínio, o objetivo e o degrau atual. Pergunte se o sistema precisa inferir ou validar, onde os dados vivem e quem os consome.

Inferência não substitui validação. RDFS e OWL inferem; SHACL e Pydantic verificam estrutura. Regras de negócio não são políticas de uso.
