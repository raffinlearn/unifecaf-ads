# Low-Code Process Automation — Unidade 02

> Arquitetura, Implementação e Monitoramento de Automações Low-Code — UniFECAF.

[Material didático original](../materiais/unidade-02-arquitetura-e-monitoramento-low-code.pdf)

Apostila de estudo baseada no PDF da Unidade 2, nas aulas do intensivo e nos questionários estudados. Diagramas Mermaid, exemplos Python e exemplos de logs são complementos didáticos, não capturas da interface do n8n.

## Roteiro de estudo

```mermaid
flowchart LR
 A[Arquitetura] --> B[Gatilhos] --> C[Decisões e ramificações] --> D[Validação e monitoramento]
```

A Central de Notas é o caso de estudo que conecta as quatro aulas: receber um CSV, extrair registros, decidir o caminho de cada nota, registrar os resultados e tratar problemas.

---

## 1. Aula 5 — Arquitetura de plataformas Low Code

Referência: PDF da Unidade 2, páginas 3 a 10.

### Os três componentes fundamentais

Uma plataforma Low Code executa a lógica que anteriormente representamos com fluxogramas e BPMN. O motor de fluxo coordena as etapas, os conectores realizam operações e o modelo de execução descreve como os dados circulam.

| Componente | Responsabilidade | Analogia |
| --- | --- | --- |
| Workflow Engine | Coordenar a execução dos nós e encaminhar os resultados | Maestro de uma orquestra |
| Connectors | Abstrair operações e integrações | Funções ou bibliotecas prontas |
| Execution Model | Definir a transferência de dados entre nós | Argumentos e retornos de funções |

```mermaid
flowchart TD
 E[Workflow Engine] -. Coordena .-> A[Ler dados]
 E -. Coordena .-> B[Processar dados]
 E -. Coordena .-> C[Salvar dados]
 A -->|Dados| B -->|Resultado| C
```

### Motor de fluxo

O motor de fluxo executa os nós conforme as conexões e condições definidas. Não confundir com o gatilho, que determina quando a execução começa. Também não confundir com o conector, que implementa uma operação específica.

Em Python, a sequência poderia ser expressa assim:

```python
dados = ler_planilha()
resultado = processar_dados(dados)
salvar_resultado(resultado)
```

Em Low Code, as relações entre essas operações são configuradas visualmente. O motor interpreta essa estrutura e coordena a execução.

### Conectores e abstração

Abstrair significa esconder detalhes de implementação e disponibilizar uma interface de configuração. Um conector HTTP permite informar método, URL, autenticação e outros parâmetros sem escrever toda a comunicação de rede.

```python
import requests

response = requests.get("https://api.exemplo.com/alunos")
dados = response.json()
```

A URL é fictícia. A operação equivalente pode ser configurada em um nó HTTP Request. Ainda é necessário compreender os parâmetros e os dados envolvidos.

| Operação | Exemplo de componente |
| --- | --- |
| Comunicação HTTP | HTTP Request |
| Leitura e escrita de arquivo local | Read/Write Files from Disk |
| Extração de registros | Extract from File |
| Conversão para arquivo | Convert to File |
| Notificação | Conector de e-mail ou mensagem |

Um conector não é um mecanismo de reprocessamento. Reprocessar significa executar novamente uma operação após a correção de um problema.

### Modelo de execução: entrada e saída

Cada nó recebe dados (input), realiza uma operação e produz uma saída (output). O formato JSON representa dados estruturados, enquanto arquivos podem ser transportados como dados binários.

Entrada ilustrativa:

```json
{"Nome": "Ana", "Nota": 8}
```

Saída ilustrativa após classificação:

```json
{"Nome": "Ana", "Nota": 8, "Status": "Acima da média"}
```

```mermaid
flowchart LR
 A[Input JSON] --> B[Nó de processamento] --> C[Output JSON] --> D[Próximo nó]
```

O nome do campo importa: `Nota` e `nota` são chaves diferentes. Em Python, `aluno["Nota"]` acessa a chave com a capitalização exata; no n8n, o exemplo usa `{{ $json.Nota }}`.

### Central de Notas: leitura, extração, conversão e gravação

| Etapa | Nó | Operação | Resultado esperado no caso |
| --- | --- | --- | --- |
| 1 | Read/Write Files from Disk | Ler arquivo | Um item binário contendo o CSV |
| 2 | Extract from File | Extract From CSV | Um item JSON por linha de dados |
| 3 | Convert to File | Convert to CSV | Arquivo CSV convertido |
| 4 | Read/Write Files from Disk | Write File to Disk | Arquivo gravado no disco |

```mermaid
flowchart LR
 A[Ler CSV] -->|1 arquivo| B[Extract from File]
 B -->|25 itens JSON| C[Convert to File]
 C -->|Arquivo convertido| D[Gravar no disco]
```

Exemplo reduzido:

```csv
Nome,Disciplina,Nota
Ana,Matematica,8
Bruno,Matematica,4
Carlos,Matematica,5
```

Na leitura, existe um único item contendo o arquivo. Após a extração, existem três itens, um por aluno. O cabeçalho fornece os nomes dos campos, não é um aluno adicional. No arquivo de exemplo do curso, há 25 registros. O nó de conversão reúne os dados em um arquivo CSV no cenário descrito.

```mermaid
flowchart TD
 A[1 arquivo CSV] --> B[Extrair registros]
 B --> C[Ana - 8]
 B --> D[Bruno - 4]
 B --> E[Carlos - 5]
 C --> F[Converter para CSV]
 D --> F
 E --> F
```

Os nós do n8n normalmente trabalham sobre os itens recebidos sem que seja preciso escrever um `for` explicitamente para cada registro. A forma exata de processamento depende do nó e de sua configuração.

### Permissões de acesso a arquivos

O n8n restringe o acesso ao sistema de arquivos. Se um arquivo estiver fora das pastas autorizadas, pode aparecer `Access to the file is not allowed`, mesmo com caminho e conteúdo corretos.

Procedimento apresentado no material para PowerShell:

```powershell
$env:N8N_RESTRICT_FILE_ACCESS_TO="$env:USERPROFILE\Downloads"
npx n8n
```

A configuração deve ser definida antes de iniciar o n8n e vale para a sessão do terminal, na forma apresentada. Se o CSV estiver em Documentos, autorizar Downloads não resolve o acesso: mover o arquivo para a pasta permitida ou configurar a pasta correta são soluções possíveis.

```mermaid
flowchart TD
 A[Tentar ler arquivo] --> B{Pasta autorizada?}
 B -->|Sim| C[Prosseguir com leitura]
 B -->|Não| D[Access to the file is not allowed]
 D --> E[Rever pasta autorizada]
```

### Diagnóstico de erros

| Sintoma | Causa provável | Ação |
| --- | --- | --- |
| Access to the file is not allowed | Pasta não autorizada | Rever variável de acesso |
| Caminho incorreto | Endereço ou aspas indevidas no campo | Conferir caminho completo |
| Registros não extraídos | Operação de extração inadequada | Escolher Extract From CSV |
| Nenhum item | Arquivo vazio ou formato inadequado | Conferir conteúdo e extensão |

### Revisão da Aula 5

- Motor coordena; conector opera; modelo de execução define a circulação dos dados.
- Ler um CSV inteiro não equivale a extrair as linhas.
- O mesmo nó de arquivo pode executar leitura ou escrita, dependendo da operação configurada.
- Permissão de acesso não é problema de extensão do arquivo.
- Os conceitos de arquitetura também se aplicam a outras plataformas, como Power Automate e Zapier, embora suas interfaces sejam diferentes.

### Exercícios de fixação

1. Qual componente coordena a ordem das etapas e a passagem de resultados?
2. Qual componente permite configurar uma requisição HTTP sem implementar toda a comunicação?
3. Um CSV de 25 registros gera um item após leitura. Isso significa perda de registros?
4. Qual nó transforma as linhas do CSV em itens individuais?
5. O CSV está em Documentos, mas somente Downloads está autorizada. Qual problema deve ser resolvido?

<details>
<summary>Gabarito comentado — Aula 5</summary>

1. Workflow Engine: coordena os nós.
2. Conector: abstrai a implementação técnica.
3. Não. A leitura retorna o arquivo inteiro; a extração separa os registros.
4. Extract from File, com Extract From CSV.
5. A restrição de pasta, configurando `N8N_RESTRICT_FILE_ACCESS_TO` ou movendo o arquivo para uma pasta autorizada.

</details>

---

## 2. Aula 6 — Gatilhos de automação

Referência: PDF da Unidade 2, páginas 11 a 18.

### O que inicia um fluxo?

Um gatilho (trigger) dispara uma execução. A execução manual por meio de Execute workflow é útil em testes, mas o objetivo é permitir que o processo comece sem que alguém precise lembrar de clicar no botão.

```mermaid
flowchart LR
 A[Evento ou horário ou formulário] --> B[Trigger] --> C[Workflow Engine] --> D[Execução dos nós]
```

### Três tipos de gatilho

| Tipo | Quando executa? | Exemplo | Nó apresentado |
| --- | --- | --- | --- |
| Evento | Quando algo específico acontece | Arquivo alterado, webhook recebido ou e-mail recebido | Local File Trigger (arquivos locais) |
| Agendamento | Em horário ou intervalo predefinido | Relatório diário às 22h | Schedule Trigger |
| Formulário | Quando alguém envia um formulário | Solicitação de férias | On form submission |

Um formulário também é um evento em sentido amplo, mas a classificação didática da faculdade separa os três tipos.

### Escolha para a Central de Notas

O professor entrega uma planilha e a secretaria utiliza o arquivo já conhecido. O processo deve reagir assim que um lançamento é salvo, sem exigir um novo formulário nem aguardar um horário fixo.

```mermaid
flowchart TD
 A{Qual necessidade?} -->|Reagir a alteração de arquivo| B[Gatilho por evento]
 A -->|Executar em horário fixo| C[Gatilho por agendamento]
 A -->|Receber envio de formulário| D[Gatilho por formulário]
```

O gatilho por evento é a escolha do caso. O agendamento também poderia resolver o problema, mas teria de aguardar a próxima execução programada. O formulário mudaria a forma de trabalho da secretaria.

### Eficiência: evento versus agendamento

Imagine um fluxo que verifica arquivos a cada minuto e recebe somente cinco arquivos por dia. Em 24 horas, são 1.440 verificações agendadas contra cinco disparos em um modelo simplificado de um evento por arquivo. A quantidade real de eventos pode variar conforme o sistema e o modo de salvamento.

| Intervalo | Verificações em 24 horas |
| --- | ---: |
| 5 segundos | 17.280 |
| 1 minuto | 1.440 |
| 5 minutos | 288 |
| 30 minutos | 48 |
| 1 hora | 24 |

```mermaid
sequenceDiagram
 participant S as Secretaria
 participant E as Gatilho por evento
 participant F as Fluxo
 S->>E: Salva arquivo
 E->>F: Dispara processamento
 Note over E,F: Sem esperar horário agendado
 S->>E: Altera arquivo novamente
 E->>F: Dispara nova execução
```

Agendar com frequência excessiva gera verificações desnecessárias. A escolha depende dos requisitos e da frequência real dos acontecimentos; nenhum gatilho é universalmente superior.

### Local File Trigger

O nó monitora eventos de arquivos locais. Na prática da aula, configura-se a pasta e o evento de alteração de arquivo. A saída deve estar conectada ao nó de leitura.

```mermaid
flowchart LR
 A[Arquivo alterado] --> B[Local File Trigger] --> C[Read/Write Files from Disk] --> D[Extract from File]
```

O gatilho detecta o acontecimento, mas não substitui a leitura nem a extração.

### Habilitação e segurança

O PDF informa que, desde a versão 2.0 do n8n, Execute Command e Local File Trigger vêm desativados por padrão. A ausência do nó na busca não significa erro de instalação.

Para a demonstração local, o material orienta fechar o n8n com Ctrl+C e iniciar novamente após definir a variável.

PowerShell:

```powershell
$env:NODES_EXCLUDE = "[]"
npx n8n
```

Prompt de Comando:

```cmd
set NODES_EXCLUDE=[]
npx n8n
```

Linux/macOS:

```bash
export NODES_EXCLUDE="[]"
npx n8n
```

Essa configuração limpa a lista de exclusão no cenário apresentado. Não deve ser interpretada como recomendação para liberar nós indiscriminadamente em produção. Na forma ensinada, a variável vale para a janela de terminal em que foi definida; outra janela exige nova configuração.

| Variável | Finalidade |
| --- | --- |
| `NODES_EXCLUDE` | Controlar a exclusão de nós |
| `N8N_RESTRICT_FILE_ACCESS_TO` | Controlar pastas acessíveis pelos nós de arquivo |

### Particularidade da disciplina

Embora o evento seja a solução proposta para a Central de Notas, o Local File Trigger é apenas uma demonstração. A orientação explícita da página 17 é continuar as próximas práticas com o gatilho manual (Execute workflow), sem deixar a pasta sendo monitorada. As introduções das aulas seguintes retomam o fluxo conceitual com gatilho de evento; para a prova, preserve a distinção entre a proposta de automação e a orientação didática.

### Diagnóstico de erros

| Sintoma | Ação |
| --- | --- |
| Local File Trigger não aparece | Conferir `NODES_EXCLUDE` e reiniciar |
| Teste não retorna dados | Conferir caminho e permissão da pasta |
| Salvamento não detectado | Conferir o evento monitorado; alguns editores usam arquivos temporários |
| Gatilho dispara mas não continua | Conectar a saída ao próximo nó |

### Exercícios de fixação

1. Uma planilha deve ser processada assim que for salva. Qual gatilho é mais adequado?
2. Um relatório deve ser produzido toda sexta-feira. Qual gatilho atende diretamente?
3. Uma solicitação de férias começa com o envio de um formulário. Qual gatilho?
4. Por que verificar um arquivo a cada cinco segundos pode ser inadequado?
5. O Local File Trigger não aparece em outra janela do terminal. O que verificar? É obrigatório nas próximas aulas?

<details>
<summary>Gabarito comentado — Aula 6</summary>

1. Evento: reage ao salvamento sem esperar horário fixo.
2. Agendamento: executa conforme horário definido.
3. Formulário: o envio inicia a execução.
4. Pode gerar verificações e consumo de recursos desnecessários quando os eventos são raros.
5. Conferir a variável `NODES_EXCLUDE` na nova sessão. Não é obrigatório nas próximas práticas, pois é uma demonstração.

</details>

---

## 3. Aula 7 — Condicionais, aprovação e notificação

Referência: PDF da Unidade 2, páginas 21 a 28.

### Condicional IF

Um condicional testa uma condição sobre o dado e direciona cada item conforme o resultado. O nó IF tem duas saídas: True e False.

| Representação | Conceito equivalente |
| --- | --- |
| Python | `if/else` |
| Fluxograma | Losango de decisão |
| BPMN | Gateway exclusivo |
| n8n | Nó IF |

```mermaid
flowchart TD
 A[Receber item] --> B{Condição satisfeita?}
 B -->|True| C[Caminho A]
 B -->|False| D[Caminho B]
```

### Regra de negócio da Central de Notas

- Nota maior que 5: acima da média, segue para lançamento.
- Nota até 5: registrar na lista de recuperação e seguir para lançamento.
- Notificação ao aluno, professor ou ambos: opcional, conforme decisão da instituição.

```mermaid
flowchart TD
 A[Nota recebida] --> B{Nota maior que 5?}
 B -->|True| E[Lançar nota]
 B -->|False| C[Registrar recuperação]
 C --> E
 C -. Ação opcional .-> D[Notificar aluno ou professor]
```

**Todas as notas válidas são lançadas, inclusive as de recuperação.** A nota exatamente 5 entra na recuperação.

### Ramificação

Ramificar significa configurar caminhos distintos após uma decisão. É possível acrescentar uma ação em uma saída sem reescrever todo o fluxo. Por exemplo, adicionar um e-mail somente na recuperação não exige alterar a saída True.

A automação exige decisões explícitas: quem recebe o aviso, em qual situação, por qual canal e se o aviso deve existir. O IF não determina destinatários por conta própria.

### Implementação no n8n

O IF fica depois do Extract from File e antes da escrita. A extração fornece o campo `Nota` de cada item. A expressão de exemplo é `{{ $json.Nota }}`, o operador é maior que e o valor de comparação é 5.

```python
aluno = {"Nome": "Ana", "Nota": 8}
nota = aluno["Nota"]

if nota > 5:
    print("Acima da média")
else:
    print("Registrar recuperação")

print("Lançar nota")
```

O código é uma analogia didática, não a implementação efetiva no n8n.

### O problema das notas inválidas

A condição `nota > 5` apenas compara o valor; ela não valida o intervalo. Na Aula 7, ainda sem validação:

| Nota | Saída do IF | Interpretação nessa etapa |
| ---: | --- | --- |
| 8 | True | Acima da média |
| 5 | False | Recuperação |
| 3 | False | Recuperação |
| 15 | True | Incorretamente aceita no caminho normal |
| -4,8 | False | Incorretamente aceita no caminho de recuperação |

Os valores 15 e -4,8 aparecem no arquivo de exemplo e demonstram a necessidade da Aula 8.

### Regra de negócio versus tratamento de exceção

| Regra de negócio | Tratamento de exceção |
| --- | --- |
| Situação esperada do processo | Situação que não deveria ocorrer |
| Classificar nota válida | Identificar nota inválida ou campo vazio |
| Nota maior que 5? | Nota está no intervalo permitido? |
| False pode ser um caminho normal | Rejeição exige tratamento adequado |

```mermaid
flowchart LR
 A[Extrair dados] --> B[Validar dados] --> C[Aplicar regra de negócio]
 B -->|Inválido| D[Tratar exceção]
```

A validação será construída na Aula 8. Não atribuir à implementação da Aula 7 uma proteção que ela ainda não tem.

### Erros comuns

- Usar maior ou igual a 5: encaminha nota 5 para o caminho errado.
- Deixar False desconectado: impede que notas de recuperação cheguem ao lançamento.
- Confundir False com erro técnico: False apenas significa que a condição não foi satisfeita.
- Supor que notificações surgem automaticamente: precisam de configuração explícita.

### Exercícios de fixação

1. Qual conceito permite adicionar uma ação de e-mail apenas na saída False?
2. Uma nota 5 deve seguir por qual saída? Deve ser lançada?
3. A notificação é obrigatória para que o fluxo funcione?
4. Na Aula 7, o que acontece com a nota 15?
5. Qual a diferença entre regra de negócio e tratamento de exceção?

<details>
<summary>Gabarito comentado — Aula 7</summary>

1. Ramificação.
2. False, recuperação. Sim, a nota é válida e deve ser lançada.
3. Não. A instituição decide explicitamente se haverá aviso e seus destinatários.
4. Segue pela saída True, pois é maior que 5 e ainda não existe validação.
5. A regra de negócio classifica situações esperadas; o tratamento de exceção lida com dados ou situações anormais.

</details>

---

## 4. Aula 8 — Monitoramento, logs, alertas e reprocessamento

Referência: PDF da Unidade 2, páginas 29 a 37.

### Monitoramento

Uma automação precisa deixar rastros para que seja possível verificar resultados e identificar falhas. Uma falha silenciosa pode passar despercebida até causar consequências no processo, como um boletim incorreto.

| Conceito | Responsabilidade |
| --- | --- |
| Log | Registrar o que aconteceu |
| Alerta | Avisar o responsável sobre um problema |
| Reprocessamento | Executar novamente após corrigir o problema |

```mermaid
flowchart LR
 A[Detectar problema] --> B[Registrar log] --> C[Emitir alerta quando configurado] --> D[Corrigir origem] --> E[Reprocessar]
```

### Logs: diário de bordo

Logs podem registrar horário, dados, decisões, resultados e motivos de rejeição. O histórico de execuções do n8n permite consultar rodadas e caminhos percorridos pelos itens, conforme apresentado na disciplina.

Exemplo ilustrativo:

```text
14:30:01 INFO  CSV recebido
14:30:02 INFO  25 registros extraídos
14:30:03 ERROR Nota 15 fora do intervalo
14:30:03 ERROR Nota -4,8 fora do intervalo
14:30:04 INFO  23 registros válidos
14:30:05 INFO  Processamento concluído
```

Complemento técnico: sucesso da execução não implica que todos os dados sejam válidos. O tratamento correto de uma rejeição pode ocorrer sem uma falha técnica global. O histórico e a retenção de dados também dependem da configuração do ambiente.

### Validação entre 0 e 10

Adicionar um segundo nó IF logo após a extração, antes do IF de negócio. Configurar duas condições simultâneas:

- `{{ $json.Nota }}` maior ou igual a 0.
- `{{ $json.Nota }}` menor ou igual a 10.
- Combinação AND (E).

```python
nota >= 0 and nota <= 10
# equivalente em Python:
0 <= nota <= 10
```

| Nota | Maior ou igual a 0 | Menor ou igual a 10 | AND | OR |
| ---: | --- | --- | --- | --- |
| -2 | F | V | F | V |
| 0 | V | V | V | V |
| 5 | V | V | V | V |
| 10 | V | V | V | V |
| 15 | V | F | F | V |

OR não serve para validar esse intervalo: aceita inclusive os exemplos fora dos limites. Zero e dez são válidos. Campos vazios ou não numéricos exigem validações adicionais; o exemplo da aula concentra-se no intervalo numérico.

### Os dois IFs

```mermaid
flowchart TD
 A[Extrair linhas] --> B{Nota entre 0 e 10?}
 B -->|False| C[Registrar log de erro]
 C -. Opcional .-> D[Alertar professor]
 C --> E[Não lançar - aguardar correção]
 B -->|True| F{Nota maior que 5?}
 F -->|True| G[Lançar nota válida]
 F -->|False| H[Registrar recuperação]
 H --> G
 H -. Opcional .-> I[Notificar recuperação]
```

| IF | True | False |
| --- | --- | --- |
| Validação | Encaminhar ao IF de negócio | Registrar erro e impedir lançamento |
| Negócio | Acima da média | Recuperação, com lançamento após registro |

Analogia Python:

```python
def processar_nota(nota):
    if not 0 <= nota <= 10:
        registrar_log("Nota fora do intervalo", nota)
        return

    if nota <= 5:
        registrar_recuperacao(nota)

    lancar_nota(nota)
```

As funções são ilustrativas. Em uma implementação real, seria necessário validar tipo, tratar campos vazios e definir persistência e notificações.

### Resultado do arquivo de exemplo

O PDF (página 31) informa 25 linhas: duas são rejeitadas na validação (15 e -4,8), enquanto 23 seguem para a classificação. Das válidas, 15 estão acima da média e oito em recuperação.

```mermaid
flowchart TD
 A[25 registros extraídos] --> B{Validação}
 B -->|2 inválidos| C[Log e tratamento de exceção]
 B -->|23 válidos| D{IF de negócio}
 D -->|15| E[Acima da média]
 D -->|8| F[Recuperação]
 E --> G[23 notas válidas para lançamento]
 F --> G
```

| Resultado | Quantidade | Percentual do total |
| --- | ---: | ---: |
| Acima da média | 15 | 60% |
| Recuperação | 8 | 32% |
| Inválidos | 2 | 8% |
| Total | 25 | 100% |

O material também descreve 25 itens no último nó do esquema ilustrado. Não confundir contagem de itens tratados com quantidade de notas efetivamente válidas para lançamento: apenas 23 podem ser lançadas.

### Alertas

O log registra; o alerta comunica. Por exemplo, enviar mensagem ao professor quando uma nota é rejeitada permite que ele tome conhecimento sem procurar manualmente no histórico.

| Notificação de negócio | Alerta de falha |
| --- | --- |
| Aluno em recuperação | Nota inválida |
| Situação prevista | Situação anormal |
| Ação opcional da ramificação | Comunicação opcional no tratamento de exceção |

### Reprocessamento

Após identificar e registrar a falha, o responsável corrige o CSV. O mesmo fluxo pode processar novamente o dado corrigido na próxima execução. Não há necessidade de nó específico de reprocessamento no exemplo da faculdade.

```mermaid
sequenceDiagram
 participant F as Fluxo
 participant L as Log
 participant P as Professor
 F->>L: Rejeita nota 15 e registra motivo
 F-->>P: Alerta se configurado
 P->>P: Corrige CSV para nota 8
 P->>F: Nova execução com dado corrigido
 F->>F: Valida, classifica e lança
```

Complemento profissional: quando se reprocessa o arquivo inteiro, é importante prever deduplicação ou idempotência para evitar lançamentos duplicados. Essa preocupação não é uma exigência de implementação da Aula 8, mas é relevante para projetos backend como o FundWatch.

### Erros comuns

| Erro | Consequência | Correção |
| --- | --- | --- |
| Nota maior que 0 | Rejeita zero | Usar maior ou igual a 0 |
| Nota menor que 10 | Rejeita dez | Usar menor ou igual a 10 |
| OR em vez de AND | Aceita notas fora do intervalo | Usar AND |
| Validação depois do IF de negócio | Dados inválidos já podem ter sido classificados | Validar antes |
| Saída False da validação desconectada | Rejeição sem registro específico | Conectar ao registro de erro |

### Exercícios de fixação

1. Qual a diferença entre log e alerta?
2. Qual a condição de validação completa de uma nota numérica?
3. Por que validar antes do condicional de negócio?
4. Após corrigir nota 15 para 8 no CSV, é necessário outro nó para reprocessar?
5. Por que não deixar a saída False da validação desconectada?

<details>
<summary>Gabarito comentado — Aula 8</summary>

1. Log registra; alerta avisa o responsável.
2. Nota maior ou igual a 0 AND menor ou igual a 10.
3. Para impedir que dados inválidos sigam pelos caminhos normais.
4. Não. O mesmo fluxo processa o dado corrigido na próxima execução.
5. Para não perder o rastro da rejeição, permitindo diagnóstico e correção.

</details>

---

## 5. Revisão integrada da Unidade 2

```mermaid
flowchart TD
 A[Gatilho] --> B[Ler arquivo] --> C[Extrair registros]
 C --> D{Validar intervalo}
 D -->|Inválido| E[Log de erro e possível alerta]
 E --> F[Corrigir origem]
 F -. Nova execução .-> A
 D -->|Válido| G{Nota maior que 5?}
 G -->|Sim| H[Acima da média]
 G -->|Não| I[Registrar recuperação]
 H --> J[Escrever resultado]
 I --> J
 I -. Opcional .-> K[Notificação]
```

| Componente | Pergunta que responde |
| --- | --- |
| Trigger | Quando começar? |
| Workflow Engine | Como coordenar a execução? |
| Conector | Como realizar uma operação? |
| Execution Model | Como os dados circulam? |
| Validação | O dado é aceitável? |
| IF de negócio | Qual caminho seguir? |
| Ramificação | Quais ações realizar nesse caminho? |
| Log | O que aconteceu? |
| Alerta | Quem precisa saber do problema? |
| Reprocessamento | Como executar novamente após corrigir? |

### Pegadinhas prioritárias para avaliação

1. A ausência de Local File Trigger pode ser o comportamento padrão de segurança.
2. `NODES_EXCLUDE` não libera pastas; `N8N_RESTRICT_FILE_ACCESS_TO` não habilita nós.
3. A configuração apresentada vale para a sessão do terminal.
4. Local File Trigger é demonstração; as atividades seguintes podem usar execução manual.
5. Agendamento pode resolver o caso, mas impõe espera até o próximo horário.
6. Gatilho por evento evita verificações periódicas desnecessárias no caso estudado.
7. Nota 5 entra em recuperação, mas deve ser lançada.
8. Nota 0 é válida; nota 10 também.
9. Aula 7 ainda não valida o intervalo: 15 segue True e -4,8 segue False.
10. Aula 8 rejeita os dois valores inválidos; as outras 23 notas continuam.
11. Notificar recuperação é opcional e depende de definição explícita.
12. Log não é alerta, e nenhum deles corrige automaticamente o CSV.
13. Reprocessar não exige outro nó no exemplo do curso.
14. Rejeitar dados sem registrar o motivo prejudica o monitoramento.

### Questões de asserção: método de resolução

Primeiro julgue I isoladamente; depois julgue II. Só quando ambas forem verdadeiras examine se II explica I. Duas afirmações verdadeiras sobre assuntos próximos não necessariamente possuem relação de justificativa.

| I | II | Relação |
| --- | --- | --- |
| V | V | Verificar se II explica I |
| V | F | I verdadeira e II falsa |
| F | V | I falsa e II verdadeira |
| F | F | Ambas falsas |

### Simulado de revisão

1. I: O gatilho por evento atende à necessidade de reação rápida da Central de Notas. II: O agendamento precisa aguardar o próximo horário. Julgue as duas e a relação.
2. I: O Local File Trigger é apenas uma demonstração na disciplina. II: NODES_EXCLUDE vale para a sessão de terminal no procedimento apresentado. Julgue as duas e a relação.
3. I: O condicional de negócio valida o intervalo de 0 a 10 na Aula 7. II: A nota 15 segue pela saída True nessa aula. Julgue as duas.
4. I: A automação exige que os destinatários de notificações sejam definidos explicitamente. II: O nó IF escolhe automaticamente os destinatários. Julgue as duas.
5. I: A validação deve ocorrer antes do IF de negócio. II: Assim, dados inválidos não chegam aos caminhos normais. Julgue as duas e a relação.
6. Um CSV com 25 linhas de dados é lido como um item. Qual é o próximo nó para obter 25 itens?
7. Duas notas inválidas são rejeitadas entre 25 registros. Oito das válidas entram em recuperação. Quantas ficam acima da média e quantas são lançadas?
8. Qual variável deve ser configurada se o arquivo estiver fora da pasta autorizada?

<details>
<summary>Gabarito comentado — Revisão integrada</summary>

1. V/V, II justifica I: a espera do agendamento explica a preferência pelo evento.
2. V/V, sem justificativa: a configuração da variável não explica a decisão didática.
3. F/V: a Aula 7 ainda não possui validação, então 15 passa no teste maior que 5.
4. V/F: destinatários são definidos na configuração, não automaticamente pelo IF.
5. V/V, II justifica I: impedir o processamento indevido explica a ordem das etapas.
6. Extract from File, operação Extract From CSV.
7. 15 acima da média e 23 lançadas, incluindo oito em recuperação.
8. `N8N_RESTRICT_FILE_ACCESS_TO`.

</details>

---

## 6. Referências e desempenho

- UniFECAF — PDF Low-Code, Unidade 2, aulas 5 a 8 (páginas 3–37).
- Questionário da Unidade 2 e questionário final apresentados no intensivo.
- Documentação n8n citada pelo próprio material: [Extract from File](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.extractfromfile/), [IF](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/), [Local File Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.localfiletrigger/), [Read/Write Files from Disk](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.readwritefile/).

| Avaliação | Resultado |
| --- | --- |
| Aula 5 | 4/5 |
| Reteste Aula 5 | 2/2 |
| Aula 6 | 5/5 |
| Aula 7 | 5/5 |
| Aula 8 | 5/5 |
| Simulado oficial | 8/8 |
| Questionário final da faculdade | 8/8, conforme informado pelo estudante |
| Total | 37/38 (97,4%) |

A Unidade 3 introduz RPA, com automação web e desktop, conforme anunciado na página 35 do material da Unidade 2.
