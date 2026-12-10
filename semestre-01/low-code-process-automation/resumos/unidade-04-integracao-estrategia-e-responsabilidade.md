# Low-Code Process Automation — Unidade 04

> Integração, Estratégia e Responsabilidade na Automação — UniFECAF.

[Material didático original](../materiais/unidade-04-integracao-estrategia-e-responsabilidade.pdf)

Apostila baseada no PDF da Unidade 4 e nas aulas do intensivo. Diagramas Mermaid, exemplos em Python e exercícios adicionais são complementos didáticos. Valores financeiros, limites de planos e procedimentos de ferramentas reproduzem o cenário de estudo; não são cotações comerciais atuais. Os resultados do case são exemplos do material, não medições realizadas pelo estudante.

## Roteiro de estudo

- [Aula 13 — APIs REST e HTTP Request](#1-aula-13--apis-rest-e-http-request)
- [Aula 14 — iPaaS e vendor lock-in](#2-aula-14--ipaas-e-vendor-lock-in)
- [Aula 15 — Seleção de processos e ROI](#3-aula-15--seleção-de-processos-e-roi)
- [Aula 16 — Conclusão do fluxo e responsabilidade](#4-aula-16--conclusão-do-fluxo-e-responsabilidade)
- [Revisão integrada e fórmulas](#5-revisão-integrada-e-fórmulas)

```mermaid
flowchart LR
    A[Integrar por APIs] --> B[Escolher plataforma]
    B --> C[Justificar investimento]
    C --> D[Concluir automação]
    D --> E[Medir e assumir responsabilidade]
```

Esta unidade conecta as ferramentas estudadas à realidade de uma organização: integrar sistemas, escolher tecnologias com critério, demonstrar retorno e garantir que a operação permaneça rastreável e responsável.

---

## 1. Aula 13 — APIs REST e HTTP Request

Referência: PDF da Unidade 4, páginas 3–13.

### O que é uma API?

API (Application Programming Interface) é uma interface que permite a comunicação entre componentes de software. Na comparação do curso, a interface gráfica é a entrada usada por pessoas; a API é a entrada preparada para sistemas trocarem dados por meio de um contrato conhecido.

Imagine um restaurante: clientes utilizam o salão, enquanto fornecedores utilizam uma entrada de serviço organizada para receber entregas. O fluxo low-code não precisa simular um clique para acessar uma informação quando existe uma API adequada.

```mermaid
flowchart LR
    H[Pessoa] --> UI[Interface gráfica]
    F[Fluxo n8n] --> API[API do sistema]
    UI --> S[Sistema acadêmico]
    API --> S
```

O case da Unidade 3 usou RPA porque o formulário de demonstração não oferecia a integração oficial prevista. Se o sistema disponibilizasse uma API adequada, o HTTP Request poderia substituir a interação visual.

### REST: os três elementos estudados

REST (Representational State Transfer) é um estilo arquitetural. A disciplina o apresenta por três elementos: endereço do recurso, verbo HTTP e resposta, normalmente JSON acompanhada de código de status. REST não é sinônimo de HTTP nem exige exclusivamente JSON; essa é a representação usada nos exemplos do curso.

| Elemento | Pergunta | Exemplo |
| --- | --- | --- |
| Recurso | Qual informação ou entidade? | `/alunos/123` |
| Verbo HTTP | Qual ação solicitar? | `GET` |
| Resposta | Qual foi o resultado? | JSON e status `200` |

| Verbo | Intenção no curso | Exemplo ilustrativo |
| --- | --- | --- |
| GET | Ler | `GET /alunos/123` |
| POST | Criar | `POST /notas` |
| PUT | Atualizar | `PUT /notas/42` |
| DELETE | Remover | `DELETE /notas/42` |

Complemento técnico: PATCH costuma representar atualização parcial. O comportamento concreto de cada endpoint depende do contrato da API. Usar o verbo errado pode produzir resultado incorreto mesmo que a URL esteja certa.

Exemplo fictício de requisição para criar uma nota:

```http
POST /notas HTTP/1.1
Host: api.exemplo.com
Content-Type: application/json

{"aluno_id": 123, "disciplina": "Low-Code", "nota": 8}
```

Resposta ilustrativa:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id": 42, "aluno_id": 123, "nota": 8}
```

```mermaid
sequenceDiagram
    participant C as Cliente n8n
    participant S as API acadêmica
    C->>S: POST /notas + JSON
    S->>S: Validar e registrar
    S-->>C: Status 201 + JSON
```

### Códigos de status e erros de negócio

| Código | Significado |
| --- | --- |
| 200 OK | Requisição bem-sucedida |
| 201 Created | Recurso criado (complemento) |
| 400 Bad Request | Requisição inválida ou malformada |
| 401 Unauthorized | Credenciais ausentes ou inválidas |
| 403 Forbidden | Acesso não permitido (complemento) |
| 404 Not Found | Recurso não encontrado |
| 500 Internal Server Error | Erro interno do servidor |

O status HTTP e os campos do corpo da resposta são informações distintas. Uma API pode retornar um status de sucesso HTTP com um campo informando que um CEP não existe. É necessário interpretar ambos conforme a documentação.

### API key e OAuth

| Mecanismo | Funcionamento simplificado |
| --- | --- |
| API key | Chave secreta apresentada nas requisições, frequentemente em cabeçalho |
| OAuth | Autorização delegada sem compartilhar a senha do usuário com o aplicativo; usa tokens de acesso |

No texto-base, OAuth é apresentado junto aos mecanismos de autenticação. Tecnicamente, OAuth é um framework de autorização; a identificação do usuário pode envolver outros protocolos, como OpenID Connect. Para a prova, o contraste essencial é chave secreta versus acesso autorizado por token.

```mermaid
flowchart TD
    A[Solicitar acesso] --> B{Mecanismo exigido pela API}
    B -->|API key| C[Enviar chave conforme documentação]
    B -->|OAuth| D[Obter autorização e token]
    C --> E[Requisição autenticada]
    D --> E
    E --> F{Credencial aceita?}
    F -->|Sim| G[Processar solicitação]
    F -->|Não| H[Rever credencial e resposta 401]
```

Não presumir que toda API exige credenciais: ViaCEP e BrasilAPI são exemplos públicos no curso. Não colocar chaves reais em prints, conversas, código ou Git. Mesmo um repositório privado não é local apropriado para armazenar segredos. Usar o mecanismo de credenciais da plataforma e variáveis protegidas.

### HTTP Request quando não existe conector pronto

Um conector específico abstrai a operação do serviço. Se existe um conector confiável que atende ao requisito, pode ser mais simples utilizá-lo. Quando a plataforma não oferece esse conector, o HTTP Request permite configurar a chamada diretamente, desde que exista uma API acessível e autorizada.

| Configuração | Finalidade |
| --- | --- |
| Method | Verbo HTTP |
| URL | Endereço do endpoint |
| Query parameters | Parâmetros da consulta |
| Headers | Metadados, formato e credenciais, quando aplicável |
| Body | Dados enviados ao serviço, quando aplicável |
| Authentication | Mecanismo de acesso exigido pela API |

Analogia com Python:

```python
import requests

url = "https://viacep.com.br/ws/01310100/json/"
response = requests.get(url, timeout=10)
response.raise_for_status()
dados = response.json()

if dados.get("erro"):
    print("CEP não encontrado")
else:
    print(dados.get("localidade"))
```

O código é um complemento explicativo, não uma atividade executada neste estudo. No n8n, método, URL e parâmetros são configurados visualmente.

### Prática guiada: ViaCEP

O texto-base propõe abrir `https://viacep.com.br/ws/01310100/json/` no navegador, observar o JSON e repetir a consulta no n8n.

1. Iniciar o n8n no terminal, conforme as unidades anteriores.
2. Criar um workflow com Manual Trigger.
3. Adicionar HTTP Request, selecionar GET e informar a URL da consulta.
4. Deixar a autenticação desligada, pois o exemplo é público.
5. Executar o nó e observar campos como `logradouro`, `bairro`, `localidade` e `uf`.
6. Repetir com CEP inexistente e CEP de formato inválido para distinguir os erros.

```mermaid
flowchart LR
    A[Manual Trigger] --> B[HTTP Request - GET]
    B --> C[ViaCEP]
    C --> D[Resposta JSON ou erro HTTP]
```

| Consulta do exemplo | Resultado descrito no PDF |
| --- | --- |
| `01310100` | JSON com informações do endereço |
| `00000000` | Aviso de CEP inexistente, exemplo `{"erro": "true"}` |
| `123` | Formato inválido, normalmente HTTP 400 |

Esses resultados são os previstos no material; não foram testados ao gerar a apostila. A representação exata do campo `erro` pode depender da resposta da API.

### Enriquecimento da Central de Notas

Enriquecer dados significa obter uma informação externa que não existe originalmente no fluxo para melhorar uma decisão ou registro. No exemplo, depois da confirmação de lançamento e da gravação da linha, consulta-se a BrasilAPI para indicar se a data corresponde a um feriado nacional.

URL utilizada no curso: `https://brasilapi.com.br/api/feriados/v1/2026`.

O professor relata uma resposta de 14 itens no teste, um por feriado, com campos `date`, `name`, `type` e `weekday`. O número é o do cenário didático, não uma contagem independente dos feriados atuais.

```mermaid
flowchart TD
    A[Nota lançada e confirmada] --> B[Gravar linha do lançamento]
    B --> C[Consultar lista de feriados]
    C --> D[Agregar itens e comparar data]
    D --> E[Atualizar registro com informação de feriado]
```

A agregação é mostrada como passo conceitual, não como implementação ensinada. Um IF colocado imediatamente após uma resposta de 14 itens avalia 14 itens, não 14 campos de um único item. Comparar uma data com toda a lista requer uma estratégia de agregação, fora do escopo prático da aula. O professor sugere testar isso em um fluxo separado.

### Diagnóstico de erros

| Sintoma | Ação |
| --- | --- |
| n8n não abre | Conferir se o terminal continua executando o servidor |
| Erro de conexão | Testar URL no navegador e verificar rede |
| HTTP 400 no ViaCEP | Conferir formato de oito dígitos |
| URL inválida | Conferir `https://` e espaços indevidos |
| Campo de erro no JSON | Distinguir CEP inexistente de formato inválido |
| HTTP 401 em API protegida | Conferir credencial e cabeçalho ou token |
| Método inadequado | Conferir documentação e intenção da operação |

Plano B: se o n8n não funcionar, consultar a URL e os exemplos de erro no navegador, descrevendo o JSON e o resultado de cada teste.

### Exercícios de fixação

1. Quais são os três ingredientes de REST apresentados na aula?
2. Uma plataforma não possui conector para uma API REST. Qual nó resolve a integração?
3. Diferencie API key de OAuth.
4. Uma resposta contém 14 itens. Quantas vezes o IF avalia a condição no cenário apresentado?
5. Qual a diferença entre um CEP com formato inválido e um CEP inexistente no exemplo do ViaCEP?

<details>
<summary>Gabarito comentado — Aula 13</summary>

1. Recurso identificado por URL, verbo HTTP e resposta com representação dos dados e status.
2. HTTP Request, configurando método, URL, parâmetros e autenticação conforme necessário.
3. API key é uma chave secreta; OAuth permite autorização delegada por token sem entregar a senha ao aplicativo.
4. 14 avaliações, uma por item.
5. Formato inválido normalmente gera HTTP 400; formato válido sem CEP existente retorna indicação de erro no corpo, conforme o exemplo.

</details>

---

## 2. Aula 14 — iPaaS e vendor lock-in

Referência: PDF da Unidade 4, páginas 14–25.

### Integração ponto a ponto: o espaguete de integrações

Quando cada sistema se conecta diretamente a todos os outros conforme surgem necessidades, a quantidade de possíveis ligações cresce rapidamente. Cada ligação pode exigir credenciais, responsáveis, manutenção e diagnóstico próprios.

Para N sistemas, contando uma ligação por par e sem contar conexão de um sistema consigo mesmo:

$$
L = \frac{N(N-1)}{2}
$$

A divisão por dois evita contar A–B e B–A como dois pares diferentes.

| Sistemas | Máximo de ligações ponto a ponto |
| ---: | ---: |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |
| 10 | 45 |
| 20 | 190 |

Exemplo de 10 sistemas:

$$
L = \frac{10\times9}{2} = 45
$$

```mermaid
flowchart LR
    A[Acadêmico] --- B[Financeiro]
    A --- C[RH]
    A --- D[Relacionamento]
    B --- C
    B --- D
    C --- D
```

Com quatro sistemas, há seis pares possíveis. Essa fórmula é o máximo de pares no modelo da disciplina, não uma regra universal sobre o número de endpoints ou fluxos bidirecionais existentes numa arquitetura real.

### iPaaS — Integration Platform as a Service

A categoria iPaaS centraliza a integração de sistemas, combinando conectores, orquestração, monitoramento e governança. O texto-base inclui n8n self-hosted como variante dessa categoria, embora a expressão "as a service" seja frequentemente associada a ofertas gerenciadas.

```mermaid
flowchart TD
    I[iPaaS - plataforma central]
    I --- A[Acadêmico]
    I --- B[Financeiro]
    I --- C[RH]
    I --- D[Relacionamento]
```

Em um modelo simplificado de hub, cada sistema possui uma conexão com a plataforma. Dez sistemas podem ser conectados ao hub por dez ligações, em vez de manter até 45 pares diretos. Isso não significa que existam apenas dez workflows ou que toda complexidade desapareça: as transformações, regras e integrações continuam precisando de implementação.

### Self-hosted, SaaS e enterprise

Self-hosted significa executar a plataforma em infraestrutura administrada pela organização. SaaS (Software as a Service) disponibiliza o software como serviço administrado pelo fornecedor. Enterprise descreve o perfil de soluções corporativas de grande escala; não é uma modalidade de hospedagem mutuamente exclusiva com SaaS.

| Plataforma | Perfil estudado | Ponto forte | Custo ou limitação |
| --- | --- | --- | --- |
| n8n Community | Self-hosted | Controle da infraestrutura e dos dados | Servidor, administração, segurança, suporte e manutenção |
| Make | SaaS | Adoção rápida, interface visual e conectores | Créditos consumidos conforme operações |
| MuleSoft | Enterprise | Governança de APIs e integrações críticas | Contratação e suporte corporativos, custo elevado no cenário pequeno |

O n8n Community é gratuito sob a Sustainable Use License, que o PDF caracteriza como permitindo uso interno e pessoal. Código visível não significa licença irrestrita de código aberto. O n8n Cloud é outra modalidade: no modelo descrito pelo curso, cobra por execução de workflow, independentemente da quantidade de etapas. Não confundir licença gratuita da Community com infraestrutura gratuita.

O Make usa créditos: em geral, uma ação executada por um módulo consome um crédito no exemplo didático. O material menciona um plano gratuito com 1.000 créditos mensais. A MuleSoft aparece como exemplo corporativo, com preços de referência no PDF a partir de US$ 2.000 mensais e compromisso anual mínimo indicado de US$ 50 mil, consultados pelo autor em 04/10/2026. São referências comerciais do texto-base, não valores atuais verificados, nem modalidades necessariamente equivalentes. O objetivo é comparar perfis, não decorar preços.

### Cálculo de créditos do Make

No modelo simplificado em que todos os itens passam por todos os módulos, cada módulo consome um crédito por item:

$$
Créditos = Itens \times Módulos
$$

| Itens por mês | Módulos por item | Créditos estimados |
| ---: | ---: | ---: |
| 200 | 3 | 600 |
| 500 | 5 | 2.500 |
| 50.000 | 5 | 250.000 |

Um cenário de cinco módulos e 50.000 itens pode consumir 250.000 créditos mensais, muito acima dos 1.000 créditos gratuitos descritos no material. Se 500 itens passarem pelo mesmo cenário, a estimativa é de 2.500 créditos. Os números mostram como a decisão depende do volume, não apenas do preço inicial. A cobrança real depende dos módulos e do plano.

Se a equipe não possui capacidade de administrar um servidor e o volume é baixo, SaaS pode ser vantajoso. Se a prioridade é manter dados sob controle institucional e a equipe pode operar infraestrutura, self-hosted pode fazer sentido. Nenhuma opção é universalmente superior.

### Hierarquia de integração

```mermaid
flowchart TD
    A[Integrar sistema] --> B{Conector confiável disponível?}
    B -->|Sim| C[Usar conector]
    B -->|Não| D{Existe API acessível?}
    D -->|Sim| E[HTTP Request]
    D -->|Não| F{Só existe interface gráfica?}
    F -->|Sim| G[RPA como ponte]
    F -->|Não| H[Reavaliar arquitetura]
```

Um sistema legado pode exigir combinação de iPaaS e RPA. O fluxo coordena as regras e o robô interage apenas com o sistema que não oferece API. A ausência de um conector pronto não implica necessidade imediata de RPA: primeiro verificar a API.

### Vendor lock-in: dependência do fornecedor

Vendor lock-in é a dificuldade ou custo de migrar de uma plataforma para outra após construir fluxos, armazenar dados, treinar equipes e criar dependências. A conveniência de um serviço gerenciado pode aumentar o esforço necessário para sair dele. Isso não torna SaaS uma escolha errada: exige avaliação antecipada.

No exemplo do n8n, o workflow pode ser exportado como arquivo JSON. Isso facilita backups, versionamento e importação em outra instância compatível do n8n. Não significa que o mesmo JSON possa ser executado diretamente em qualquer plataforma concorrente.

```mermaid
flowchart LR
    A[Workflow no n8n] --> B[Download JSON]
    B --> C[Revisar e versionar arquivo]
    C --> D[Import from File ou URL]
    D --> E[Outra instância compatível do n8n]
```

Prática proposta: abrir o fluxo Manual Trigger + HTTP Request da Aula 13, usar o menu de três pontos para Download ou Exportar JSON, abrir o arquivo em um editor e observar os nós. Em outra instância, identificar as opções Import from File ou Import from URL. A atividade não exige executar a importação.

Antes de compartilhar o arquivo, revisar nomes e identificadores de credenciais e outros dados sensíveis que possam estar presentes no fluxo. Não publicar configurações com segredos incorporados.

### Quadro de decisão: rede de faculdades

Cenário do material: integrar sistemas acadêmico, financeiro e de relacionamento, com 50.000 operações mensais, duas pessoas na equipe de TI e orçamento limitado.

| Critério | n8n self-hosted | Make | MuleSoft |
| --- | --- | --- | --- |
| Volume | Avaliar infraestrutura e capacidade | Custo por créditos pode crescer bastante | Suporta cenários corporativos; contratação a avaliar |
| Controle de dados | Infraestrutura própria | Serviço administrado pelo fornecedor | Depende do contrato e arquitetura |
| Manutenção | Equipe assume operação | Menos infraestrutura própria | Governança e suporte contratual |
| Custo de saída | Exportar JSON facilita mudança entre instâncias | Pode exigir reconstrução de cenários | Dependências corporativas a avaliar |

O PDF considera n8n self-hosted uma escolha possível, mas exige contabilizar o trabalho da equipe de duas pessoas. A escolha poderia mudar com volume de 500 operações mensais. O resultado precisa ser justificado com volume, orçamento, equipe, controle e possibilidade de migração.

### Exercícios de fixação

1. Quantas ligações ponto a ponto podem existir entre 10 sistemas?
2. Como um hub iPaaS simplifica o cenário?
3. Um cenário Make executa três módulos para cada um de 200 itens. Quantos créditos estima consumir?
4. Por que a versão Community gratuita do n8n não implica custo operacional zero?
5. Explique vendor lock-in e como exportar JSON pode ajudar.

<details>
<summary>Gabarito comentado — Aula 14</summary>

1. `10 × 9 ÷ 2 = 45` pares.
2. Centraliza conectores, fluxos, monitoramento e governança; no modelo simplificado, cada sistema conecta-se ao hub.
3. `200 × 3 = 600` créditos, sob as premissas do exercício.
4. Infraestrutura, administração, segurança e manutenção continuam tendo custo.
5. É a dependência que torna a migração custosa. Exportar JSON permite backup, controle de versões e importação em outra instância compatível; não garante portabilidade entre fornecedores.

</details>

---

## 3. Aula 15 — Seleção de processos e ROI

Referência: PDF da Unidade 4, páginas 28–39.

### Critérios de seleção

A organização não deve automatizar primeiro o processo solicitado por quem tem mais influência. A matriz proposta atribui notas de 1 a 5 a três critérios, com justificativa para cada nota.

| Critério | Pergunta | Por que importa? |
| --- | --- | --- |
| Volume | Quantas vezes se repete? | Mais repetições podem liberar mais capacidade |
| Regras claras | É possível descrever a decisão objetivamente? | Reduz a necessidade de julgamento humano complexo |
| Estabilidade | O formato muda com frequência? | Mudanças constantes elevam a manutenção |

| Processo | Volume | Regras claras | Estabilidade | Total |
| --- | ---: | ---: | ---: | ---: |
| Lançar notas | 5 | 5 | 4 | 14 |
| Conceder bolsas | 2 | 1 | 3 | 6 |
| Relatório que muda de layout | 2 | 4 | 1 | 7 |

O máximo é 15 pontos. A Central de Notas tem alta repetição, regra de classificação objetiva e estabilidade razoável. Os outros casos e suas pontuações são exemplos fictícios do material. A soma orienta a discussão, não determina sozinha a decisão.

### Ganhos e custos

| Ganho | Como estimar |
| --- | --- |
| Horas liberadas | Volume × tempo por operação, convertido em horas e valorado |
| Erros evitados | Quantidade de erros evitados × custo estimado de retificação |

Horas liberadas representam capacidade para executar outras tarefas. Se o funcionário permanece empregado, não devemos apresentar automaticamente esse valor como redução real de folha salarial. Declarar a premissa usada.

| Custo | Natureza | Exemplos |
| --- | --- | --- |
| Construção | Inicial | Desenvolver, configurar e testar o fluxo |
| Operação | Recorrente | Infraestrutura, execução, administração |
| Manutenção | Recorrente | Ajustar seletores, renovar credenciais, monitorar |

```mermaid
flowchart TD
    A[Automação] --> B[Ganhos]
    A --> C[Custos]
    B --> D[Capacidade liberada]
    B --> E[Erros evitados]
    C --> F[Construção]
    C --> G[Operação]
    C --> H[Manutenção]
```

A estimativa deve indicar a origem de cada número: medido, estimado com premissa ou calculado. Um número sem origem não sustenta uma decisão profissional.

### ROI — Return on Investment

ROI (retorno sobre o investimento) expressa o ganho líquido em relação ao custo, para o período considerado.

$$
ROI = \frac{Ganho-Custo}{Custo}\times100\%
$$

Exemplo simples: ganho de R$ 10.000 e custo de R$ 2.000. O ganho líquido é R$ 8.000, equivalente a quatro vezes o custo; ROI de 400%. Dividir o ganho bruto pelo custo produziria 500%, que não é o ROI líquido definido no curso.

**Associação mental: primeiro subtrair, depois dividir pelo custo, depois converter para porcentagem.**

### Payback

Payback é o tempo necessário para que a economia acumulada recupere o investimento inicial. No cenário de economia mensal constante apresentado no PDF:

$$
Payback\ (meses) = \frac{Construção}{Ganho\ mensal-Custos\ recorrentes\ mensais}
$$

No denominador, descontar operação e manutenção, mas não descontar a construção novamente. Converter os valores ao mesmo período antes de calcular. Se a economia líquida mensal é zero ou negativa, o modelo não apresenta recuperação finita do investimento inicial.

### Caso completo — Central de Notas

Todos os números a seguir são fictícios, conforme o PDF.

**Etapa 1 — Converter minutos em horas**

- Volume: 1.200 lançamentos por ano.
- Tempo manual: 3 minutos por lançamento.
- Minutos totais: 1.200 × 3 = 3.600.
- Horas liberadas: 3.600 ÷ 60 = 60 horas por ano.

**Etapa 2 — Calcular os ganhos**

| Ganho | Cálculo | Valor anual |
| --- | --- | ---: |
| Horas liberadas | 60 × R$ 40 | R$ 2.400 |
| Erros evitados | 24 × R$ 25 | R$ 600 |
| **Total** | 2.400 + 600 | **R$ 3.000** |

**Etapa 3 — Calcular os custos**

| Custo | Cálculo | Primeiro ano |
| --- | --- | ---: |
| Construção | 12 h × R$ 40 | R$ 480 |
| Operação | 1 h/mês × 12 × R$ 40 | R$ 480 |
| Manutenção | 1 h/mês × 12 × R$ 40 | R$ 480 |
| **Total** | 480 + 480 + 480 | **R$ 1.440** |

Custo inicial: R$ 480. Custos recorrentes anuais: R$ 960.

**Etapa 4 — ROI do primeiro ano**

$$
ROI=\frac{3000-1440}{1440}\times100\%=108{,}3\%
$$

O ganho líquido no primeiro ano é R$ 1.560. O ROI indica que o ganho líquido equivale a aproximadamente 108,3% do custo do período, além da recuperação desse custo.

**Etapa 5 — Payback**

| Indicador | Cálculo | Resultado |
| --- | --- | ---: |
| Ganho mensal | 3.000 ÷ 12 | R$ 250 |
| Custo recorrente mensal | 960 ÷ 12 | R$ 80 |
| Economia líquida mensal | 250 − 80 | R$ 170 |
| Payback | 480 ÷ 170 | 2,8 meses |

```mermaid
flowchart TD
    A[Ganhos anuais: 3000] --> B[ROI]
    C[Custos do primeiro ano: 1440] --> B
    B --> D[108,3 por cento]
    A --> E[Dividir por 12: 250]
    F[Custos recorrentes anuais: 960] --> G[Dividir por 12: 80]
    E --> H[Economia mensal: 170]
    G --> H
    I[Investimento inicial: 480] --> J[Payback]
    H --> J
    J --> K[2,8 meses]
```

### Erro comum: considerar apenas a construção

Se ignorarmos operação e manutenção, o custo aparenta ser apenas R$ 480:

$$
ROI_{incompleto}=\frac{3000-480}{480}\times100\%=525\%
$$

O valor de 525% não representa o custo completo do exemplo. A omissão dos custos recorrentes infla o indicador e pode levar a escolhas equivocadas.

### Análise de sensibilidade

Uma previsão depende de premissas. Testar alterações de volume e manutenção ajuda a avaliar a margem do projeto.

| Cenário | Ganho anual | Custo ano 1 | ROI | Payback aproximado |
| --- | ---: | ---: | ---: | ---: |
| Base | R$ 3.000 | R$ 1.440 | 108,3% | 2,8 meses |
| Manutenção duplicada | R$ 3.000 | R$ 1.920 | 56,3% | 3,7 meses |
| Volume pela metade | R$ 1.500 | R$ 1.440 | 4,2% | 10,7 meses |
| Volume pela metade e manutenção duplicada | R$ 1.500 | R$ 1.920 | -21,9% | 96 meses* |

\* Payback adicional calculado para comparação sob a hipótese de economia mensal constante: ganho mensal R$ 125 menos recorrência mensal R$ 120 = R$ 5; R$ 480 ÷ R$ 5 = 96 meses. ROI negativo no primeiro ano não implica necessariamente ausência de payback no longo prazo. Se a economia mensal líquida fosse zero ou negativa, não haveria payback finito nesse modelo. Os paybacks dos cenários de manutenção são complementos calculados, não valores apresentados diretamente pelo PDF.

No cenário de metade do volume: 600 lançamentos × 3 minutos ÷ 60 = 30 horas; 30 × R$ 40 = R$ 1.200; 12 erros × R$ 25 = R$ 300; ganho total de R$ 1.500. A economia mensal líquida é R$ 125 − R$ 80 = R$ 45. ROI de 4,2% e payback de 10,7 meses.

### Como montar uma planilha defensável

Cronometrar dez lançamentos manuais e calcular sua média, conforme a proposta da aula. Estimar construção e taxa de erros evitados, declarando as premissas. Manter coluna de origem para substituir estimativas por medições quando disponíveis.

| Indicador | Valor de exemplo | Origem no cenário |
| --- | ---: | --- |
| Volume anual | 1.200 | Estimado |
| Tempo médio manual | 3 min | Premissa ilustrativa |
| Horas liberadas | 60 h | Calculado |
| Custo por hora | R$ 40 | Estimado |
| Erros evitados | 24 | Estimado |
| Custo de construção | R$ 480 | Calculado a partir de estimativa |

Exemplo de cálculo em Python, complementar à planilha:

```python
ganho_anual = 3000
construcao = 480
operacao_anual = 480
manutencao_anual = 480

recorrente = operacao_anual + manutencao_anual
custo_total = construcao + recorrente
roi = (ganho_anual - custo_total) / custo_total * 100
economia_mensal = (ganho_anual - recorrente) / 12
payback = construcao / economia_mensal if economia_mensal > 0 else None

print(f"ROI: {roi:.1f}%")
print(f"Payback: {payback:.1f} meses" if payback is not None else "Sem payback finito")
```

Na planilha, se a célula contém a razão 1,0833, formatá-la como porcentagem exibe 108,33%. Não multiplicar por 100 e aplicar formato percentual simultaneamente. Se aparecem `####`, ampliar a coluna. Se o payback não for calculável, verificar a economia líquida mensal antes de atribuir o problema a uma fórmula.

### Qualidade e Centro de Excelência em Automação (CoE)

O ROI não é o único indicador de sucesso. O CoE (Center of Excellence) centraliza boas práticas, priorização, métricas e acompanhamento das iniciativas, no contexto apresentado pela disciplina.

| Métrica | O que mede |
| --- | --- |
| Tempo de ciclo | Tempo entre recebimento e registro |
| Taxa de erro | Incidência de erros conforme definição da medição |
| Taxa de exceção | Proporção de itens rejeitados pela validação; qualidade da entrada |
| Capacidade liberada | Tempo humano disponibilizado para outras tarefas |

Taxa de exceção no exemplo de 25 registros com dois inválidos: `2 ÷ 25 × 100 = 8%`. Uma rejeição correta não é necessariamente falha técnica da automação.

### Exercícios de fixação

1. Quais são os três critérios da matriz de seleção e sua pontuação máxima?
2. 1.200 tarefas de três minutos correspondem a quantas horas?
3. Ganho anual de R$ 3.000 e custo total de R$ 1.440: qual o ROI?
4. Investimento inicial de R$ 480 e economia líquida mensal de R$ 170: qual o payback?
5. Por que esquecer manutenção aumenta artificialmente o ROI? Como registrar ganho por horas liberadas sem afirmar redução de salário indevida?

<details>
<summary>Gabarito comentado — Aula 15</summary>

1. Volume, regras claras e estabilidade; máximo 15.
2. 60 horas: `1.200 × 3 ÷ 60`.
3. 108,3%: `(3.000 − 1.440) ÷ 1.440 × 100`.
4. Aproximadamente 2,8 meses: `480 ÷ 170`.
5. A manutenção faz parte do custo; ignorá-la reduz artificialmente o denominador e aumenta o ganho líquido aparente. Horas liberadas são capacidade redirecionada, salvo evidência de economia financeira efetiva.

</details>

---

## 4. Aula 16 — Conclusão do fluxo e responsabilidade

Referência: PDF da Unidade 4, páginas 40–54.

### O fluxo integrado: entrada, decisão e saída

O projeto reúne o que foi estudado desde a primeira unidade. Na entrada, o gatilho inicia a leitura e a extração; na decisão, duas condições avaliam cada nota; na saída, o bot lança as notas válidas e retorna a confirmação.

```mermaid
flowchart TD
    subgraph Entrada
        A[Gatilho manual para prática] --> B[Ler arquivo CSV]
        B --> C[Extract from File]
    end
    subgraph Decisao[Decisão]
        C --> D{Nota entre 0 e 10?}
        D -->|Sim| E{Nota maior que 5?}
        D -->|Não| F[Edit Fields - registro de erro]
        E -->|Sim| G[Edit Fields - acima da média]
        E -->|Não| H[Edit Fields - recuperação]
    end
    subgraph Saida[Saída]
        G --> I[Puppeteer - lançar nota]
        H --> J[Puppeteer - lançar nota]
        I --> K[No Operation - fim]
        J --> K
        F --> K
    end
```

O gatilho por evento é a proposta conceitual da Central de Notas; a execução manual é usada para testes conforme a orientação das unidades anteriores. O diagrama é esquemático. Os registros podem ter nomes diferentes, e o alerta ao professor pode ser configurado no tratamento de exceção.

### Substituir valores fixos por dados da linha atual

Na Aula 10, o bot digitava sempre a mesma pessoa. Agora, a operação Run Custom Script do nó Puppeteer é executada para cada item, no cenário apresentado. `$json` representa os dados do item corrente. O campo do script precisa estar no modo Expression, para que o n8n substitua as expressões pelos valores recebidos.

| Expressão no n8n | Origem |
| --- | --- |
| `{{ $json['Nome do aluno'] }}` | Nome da linha atual, chave com espaços |
| `{{ $json.Disciplina }}` | Disciplina |
| `{{ $json.Nota }}` | Nota |

A capitalização e os espaços devem coincidir exatamente com a saída do nó de extração. Em Python, a diferença é semelhante a acessar `registro['Nome do aluno']` e `registro['nome do aluno']`: são chaves distintas.

Script do exemplo da Aula 16, destinado ao campo Expression do nó do n8n, e não a execução direta em JavaScript comum:

```javascript
await $page.goto('https://central-notas.netlify.app');
await $page.type('#aluno', '{{ $json['Nome do aluno'] }}');
await $page.type('#disciplina', '{{ $json.Disciplina }}');
await $page.type('#nota', '{{ $json.Nota }}');
await $page.click('#enviar');
await $page.waitForSelector('#popup-sucesso[open]');
const titulo = await $page.$eval('#popup-titulo', el => el.textContent);
const nota = await $page.$eval('#resultado-nota', el => el.textContent);
return [{ json: { titulo, nota } }];
```

As expressões com chaves duplas são resolvidas pelo n8n antes da execução do script. O exemplo didático usa interpolação direta em strings; nomes com apóstrofo ou outros caracteres especiais podem quebrar a sintaxe. Em produção, é necessário transportar valores com serialização e escape apropriados, em vez de presumir que todo dado externo é seguro para interpolar em código. O PDF orienta buscar ajuda no fórum se ocorrer esse problema. Usar somente dados fictícios no formulário público de demonstração.

### Procedimento de montagem

1. Abrir o fluxo das Aulas 5–8 e conferir leitura e extração de registros.
2. Conferir a validação inclusiva de 0 a 10 (AND).
3. Conferir o IF de negócio: estritamente maior que 5.
4. Inserir Puppeteer depois do Edit Fields do caminho acima da média.
5. Configurar Run Custom Script no modo Expression.
6. Repetir o nó no caminho de recuperação. Não ligar notas inválidas ao robô.
7. Testar uma cópia com cinco linhas antes de processar o arquivo completo.
8. Conferir saídas dos robôs, histórico e contagem do nó final.

O professor relata aproximadamente 12 segundos para 25 linhas no ambiente de demonstração. O tempo real depende da máquina, da rede e da configuração. Não se trata de uma meta garantida.

### A conta precisa fechar: processados versus lançados

A contagem de itens no último nó inclui todos os caminhos que convergem nele. O total de lançamentos conta somente notas válidas aceitas pelo formulário.

$$
Total = Lançadas + Rejeitadas
$$

$$
Lançadas = Acima\ da\ média + Recuperação
$$

```mermaid
flowchart TD
    A[25 registros] --> B{Validação}
    B -->|2| C[Rejeitados e registrados]
    B -->|23| D{Classificação}
    D -->|15| E[Acima da média]
    D -->|8| F[Recuperação]
    E --> G[23 lançamentos válidos]
    F --> G
    C --> H[25 itens no nó final]
    G --> H
```

| Indicador | Quantidade |
| --- | ---: |
| Registros lidos | 25 |
| Inválidos rejeitados | 2 |
| Notas válidas | 23 |
| Acima da média | 15 |
| Recuperação | 8 |
| Notas lançadas | 23 |
| Itens no último No Operation | 25 |

O total final não comprova sozinho a correção de cada lançamento. Também conferir a identidade do aluno, os dados registrados e a confirmação devolvida. A reconciliação supõe que nenhum item se perde ou se duplica no percurso e que cada ramo retorna um item por registro.

**Exercício adicional:** entram 80 registros. Seis são inválidos e 22 dos válidos vão para recuperação. Válidos = 80 − 6 = 74; acima da média = 74 − 22 = 52; lançados = 74; nó final = 80, quando todos os ramos chegam a ele. Não confundir 74 lançamentos com 80 itens tratados.

### Diagnóstico de erros

| Erro | Consequência | Ação |
| --- | --- | --- |
| Puppeteer em apenas um caminho válido | Alunos de recuperação ou acima da média não são lançados | Conferir os dois ramos |
| Valores fixos no script | Repetição de lançamento da mesma pessoa | Usar dados do item atual |
| Script em modo Fixed | Expressões não substituídas | Usar Expression e conferir destaque das expressões |
| Nome de coluna diferente | Campo vazio ou não localizado | Conferir saída da extração |
| Apóstrofo em nome | Pode quebrar string interpolada | Rever serialização; consultar orientação da disciplina |
| Operador maior ou igual a 5 | Nota 5 classificada incorretamente | Usar maior que 5 |
| Seletor ou URL incorretos | Elemento não localizado | Conferir formulário e script |
| Executar lote completo sem teste | Erros aparecem após vários registros | Testar poucas linhas e conferir saídas |

Plano B: concluir o fluxo até as decisões, executar o lançamento avulso da Aula 10 com nota fictícia e descrever como os demais registros seriam processados.

### ROI previsto versus ROI real

Na Aula 15, a construção ainda era uma estimativa. Depois da implementação, substituir as estimativas por medições disponíveis, deixando explícito o que continua estimado.

Exemplo fictício do professor: construção prevista de 12 horas, realizada em 20 horas. Valor da hora de R$ 40. Ganho anual e custos recorrentes permanecem iguais no exercício.

| Indicador | Previsto | Revisado |
| --- | ---: | ---: |
| Horas de construção | 12 h | 20 h |
| Custo de construção | R$ 480 | R$ 800 |
| Custos recorrentes anuais | R$ 960 | R$ 960 |
| Custo total ano 1 | R$ 1.440 | R$ 1.760 |
| Ganho anual | R$ 3.000 | R$ 3.000 |
| ROI | 108,3% | 70,5% |
| Payback | 2,8 meses | 4,7 meses |

$$
ROI=\frac{3000-1760}{1760}\times100\%=70{,}5\%
$$

$$
Payback=\frac{800}{170}\approx4{,}7\ meses
$$

A diferença não significa que a previsão era inútil. O objetivo é compreender a causa e melhorar as próximas estimativas. Se as horas não foram registradas, não apresentar como medida real. Um ROI positivo não elimina a necessidade de avaliar riscos, alternativas e premissas.

### Responsabilidade humana

A automação não transfere responsabilidade moral à máquina. O robô é uma ferramenta. Quem projeta, programa, decide utilizar e opera o processo possui responsabilidades conforme seu papel e o contexto. Dizer apenas "foi o sistema" não explica uma falha nem resolve suas consequências.

| Controle técnico | Contribuição para responsabilidade |
| --- | --- |
| Validação | Impedir entradas evidentemente inválidas |
| Log | Registrar ocorrências e motivos |
| Histórico e auditoria | Reconstruir ações e resultados |
| Versionamento | Identificar mudanças e recuperar funcionamento |
| Tratamento de exceção | Encaminhar problemas e decisões que exigem julgamento |
| Supervisão | Conferir resultados e corrigir consequências |

Uma nota dentro de 0 a 10 pode estar errada por outro motivo, como digitação equivocada do professor. Validação de intervalo é importante, mas não garante verdade de toda informação recebida.

### LGPD — Lei Geral de Proteção de Dados

A aula aplica a Lei 13.709/2018 à Central de Notas. Notas associadas aos nomes de alunos são dados pessoais. A disciplina agrupa quatro temas diretamente relevantes:

| Princípio ou grupo | Aplicação ao case |
| --- | --- |
| Finalidade | Utilizar os dados para a finalidade legítima do lançamento; avaliar compatibilidade e base legal antes de novo uso |
| Necessidade | Tratar somente dados necessários à finalidade |
| Segurança | Proteger credenciais, arquivos e instância do n8n |
| Transparência e prestação de contas | Demonstrar como e quando os dados foram tratados, manter rastreabilidade adequada |

```mermaid
flowchart TD
    A[Receber dados acadêmicos] --> B[Definir finalidade e base legal]
    B --> C[Minimizar campos]
    C --> D[Restringir acesso]
    D --> E[Validar e processar]
    E --> F[Registrar operação de forma adequada]
    F --> G[Revisar exceções e prestar contas]
```

Não usar nomes e notas reais no site de demonstração. Em produção, o destino deve ser o ambiente autorizado pela instituição. Logs e históricos também podem conter dados pessoais: acesso e retenção precisam ser compatíveis com a finalidade. Registrar tudo indiscriminadamente não equivale a boa governança.

### Dilemas éticos

O texto-base propõe reflexões, não respostas únicas:

1. **Eficiência e trabalho:** horas liberadas podem permitir realocação para tarefas de maior valor; avaliar impacto humano e não apresentar demissões como resultado inevitável.
2. **Decisões automatizadas:** decisões sobre reprovação ou outras consequências relevantes exigem critérios claros, possibilidade de revisão e atenção aos direitos dos titulares. O art. 20 da LGPD prevê direito de solicitar revisão de decisões tomadas unicamente com base em tratamento automatizado de dados pessoais que afetem interesses do titular. Isso não equivale a afirmar que toda automação é proibida ou que a lei exige, em qualquer situação, revisão humana obrigatória. A apostila reproduz o conteúdo estudado, sem atualização jurídica independente.
3. **Limites da automação:** capacidade técnica de extrair dados de sites de terceiros não implica autorização. Avaliar finalidade, permissões, privacidade e condições de uso antes de automatizar interações externas.

### Fechamento do case e documentação

O material sugere guardar BPMN, JSON exportado do workflow, planilha de ROI e evidência de execução. Esses elementos podem servir a um projeto de portfólio, desde que os dados sejam fictícios ou adequadamente autorizados, credenciais sejam removidas e as implementações realmente tenham sido concluídas e testadas. Esta apostila descreve a prática proposta, sem afirmar que ela foi executada.

### Exercícios de fixação

1. Por que o script precisa usar `$json` em vez de um nome fixo?
2. Em 80 registros, seis são inválidos e 22 válidos estão em recuperação. Quantas notas acima da média, quantas lançadas e quantos itens no nó final?
3. A construção subiu de R$ 480 para R$ 800. Com R$ 3.000 de ganho anual e R$ 960 de custos recorrentes anuais, qual o ROI revisado?
4. Por que "foi o sistema" não é uma justificativa suficiente?
5. Por que não usar dados reais de estudantes no formulário público de demonstração?

<details>
<summary>Gabarito comentado — Aula 16</summary>

1. Cada item representa outra linha do CSV. A expressão utiliza os dados do registro corrente, em vez de repetir a mesma pessoa.
2. 52 acima da média, 74 notas lançadas e 80 itens no nó final se todos os caminhos convergirem sem perdas ou duplicações.
3. Custo total de R$ 1.760. ROI = `(3.000 − 1.760) ÷ 1.760 × 100` = 70,5%.
4. A máquina é ferramenta; os responsáveis pelo projeto e operação precisam investigar, corrigir e responder pela falha.
5. Nomes e notas são dados pessoais. Finalidade, necessidade e segurança exigem tratamento adequado e ambiente autorizado; a demonstração utiliza dados fictícios.

</details>

---

## 5. Revisão integrada e fórmulas

### Associações para recordar

| Conceito | Associação mental |
| --- | --- |
| API | Comunicação entre sistemas |
| REST | Recurso, verbo e resposta |
| API key | Chave secreta |
| OAuth | Acesso autorizado por token |
| HTTP Request | Montar a requisição sem conector pronto |
| iPaaS | Central de integrações |
| Self-hosted | Infraestrutura administrada pela organização |
| SaaS | Software administrado pelo fornecedor |
| Vendor lock-in | Custo de sair |
| ROI | Quanto o investimento retornou em relação ao custo |
| Payback | Quanto tempo leva para recuperar o investimento inicial |
| CoE | Priorizar, padronizar e acompanhar automações |
| LGPD | Tratamento responsável de dados pessoais |

### Quadro de fórmulas

| Cálculo | Fórmula | Dica |
| --- | --- | --- |
| Ligações ponto a ponto | `N × (N − 1) ÷ 2` | Não contar cada par duas vezes |
| Créditos Make (modelo do curso) | `itens × módulos` | Cada item percorre os módulos |
| Horas liberadas | `volume × minutos por tarefa ÷ 60` | Converter minutos em horas |
| Ganho por tempo | `horas × valor da hora` | Capacidade valorada |
| Ganho por erros evitados | `erros × custo de retificação` | Declarar premissas |
| Ganho total | `ganho por tempo + ganho por erros` | Somar benefícios do mesmo período |
| Custo do primeiro ano | `construção + operação anual + manutenção anual` | Incluir recorrência |
| ROI percentual | `(ganho − custo) ÷ custo × 100` | Subtrair, dividir, converter |
| Economia mensal | `(ganho anual − recorrência anual) ÷ 12` | Não descontar construção novamente |
| Payback em meses | `construção ÷ economia mensal líquida` | Investimento inicial dividido pelo ganho mensal líquido |
| Lançamentos válidos | `total − inválidos` | Recuperação também é válida |
| Acima da média | `válidos − recuperação` | Não incluir inválidos |
| Taxa de exceção | `rejeitados ÷ total × 100` | Medida da qualidade da entrada |

### Pegadinhas de avaliação

- Ausência de conector específico não significa ausência de API.
- HTTP 401 não é sinônimo de erro de URL.
- Um IF depois de uma lista de 14 itens avalia 14 itens no cenário estudado.
- iPaaS reduz a malha ponto a ponto, mas não elimina todas as regras de integração.
- Self-hosted gratuito não significa custo operacional zero.
- Exportar workflow JSON facilita portabilidade entre instâncias compatíveis, não migração automática para qualquer ferramenta.
- ROI usa ganho líquido dividido pelo custo total; payback usa investimento inicial dividido pela economia líquida periódica.
- Não ignorar manutenção nem misturar valores mensais com anuais.
- ROI previsto não deve ser apresentado como medido sem evidência.
- Nota 5 pertence à recuperação, mas deve ser lançada.
- No Operation inclui rejeitados quando todos os ramos convergem; confirmação do bot conta apenas lançamentos válidos.
- Automação não elimina responsabilidade humana.
- Dados pessoais reais não devem ser enviados ao formulário público de testes.

### Simulado integrado

1. I: API key é sempre um token temporário obtido após autorização do dono da conta. II: OAuth permite autorização sem fornecer a senha ao aplicativo. Julgue.
2. I: o HTTP Request permite integrar um serviço sem conector pronto. II: ele configura diretamente a requisição para a API disponível. Julgue e relacione.
3. I: software Community gratuito significa custo total zero. II: self-hosted exige infraestrutura e administração. Julgue.
4. I: manutenção deve ser incluída no ROI. II: omitir manutenção reduz artificialmente o custo calculado. Julgue e relacione.
5. Uma organização possui 12 sistemas. Quantos pares ponto a ponto podem existir?
6. Um cenário de quatro módulos processa 300 itens por mês, com um crédito por ação. Qual consumo estimado?
7. Ganho anual de R$ 1.500, construção de R$ 480, operação anual de R$ 480 e manutenção anual de R$ 480. Calcule ROI e payback.
8. Entram 50 registros, três são inválidos e 17 válidos vão para recuperação. Calcule acima da média, lançados e total final.
9. I: é insuficiente atribuir a falha apenas ao robô. II: a responsabilidade permanece com quem projeta e opera o processo. Julgue e relacione.
10. Uma nota é rejeitada na validação e registrada corretamente no histórico. Isso necessariamente representa falha técnica do workflow?

<details>
<summary>Gabarito comentado — Revisão integrada</summary>

1. F/V. A primeira confunde API key com o mecanismo de autorização apresentado para OAuth.
2. V/V, II justifica I, desde que a API seja adequada e acessível.
3. F/V. Software gratuito não elimina o custo de operar a infraestrutura.
4. V/V, II justifica I. O custo precisa refletir a operação real.
5. `12 × 11 ÷ 2 = 66` pares.
6. `4 × 300 = 1.200` créditos.
7. Custo total R$ 1.440; ROI de 4,2%; economia mensal `(1.500 − 960) ÷ 12 = 45`; payback `480 ÷ 45 = 10,7 meses`.
8. 47 válidos, 30 acima da média, 47 lançados e 50 itens no final, nas premissas do fluxo.
9. V/V, II justifica I. A máquina não assume responsabilidade moral pelas decisões humanas.
10. Não. A rejeição pode ser o comportamento correto de uma regra de validação.

</details>

### Exercício discursivo de integração

Uma rede de faculdades possui dez sistemas e usa conexões ponto a ponto. O sistema financeiro oferece API REST, mas a plataforma não possui conector específico. Explique como integrar o financeiro, calcule o máximo de ligações e apresente um custo a avaliar em uma iPaaS SaaS.

<details>
<summary>Modelo de resposta comentada</summary>

Uma API REST disponibiliza recursos identificados por endereços, operações expressas por verbos HTTP e respostas normalmente em JSON acompanhadas de código de status. Sem conector pronto, o nó HTTP Request configura método, URL, parâmetros, cabeçalhos e autenticação conforme a documentação, permitindo integrar diretamente o sistema financeiro sem simular a interface.

Entre dez sistemas, o máximo de ligações ponto a ponto é `10 × 9 ÷ 2 = 45`. Uma iPaaS centraliza os conectores, a orquestração, o monitoramento e a governança, reduzindo a necessidade de manter cada par diretamente conectado. Em uma topologia central simplificada, os dez sistemas se conectariam ao hub por dez ligações, embora ainda existam regras e fluxos a implementar.

Na contratação SaaS, deve-se avaliar o custo recorrente conforme o volume, por exemplo créditos consumidos pelos módulos executados. Também é relevante considerar vendor lock-in e o eventual custo de migração.

</details>

## Referências

- UniFECAF. [Low-Code Process Automation — Unidade IV](../materiais/unidade-04-integracao-estrategia-e-responsabilidade.pdf), PDF de 60 páginas, aulas 13–16.
- Serviços e ferramentas citados no material: [ViaCEP](https://viacep.com.br/), [BrasilAPI](https://brasilapi.com.br/), [n8n](https://n8n.io/), [Make](https://www.make.com/) e [MuleSoft](https://www.mulesoft.com/).
- Lei Geral de Proteção de Dados Pessoais, Lei 13.709/2018, conforme a referência e interpretação didática do PDF.
- Exemplos, diagramas e exercícios complementares do intensivo de estudo.
