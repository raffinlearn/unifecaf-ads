# Low-Code Process Automation — Unidade 01

> Fundamentos de lógica, modelagem de processos e automação Low-Code — UniFECAF.

[Material didático original](../materiais/unidade-01-fundamentos-e-modelagem-de-processos.pdf)

Apostila de estudo baseada no PDF da Unidade 1 e nos conceitos avaliados no questionário da unidade. Os exemplos em Python e os diagramas Mermaid são complementos didáticos.

## Roteiro de estudo

O percurso desta unidade é compreender a lógica, desenhar o processo, identificar responsáveis, conferir as regras e preparar o ambiente de execução. Cada aula apresenta teoria, demonstração e revisão.

```mermaid
flowchart LR
 A[Entender a lógica] --> B[Fluxograma] --> C[BPMN] --> D[Validar o modelo] --> E[n8n]
```

---

## 1. Aula 1 — Lógica de programação, fluxogramas e HTTP

### Low Code

Abordagem que reduz a necessidade de escrever código tradicional por meio de componentes visuais e configurações. Na disciplina, o objetivo é automatizar processos de negócio repetitivos. Antes de implementar uma automação, é necessário compreender o processo e suas regras.

### Programação tradicional versus Low Code

Imagine que uma secretaria recebe centenas de registros diariamente. Podemos escrever um programa para ler, validar e salvar os dados ou configurar componentes visuais que realizam essas mesmas tarefas.

```mermaid
flowchart LR
 A[Ler CSV] --> B[Validar] --> C[Salvar] --> D[Notificar]
```

A lógica não desaparece: muda a forma de implementá-la. Low Code não significa necessariamente ausência de código.

### Estruturas fundamentais

| Estrutura | Finalidade                                   | Exemplo                                      |
| --------- | -------------------------------------------- | -------------------------------------------- |
| Sequência | Executar atividades em uma ordem definida    | Abrir a planilha, ler dados e registrar nota |
| Decisão   | Escolher um caminho conforme uma condição    | Verificar se a nota é maior que 5            |
| Repetição | Executar novamente um conjunto de atividades | Processar cada linha da planilha             |

Uma repetição pode conter uma sequência e decisões. Não confundir as etapas executadas dentro de uma iteração com a estrutura que repete essas etapas.

#### Sequência: qual é a próxima ação?

```mermaid
flowchart TD
 A[Abrir planilha] --> B[Ler dados] --> C[Registrar nota]
```

Cada instrução depende da ordem definida.

#### Decisão: qual caminho seguir?

```mermaid
flowchart TD
 A{Nota maior que 5?} -->|Sim| B[Seguir para lançamento]
 A -->|Não| C[Incluir na recuperação]
 C --> B
```

Em Python, essa escolha equivale a um `if/else`. A condição é estritamente maior que 5, não maior ou igual.

#### Repetição: preciso executar novamente?

```mermaid
flowchart TD
 A{Ainda há linhas?} -->|Sim| B[Ler e processar próxima linha]
 B --> A
 A -->|Não| C([Fim])
```

```python
for linha in planilha:
    ler_dados(linha)
    verificar_nota(linha)
    registrar_nota(linha)
```

O `for` representa a repetição; as três instruções internas representam a sequência. É possível combinar as estruturas dentro de um mesmo algoritmo.

### Fluxograma

Representação gráfica da lógica de um algoritmo ou processo. A ferramenta utilizada na disciplina é o [draw.io](https://app.diagrams.net/).

| Símbolo                          | Significado                  |
| -------------------------------- | ---------------------------- |
| Terminador (oval ou arredondado) | Início ou fim                |
| Retângulo                        | Ação ou atividade            |
| Losango                          | Decisão                      |
| Paralelogramo                    | Entrada ou saída de dados    |
| Seta                             | Direção e sequência do fluxo |

O fluxograma permite representar a sequência, as decisões e as repetições, mas não oferece elementos próprios padronizados para representar responsáveis e a comunicação entre eles, conforme a comparação apresentada no texto-base.

### HTTP

HTTP (Hypertext Transfer Protocol) é um protocolo de comunicação que permite a troca de informações por meio de requisições e respostas entre cliente e servidor.

Exemplo: a automação envia uma solicitação de lançamento de nota ao sistema acadêmico e recebe uma confirmação. HTTP não é uma notação de fluxograma nem representa decisões.

```mermaid
sequenceDiagram
 participant C as Cliente - automação
 participant S as Servidor - sistema acadêmico
 C->>S: Requisição HTTP para lançar nota
 S-->>C: Resposta com confirmação
```

> **Revisão da Aula 1:** sequência organiza a ordem; decisão escolhe o caminho; repetição executa novamente; HTTP comunica sistemas. Primeiro compreendemos o processo, depois o automatizamos.

## 2. Estudo de caso — Central de Notas Automatizada

A secretaria recebe uma planilha de notas do professor e registra os dados no sistema acadêmico, linha por linha.

| Elemento      | Descrição                                                       |
| ------------- | --------------------------------------------------------------- |
| Entrada       | Planilha de notas enviada pelo professor                        |
| Processamento | Leitura, verificação e lançamento das notas                     |
| Saída         | Notas lançadas, confirmação ao professor e lista de recuperação |
| Responsáveis  | Professor, Secretaria acadêmica e Sistema acadêmico             |

**Regra de negócio:** nota maior que 5 segue diretamente para lançamento; nota menor ou igual a 5 inclui o aluno na lista de recuperação antes do lançamento. Ambas são lançadas.

```mermaid
flowchart TD
    A([Início]) --> B[Abrir planilha e formulário]
    B --> C{Há alunos pendentes?}
    C -->|Sim| D[Ler próxima linha]
    D --> E{Nota maior que 5?}
    E -->|Sim| G[Digitar e enviar nota]
    E -->|Não| F[Incluir aluno na recuperação]
    F --> G
    G --> H[Registrar lançamento e devolver confirmação]
    H --> I[Conferir confirmação]
    I --> C
    C -->|Não| J[Avisar professor e enviar lista de recuperação]
    J --> K([Fim])
```

Exemplo equivalente em Python (pseudocódigo):

```python
for aluno in alunos:
    if aluno.nota <= 5:
        adicionar_recuperacao(aluno)
    lancar_nota(aluno)
```

| Nota | Recuperação? | Lançamento? |
| ---- | ------------ | ----------- |
| 3    | Sim          | Sim         |
| 5    | Sim          | Sim         |
| 5,1  | Não          | Sim         |
| 8    | Não          | Sim         |

A recuperação é uma atividade adicional, não um impedimento ao lançamento. Com notas 2, 4, 5, 7 e 9, são cinco lançamentos e três alunos em recuperação.

## 3. Aula 2 — BPMN 2.0

BPMN (Business Process Model and Notation) é uma notação gráfica padronizada para modelar processos de negócio, mantida pela OMG (Object Management Group). A ferramenta de modelagem utilizada no curso é o [bpmn.io](https://bpmn.io/).

| Elemento                | Representação e função                                                   |
| ----------------------- | ------------------------------------------------------------------------ |
| Evento de início        | Círculo com borda fina; início do processo                               |
| Evento intermediário    | Acontecimento durante o processo                                         |
| Evento de fim           | Círculo com borda grossa; encerramento                                   |
| Atividade               | Retângulo de cantos arredondados; tarefa executada                       |
| Gateway exclusivo (XOR) | Losango com X; seleciona um caminho por passagem                         |
| Raia (lane)             | Agrupa atividades por responsável                                        |
| Piscina (pool)          | Quadro do participante, como a Faculdade no case                         |
| Fluxo de sequência      | Seta contínua; ordem de execução, inclusive entre raias da mesma piscina |
| Fluxo de mensagem       | Seta descontínua; comunicação entre participantes                        |

**Nota sobre a terminologia:** o PDF descreve fluxos de mensagem como comunicação entre responsáveis de raias diferentes. Na especificação formal BPMN, o fluxo de mensagem conecta participantes de piscinas distintas; o fluxo de sequência pode atravessar raias da mesma piscina. Para questões sobre o texto-base, reconhecer a formulação da faculdade.

### Fluxograma x BPMN

| Fluxograma                                                                      | BPMN                                                            |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Representa a lógica do processo                                                 | Representa a lógica e as responsabilidades de forma padronizada |
| Não possui elementos próprios padronizados para responsabilidades e comunicação | Possui raias e elementos de comunicação                         |
| Ferramenta do curso: draw.io                                                    | Ferramenta do curso: bpmn.io                                    |

**Raia = quem faz; gateway = qual caminho seguir; atividade = o que fazer; evento = o que acontece.**

### Demonstração: responsabilidades e decisões

Imagine uma loja virtual: o cliente realiza o pedido, o sistema valida e o estoque separa e despacha o produto. O BPMN permite identificar a responsabilidade de cada participante, além da ordem das tarefas.

No caso da faculdade, podemos representar as três raias de forma esquemática com Mermaid. O desenho abaixo é uma aproximação didática, não um arquivo BPMN formal.

```mermaid
flowchart TD
 subgraph Faculdade
  subgraph Professor
   A([Início]) --> B[Enviar planilha]
  end
  subgraph Secretaria
   C[Abrir planilha e formulário] --> D{Há pendências?}
   D -->|Sim| E[Ler linha]
   E --> F{Nota maior que 5?}
   F -->|Sim| H[Digitar e enviar nota]
   F -->|Não| G[Incluir na recuperação]
   G --> H
   I[Conferir confirmação] --> D
   D -->|Não| J[Avisar professor e enviar lista]
   J --> K([Fim])
  end
  subgraph Sistema_academico[Sistema acadêmico]
   L[Registrar nota] --> M[Devolver confirmação]
  end
  B --> C
  H --> L
  M --> I
 end
```

### BPMN da Central de Notas

- Professor: envia a planilha.
- Secretaria: abre a planilha e o formulário, lê linhas, verifica notas, organiza recuperação, envia lançamentos e confere confirmações.
- Sistema acadêmico: registra lançamentos e devolve confirmações.
- Primeiro gateway exclusivo: verifica se existem alunos pendentes (`pendentes > 0`), controlando a repetição. Quando não há mais pendências, avisa-se o professor, envia-se a lista de recuperação e encerra-se o processo.
- Segundo gateway exclusivo: verifica `nota > 5`, determinando se é necessária a inclusão na recuperação. Os caminhos voltam a se encontrar antes do lançamento.

Um gateway exclusivo pode ter várias saídas possíveis, mas apenas uma é percorrida em cada passagem. Isso não impede que os caminhos se reencontrem depois.

> **Revisão da Aula 2:** BPMN é uma notação, não uma plataforma de execução. A OMG mantém o padrão, as raias organizam responsabilidades e os gateways controlam decisões. Um gateway exclusivo percorre somente uma saída por passagem, mesmo que os caminhos se reencontrem posteriormente.

## 4. Aula 3 — Modelagem prática e validação

A prática proposta consiste em refazer os diagramas em draw.io e bpmn.io sem consultar o gabarito. Não possui nota ou entrega obrigatória; serve à autoverificação.

Uma automação pode executar sem erros técnicos e mesmo assim violar uma regra de negócio. Por exemplo, deixar de lançar notas em recuperação.

### Regra de negócio x tratamento de exceção

| Regra de negócio                                       | Tratamento de exceção                       |
| ------------------------------------------------------ | ------------------------------------------- |
| Define o comportamento esperado para situações válidas | Trata situações anormais ou dados inválidos |
| Nota 3: recuperação                                    | Nota 15: dado inválido                      |
| Nota 8: acima da média                                 | Campo de nota em branco: dado inválido      |

Primeiro, verifica-se a validade do dado; depois, aplica-se a regra de negócio. Uma nota 15 passaria pelo teste `nota > 5`, mesmo sendo inválida. O tratamento formal de exceções será aprofundado nas aulas posteriores (Aula 8, conforme a indicação desta unidade).

### Demonstração: um fluxo que funciona pode estar errado

**Modelo incorreto:**

```mermaid
flowchart TD
 A{Nota maior que 5?} -->|Sim| B[Lançar nota]
 A -->|Não| C[Incluir na recuperação]
 B --> D([Fim])
 C --> D
```

O caminho da recuperação termina sem lançar a nota. A automação pode executar sem falhas técnicas, mas o resultado viola a regra de negócio.

**Modelo correto:**

```mermaid
flowchart TD
 A{Nota maior que 5?} -->|Sim| B[Lançar nota]
 A -->|Não| C[Incluir na recuperação]
 C --> B --> D([Fim])
```

### Demonstração: validar antes de classificar

```mermaid
flowchart TD
 A[Receber nota] --> B{Nota válida?}
 B -->|Não| C[Tratar exceção]
 B -->|Sim| D{Nota maior que 5?}
 D -->|Sim| E[Lançar nota]
 D -->|Não| F[Incluir na recuperação]
 F --> E
```

Exemplo complementar em Python, considerando notas numéricas de 0 a 10:

```python
if nota is None or not 0 <= nota <= 10:
    raise ValueError("Nota inválida")

if nota <= 5:
    adicionar_recuperacao(aluno)

lancar_nota(aluno)
```

O exemplo não é uma implementação exigida pela Aula 3. A ideia é distinguir dados inválidos de resultados válidos que exigem ações diferentes. Campos textuais vazios também precisam de validação apropriada antes da comparação numérica.

### Autoverificação dos diagramas

- Existem início e fim?
- A repetição possui condição de continuidade e encerramento?
- Os caminhos da recuperação e acima da média chegam ao lançamento?
- No BPMN, as raias identificam os responsáveis corretamente?
- Os gateways representam decisões, e não responsáveis?

> **Revisão da Aula 3:** uma nota baixa é uma situação normal; uma nota inválida é uma exceção. A modelagem ajuda a identificar problemas antes da execução.

## 5. Aula 4 — Introdução ao n8n

O n8n é uma plataforma Low Code de automação de workflows. A versão Community apresentada no curso é gratuita, não exige cartão de crédito e pode ser executada localmente.

- **Node (nó):** componente que representa uma etapa do fluxo.
- **Workflow:** conjunto de etapas conectadas que implementa uma automação.
- **Node.js:** ambiente para executar JavaScript fora do navegador, necessário à forma de execução ensinada.
- **LTS (Long Term Support):** versão com suporte de longo prazo. O PDF recomenda uma versão LTS compatível e indica a faixa 20.19 a 24.x do Node.js. Essa faixa é a referência do material didático, não uma verificação dos requisitos atuais do software.

### Ambiente local

1. Verificar o Node.js com `node -v`.
2. Instalar versão LTS compatível, se necessário.
3. Executar `npx n8n`, que baixa o pacote quando necessário e o executa sem instalação global separada.
4. Acessar `http://localhost:5678` pelo navegador.
5. Criar a conta local de proprietário da instância no primeiro acesso.

O navegador apresenta a interface; o terminal mantém o servidor local em execução no método ensinado. Fechar o terminal pode interromper o servidor.

```mermaid
flowchart LR
 A[Node.js] --> B[Terminal: npx n8n] --> C[Servidor local] --> D[Navegador: localhost:5678]
```

Assim como numa aplicação FastAPI local, a interface cliente e o servidor são componentes distintos. Fechar o terminal que mantém o servidor ativo interrompe o serviço nesse modo de execução.

### Diagnóstico de erros

| Erro                                         | Causa ou orientação do PDF                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------ |
| `node` não reconhecido                       | Verificar instalação e PATH; abrir novo terminal                               |
| `npx` demora ou trava                        | Download inicial; se travado, cancelar com Ctrl+C e tentar novamente           |
| `ENOSPC`                                     | Falta de espaço; liberar disco (referência do PDF: 5 GB livres) e limpar cache |
| Pasta `_npx` não pode ser apagada no Windows | Renomear a pasta de cache, conforme orientação do material                     |
| Porta 5678 em uso                            | Outra aplicação ou instância anterior ocupa a porta                            |
| `localhost:5678` não abre                    | Verificar se o servidor continua rodando; tentar `127.0.0.1:5678`              |
| Erro de permissão (Linux/Mac)                | **Evitar `sudo`**; consultar configuração de permissões do npm                 |

Comandos de referência:

```powershell
node -v
npx n8n
npm cache clean --force
Rename-Item "$env:LOCALAPPDATA\npm-cache\_npx" "_npx_velha"
```

No Linux, o PDF exemplifica a instalação de uma versão compatível com `nvm install 22`.

Se a instalação não funcionar, o texto-base orienta procurar o fórum ou professor, informando a etapa e a mensagem de erro. **Não recomenda avançar para a Unidade 2 prática sem o n8n funcionando.**

### O laço vira lista de itens

No modelo da disciplina, cada linha de dados extraída do CSV torna-se um item da lista. Os nós processam os itens sem que seja necessário programar manualmente um `for`.

Exemplo: um CSV com 100 registros de dados gera 100 itens após a extração. A repetição continua existindo; a plataforma abstrai o laço. O processamento automático dos itens e a extração do CSV são etapas relacionadas, mas distintas.

#### Demonstração: da planilha aos itens

| Aluno  | Nota |
| ------ | ---: |
| Ana    |    8 |
| Bruno  |    4 |
| Carlos |    5 |

```mermaid
flowchart TD
 A[CSV com três registros] --> B[Extrair dados]
 B --> C[Item Ana: 8]
 B --> D[Item Bruno: 4]
 B --> E[Item Carlos: 5]
 C --> F[Processar lista de itens]
 D --> F
 E --> F
 F --> G[3 notas lançadas]
 F --> H[2 alunos em recuperação]
```

Em Python, escreveríamos `for aluno in alunos: processar_nota(aluno)`. No modelo de execução do n8n apresentado no curso, os nós normalmente processam os itens sem esse laço explícito. A leitura do arquivo e a extração dos registros são etapas distintas, detalhadas na Unidade 2.

> **Revisão da Aula 4:** Node.js executa JavaScript fora do navegador; n8n implementa workflows; a Community pode rodar localmente; o processamento automático não elimina a lógica de repetição.

## 6. Revisão dirigida — pontos de atenção para a prova

| Afirmação                                                                                             | Avaliação                                |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| HTTP representa decisões do fluxograma                                                                | Falsa                                    |
| O primeiro gateway do case controla a repetição                                                       | Verdadeira                               |
| Gateway exclusivo executa todos os caminhos simultaneamente                                           | Falsa                                    |
| Nota igual a 5 entra na recuperação e é lançada                                                       | Verdadeira                               |
| Nota em recuperação é um dado inválido                                                                | Falsa                                    |
| O teste `nota > 5` valida qualquer nota                                                               | Falsa                                    |
| Fluxograma possui elementos próprios padronizados para responsabilidades e comunicação                | Falsa, conforme o texto-base             |
| OMG mantém o BPMN                                                                                     | Verdadeira                               |
| A gratuidade do n8n explica a execução por `npx`                                                      | Falsa: são características independentes |
| Deve-se executar n8n com `sudo` diante de erro de permissão                                           | Falsa, conforme o PDF                    |
| As próximas aulas práticas não dependem do n8n                                                        | Falsa, conforme o PDF                    |
| O processamento de itens no n8n elimina a necessidade de escrever o laço manualmente no caso estudado | Verdadeira                               |

### Estratégia para questões de asserção I e II

1. Avaliar a asserção I isoladamente.
2. Avaliar a asserção II isoladamente.
3. Se ambas forem verdadeiras, verificar se II efetivamente explica I, e não apenas se trata do mesmo assunto.
4. Conferir palavras como `sempre`, `exclusivamente`, `apenas`, `automaticamente`, `maior que` e `maior ou igual`.
5. Ler a alternativa completa: a ordem das respostas pode mudar entre tentativas.

Exemplo importante: `npx n8n` permite executar o software sem instalação global separada, e o n8n Community é gratuito. Ambas as afirmações são verdadeiras, mas a gratuidade não explica o mecanismo de execução.

## 7. Exercícios de revisão ativa

Tente responder antes de abrir a explicação. As questões são inéditas, baseadas nos assuntos estudados e nas dificuldades identificadas durante o intensivo.

1. Uma planilha contém notas 2, 5 e 9. Quantas notas devem ser lançadas e quantos alunos entram na recuperação?
2. Por que o BPMN é mais adequado que um fluxograma tradicional quando precisamos identificar responsabilidades de forma padronizada?
3. Um gateway exclusivo possui duas saídas. Quantas são percorridas para cada avaliação da condição?
4. Asserção I: `npx n8n` permite executar o n8n sem instalação global separada. Asserção II: a versão Community é gratuita. Ambas são verdadeiras? A II justifica a I?
5. O que diferencia uma nota 3 de uma nota 15 na Central de Notas?
6. Qual é a orientação do PDF diante de um erro de permissão no Linux ou Mac? O que fazer se o n8n não funcionar antes da Unidade 2 prática?
7. Por que não é necessário escrever manualmente um `for` para processar os registros no fluxo estudado?

<details>
<summary>Conferir respostas comentadas</summary>

1. Três notas são lançadas; dois alunos entram na recuperação. Recuperação é uma atividade adicional.
2. O BPMN oferece elementos próprios padronizados, como raias e fluxos de mensagem, para modelar responsabilidades e interações.
3. Uma única saída por passagem. Caminhos distintos podem se reencontrar depois.
4. Ambas são verdadeiras, mas a II não justifica a I: custo e mecanismo de execução são características independentes.
5. Nota 3 é válida e prevista pela regra de negócio; nota 15 é um dado inválido e exige tratamento de exceção.
6. Evitar `sudo` e verificar permissões do npm. Procurar o fórum ou professor, descrevendo a etapa e o erro, antes de seguir para as atividades práticas dependentes do n8n.
7. Após a extração, cada linha vira um item e os nós processam a lista conforme o modelo de execução da plataforma. A repetição existe, mas é abstraída.

</details>

## 8. Referências de estudo

- UniFECAF. _Low-Code Process Automation — Unidade I_, PDF da disciplina, 48 páginas: lógica e HTTP (p. 4–14), BPMN (p. 15–22), prática (p. 26–33), n8n (p. 34–45) e revisão (p. 46–47).
- Questionário oficial da Unidade 1, material de estudo com oito questões.
- Ferramentas citadas no PDF: [draw.io](https://www.drawio.com/), [bpmn.io](https://bpmn.io/), [Node.js](https://nodejs.org/) e [documentação de instalação n8n](https://docs.n8n.io/hosting/installation/npm/).
