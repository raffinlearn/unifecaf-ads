# Low-Code Process Automation — Unidade 03

> Automação Robótica de Processos (RPA) — UniFECAF.

[Material didático original](../materiais/unidade-03-automacao-robotica-de-processos.pdf)

Apostila baseada no PDF da Unidade 3 e no intensivo de estudo. Os diagramas Mermaid, analogias com Python e exercícios adicionais são complementos didáticos. Os procedimentos reproduzem o ambiente apresentado no curso; não constituem verificação de compatibilidade atual nem comprovação de execução prática.

## Roteiro de estudo

- [Aula 9 — Abordagens de automação e arquitetura RPA](#1-aula-9--abordagens-de-automação-e-arquitetura-rpa)
- [Aula 10 — Automação de interfaces web](#2-aula-10--automação-de-interfaces-web)
- [Aula 11 — Automação de interfaces desktop](#3-aula-11--automação-de-interfaces-desktop)
- [Aula 12 — Orquestração, versionamento e auditoria](#4-aula-12--orquestração-versionamento-e-auditoria)
- [Revisão integrada](#5-revisão-integrada)

```mermaid
flowchart LR
    A[Escolher abordagem] --> B[RPA web]
    B --> C[RPA desktop]
    C --> D[Coordenar e auditar bots]
```

Nas unidades anteriores, modelamos a Central de Notas e construímos a lógica de leitura, validação e classificação. Agora estudamos como realizar o lançamento em um sistema que não oferece uma integração oficial, sem reconstruir toda essa lógica.

---

## 1. Aula 9 — Abordagens de automação e arquitetura RPA

Referência: PDF da Unidade 3, páginas 4–15.

### Quatro abordagens para o mesmo problema

Nem todo processo precisa de um robô que imite cliques humanos. A escolha depende de como o sistema permite receber e fornecer informações.

| Abordagem | Como funciona | Central de Notas | Limitação |
| --- | --- | --- | --- |
| Manual | Uma pessoa realiza cada etapa | Secretaria lê e digita cada nota | Tempo e risco de erro humano |
| No-code | Configurações simples sem programação tradicional | Regra automática dentro da planilha | Integrações entre sistemas limitadas no modelo estudado |
| Low-code | Fluxos visuais, gatilhos, decisões e integrações | n8n lê o CSV, valida e classifica notas | Depende de uma forma de acessar o sistema de destino |
| RPA | Robô reproduz ações na interface | Preenche e envia o formulário acadêmico | Dependência da interface e manutenção de seletores |

A expressão "automação manual" é usada no texto-base para representar o processo original, sem automação efetiva. A classificação de no-code é a adotada pela disciplina; não significa que toda ferramenta comercial no-code seja incapaz de integrar sistemas.

Imagine organizar uma agenda: escrever compromissos à mão é o processo manual; configurar um alarme é uma solução simples sem código; conectar agenda, e-mail e mensagens por um fluxo visual é low-code; um robô que opera as telas de um sistema sem integração é RPA.

### RPA — Robotic Process Automation

RPA significa automação robótica de processos. Um robô de software executa ações que uma pessoa faria na interface, como clicar, digitar, ler, copiar e colar. Não é necessário um robô físico. Também não significa que o sistema toma decisões inteligentes por conta própria: ele segue o roteiro configurado.

Uma API é uma entrada preparada para comunicação entre sistemas. Uma interface gráfica é uma entrada preparada para pessoas. Quando existe uma API adequada, normalmente é mais robusto enviar a informação diretamente do que imitar uma sequência de interações visuais.

```mermaid
flowchart TD
    A{Existe integração oficial adequada?}
    A -->|Sim| B[Usar integração low-code]
    A -->|Não| C{Sistema acessível somente pela interface?}
    C -->|Sim| D[Usar RPA na etapa necessária]
    C -->|Não| E[Reavaliar alternativas e requisitos]
```

### Bot, agente e orquestrador

| Componente | Responsabilidade | Analogia |
| --- | --- | --- |
| Bot | Roteiro das ações a executar | Lista de instruções |
| Agente | Software que recebe e executa o roteiro na máquina | Funcionário que realiza a tarefa |
| Orquestrador | Agenda, dispara e acompanha bots | Gerente que distribui o trabalho |

```mermaid
flowchart TD
    O[Orquestrador] --> A1[Agente na máquina A]
    O --> A2[Agente na máquina B]
    A1 --> B1[Executar bot web]
    A2 --> B2[Executar bot desktop]
```

Analogia com desenvolvimento: um script contém instruções; um processo em execução realiza essas instruções; um serviço de agendamento pode coordenar diversos processos. Não são componentes equivalentes, mas a analogia ajuda a recordar a divisão de responsabilidades.

**Bot = o que executar. Agente = quem executa. Orquestrador = quando e onde coordenar.**

Um bot isolado em uma máquina não exige obrigatoriamente um orquestrador central. A centralização passa a ser especialmente importante quando há múltiplas máquinas, execuções e recursos compartilhados.

### Bots assistidos e não assistidos

| Tipo | Disparo | Exemplo |
| --- | --- | --- |
| Assistido (attended) | Usuário inicia na própria máquina | Clicar para preencher um formulário repetitivo |
| Não assistido (unattended) | Agendamento, orquestrador ou outro fluxo | Processar automaticamente notas recebidas |

```mermaid
sequenceDiagram
    participant U as Usuário
    participant B as Bot assistido
    U->>B: Comando para iniciar
    B-->>U: Resultado
```

```mermaid
sequenceDiagram
    participant F as Fluxo low-code
    participant B as Bot não assistido
    F->>B: Dados da nota válida
    B-->>F: Confirmação de lançamento
```

Não assistido não significa ausência de supervisão, auditoria ou responsabilidade humana. Significa que não precisa de uma pessoa acionando cada execução.

### Aplicação à Central de Notas

As seis peças estudadas antes do RPA são gatilho, leitura, extração, validação, condicional e escrita. Se o sistema acadêmico dispõe de integração oficial, podemos preservar uma solução low-code de ponta a ponta. Se aceita somente formulário, trocamos ou complementamos a etapa de saída com o bot.

```mermaid
flowchart TD
    A[Gatilho] --> B[Ler CSV] --> C[Extrair registros]
    C --> D{Nota válida entre 0 e 10?}
    D -->|Não| E[Log de rejeição]
    D -->|Sim| F{Nota maior que 5?}
    F -->|Sim| G[Preparar lançamento]
    F -->|Não| H[Registrar recuperação]
    H --> G
    G --> I[Bot de lançamento pela interface]
    I --> J[Confirmação]
```

O bot não precisa redefinir o intervalo de notas nem classificar a recuperação. Essas responsabilidades já pertencem ao fluxo low-code. Notas inválidas não chegam ao bot; todas as notas válidas devem ser lançadas.

Segundo exemplo do PDF: gerar um relatório financeiro mensal e enviá-lo por e-mail. Se uma API permite obter o relatório, basta agendamento, chamada à API e envio. Se somente um botão na tela permite gerar o PDF, o RPA entra nessa etapa específica.

### Erros conceituais comuns

- Escolher RPA apenas porque parece mais avançado, mesmo havendo uma API adequada.
- Confundir o roteiro do bot com o software agente.
- Achar que todo bot precisa de um orquestrador central.
- Reescrever as regras de negócio no robô sem necessidade.
- Confundir execução não assistida com operação sem acompanhamento.

### Exercícios de fixação

1. Um sistema fornece API para registrar notas. Qual abordagem é preferida?
2. Qual componente executa o roteiro na máquina?
3. Um robô roda diariamente sem comando de um funcionário. Como é classificado?
4. Onde entra o RPA se somente o formulário acadêmico estiver disponível?
5. I: o bot contém o roteiro. II: o agente é o software que o executa. As afirmações são verdadeiras? II justifica I?

<details>
<summary>Gabarito comentado — Aula 9</summary>

1. Integração low-code pela API, evitando dependência desnecessária da tela.
2. Agente.
3. Não assistido.
4. Na etapa de lançamento; preservar leitura, validação e classificação.
5. Ambas verdadeiras. II descreve a função complementar do agente, mas não explica diretamente por que o bot é o roteiro.

</details>

---

## 2. Aula 10 — Automação de interfaces web

Referência: PDF da Unidade 3, páginas 16–30.

### Seletores e estrutura HTML

Uma página web é composta por elementos HTML. O seletor identifica o elemento com o qual o robô deve interagir. Assim como uma chave identifica um campo de um dicionário, um identificador estável permite localizar um campo mesmo que sua posição visual mude.

Exemplo didático de HTML:

```html
<input id="aluno" type="text">
<input id="disciplina" type="text">
<input id="nota" type="number">
<button id="enviar">Enviar</button>
```

| Elemento | ID | Seletor CSS |
| --- | --- | --- |
| Nome do aluno | `aluno` | `#aluno` |
| Disciplina | `disciplina` | `#disciplina` |
| Nota | `nota` | `#nota` |
| Botão de envio | `enviar` | `#enviar` |

O prefixo `#` indica um seletor por ID. O exemplo acima é esquemático, não uma reprodução integral do HTML do formulário.

Para inspecionar o formulário de demonstração do curso, acesse [Central de Notas](https://central-notas.netlify.app), clique com o botão direito no elemento e escolha Inspecionar. Identifique o atributo `id` ou outro identificador estável.

| Seletor estável | Seletor frágil |
| --- | --- |
| Baseado em ID ou propriedade consistente | Baseado apenas na posição do elemento |
| Pode continuar funcionando após mudança visual | Pode falhar se outro campo for inserido antes |
| Exemplo: `#nota` | Exemplo ilustrativo: terceiro campo da tela |

Mesmo um ID pode mudar se o sistema for atualizado; estabilidade é uma propriedade a avaliar, não uma garantia absoluta.

### Puppeteer e Browserless

| Ferramenta | Finalidade |
| --- | --- |
| Puppeteer | Biblioteca que controla o navegador por instruções programáticas |
| Browserless | Serviço que hospeda instâncias de navegador controláveis remotamente |
| n8n | Plataforma que dispara o script, fornece dados e registra a execução no case |

```mermaid
flowchart LR
    A[n8n] --> B[Puppeteer]
    B --> C[Navegador local ou hospedado]
    C --> D[Formulário web]
    D -->|Confirmação| C --> B --> A
```

O Browserless não é obrigatório para executar um teste local com Puppeteer. O curso o apresenta como possibilidade de execução em servidor.

### Extração versus preenchimento

| Ação | Sentido da informação | Exemplo |
| --- | --- | --- |
| Extração | Página para o fluxo | Ler texto da confirmação |
| Preenchimento | Fluxo para a página | Digitar uma nota em um campo |

Ambas podem usar seletores, mas são operações distintas. Um robô que precisa ler um valor não deve sobrescrevê-lo acidentalmente.

### Instalação do community node no n8n

O pacote `n8n-nodes-puppeteer` acrescenta um nó comunitário ao n8n. O PDF recomenda instalação por terminal devido a um problema de localização do Git nos testes do professor. Node.js LTS e Git precisam estar disponíveis; uma dependência do pacote é obtida pelo GitHub.

Primeiro, fechar a instância do n8n com `Ctrl+C`. Após instalar Git ou Node.js, abrir um terminal novo para carregar o PATH atualizado.

```powershell
node --version
git --version
```

Preparar a pasta de nós extras, conforme o material:

```powershell
mkdir "$env:USERPROFILE\.n8n\nodes" -ErrorAction SilentlyContinue
cd "$env:USERPROFILE\.n8n\nodes"
npm init -y
dir "$env:USERPROFILE\.n8n"
npm install n8n-nodes-puppeteer
npx puppeteer browsers install chrome
```

O último comando instala o navegador necessário ao Puppeteer. `browsers` é plural. Em Linux/macOS, o diretório equivalente indicado é `~/.n8n/nodes`.

Configurar a sessão do PowerShell antes de iniciar o n8n:

```powershell
$env:NODES_EXCLUDE="[]"
$env:N8N_RESTRICT_FILE_ACCESS_TO="$env:USERPROFILE\Downloads"
$env:N8N_RESTRICT_FILE_ACCESS_TO
npx n8n
```

A consulta à variável deve mostrar o caminho de Downloads. RESTRICT termina com T e FILE é singular. A configuração vale para a janela do terminal em que foi definida. No Linux/macOS, o material usa `export` em vez de `$env:`.

| Variável | O que controla |
| --- | --- |
| `NODES_EXCLUDE` | Lista de nós excluídos; `[]` limpa a lista no ambiente de demonstração |
| `N8N_RESTRICT_FILE_ACCESS_TO` | Pastas autorizadas para operações de arquivo |

Complemento de segurança: nós comunitários são dependências de terceiros. Verificar procedência e permissões antes de instalar; não liberar todos os nós indiscriminadamente em produção. Avisos de vulnerabilidade merecem avaliação mesmo quando não impedem a instalação.

### Primeiro teste: lançar uma nota fictícia

No n8n, criar um fluxo com Manual Trigger e Puppeteer. No Puppeteer, escolher Run Custom Script. O script do material utiliza valores fixos para demonstrar a interação, não para processar um CSV completo.

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Puppeteer - Run Custom Script] --> C[Resultado JSON]
```

```javascript
await $page.goto('https://central-notas.netlify.app');
await $page.type('#aluno', 'Maria da Silva');
await $page.type('#disciplina', 'Low-Code Process Automation');
await $page.type('#nota', '7.5');
await $page.click('#enviar');
await $page.waitForSelector('#popup-sucesso[open]');
const titulo = await $page.$eval('#popup-titulo', el => el.textContent);
const nota = await $page.$eval('#resultado-nota', el => el.textContent);
return [{ json: { titulo, nota } }];
```

| Instrução | Responsabilidade |
| --- | --- |
| `$page.goto()` | Abrir a página |
| `$page.type()` | Digitar no elemento selecionado |
| `$page.click()` | Acionar o botão |
| `$page.waitForSelector()` | Aguardar a condição de confirmação |
| `$page.$eval()` | Ler informações de um elemento |
| `return` | Entregar resultado estruturado ao fluxo |

`$page` é a aba controlada. `await` aguarda o término da operação assíncrona antes de prosseguir naquele script. `const` declara uma variável cujo vínculo não será reatribuído. `el => el.textContent` é uma função que lê o conteúdo textual do elemento.

Saída esperada no exemplo do professor:

```json
{"titulo": "Nota lançada com sucesso!", "nota": "7,5"}
```

```mermaid
sequenceDiagram
    participant N as n8n
    participant P as Puppeteer
    participant W as Formulário web
    N->>P: Executar script
    P->>W: Abrir formulário
    P->>W: Digitar aluno, disciplina e nota
    P->>W: Clicar em enviar
    W-->>P: Popup de confirmação
    P->>W: Ler título e nota
    P-->>N: Resultado JSON
```

A confirmação é importante: clicar em Enviar não prova sozinho que o sistema aceitou a operação. É preciso observar o retorno.

### Headful versus headless

| Modo | Característica | Uso típico apresentado |
| --- | --- | --- |
| Headful | Janela do navegador visível | Aprender, observar e depurar |
| Headless | Navegador sem janela gráfica visível | Execução em segundo plano ou servidor |

Headless não significa ausência de navegador. O navegador continua interpretando a página; muda a maneira como é executado. No modelo didático da aula, n8n exerce a função de orquestração, Puppeteer a de agente e o script representa o bot.

### Diagnóstico de erros

| Sintoma | Diagnóstico e ação do material |
| --- | --- |
| `spawn git ENOENT` | Git ausente ou não localizado; instalar e abrir novo terminal |
| `git` não reconhecido | Verificar instalação e PATH |
| `npm warn allow-scripts` | Aviso de scripts de instalação; executar a instalação do navegador prevista |
| Nó Puppeteer ausente | Verificar `.n8n/nodes` e reiniciar o n8n |
| `Could not find Chrome` | Repetir `npx puppeteer browsers install chrome` |
| Argumento inválido na instalação do navegador | Conferir `browsers` no plural |
| `Access to the file is not allowed` | Conferir variável de pasta, valor e sessão do terminal |
| Timeout | Conferir URL, disponibilidade e espera pelo elemento |

Plano B do curso: criar uma pasta separada, instalar `puppeteer` com npm e executar o arquivo complementar `script.js` com `node script.js`. Esse arquivo é fornecido pela disciplina e não está incluído nesta apostila. Se persistir erro, enviar ao canal de dúvidas o texto completo e o sistema operacional.

### Exercícios de fixação

1. Por que usar `#nota` em vez da posição do campo na tela?
2. Puppeteer e Browserless têm a mesma função?
3. Qual instrução aguarda a confirmação antes da extração?
4. O nó apresenta `Could not find Chrome`. Qual etapa revisar?
5. O robô precisa executar sem janela gráfica em um servidor. Qual modo é indicado?

<details>
<summary>Gabarito comentado — Aula 10</summary>

1. O ID tende a ser mais estável que a posição visual.
2. Não. Puppeteer controla o navegador; Browserless hospeda instâncias de navegador.
3. `waitForSelector`, esperando o popup aberto.
4. Instalação do navegador: `npx puppeteer browsers install chrome`.
5. Headless.

</details>

---

## 3. Aula 11 — Automação de interfaces desktop

Referência: PDF da Unidade 3, páginas 33–46.

### Web versus desktop

Aplicativos instalados no computador não necessariamente possuem uma estrutura HTML. O bot deve reconhecer elementos por propriedades da interface do sistema operacional ou por técnicas visuais.

| Característica | Web | Desktop |
| --- | --- | --- |
| Estrutura | HTML e elementos DOM | Árvore de elementos da interface do sistema |
| Identificação | Seletores de elementos web | Seletores de UI, reconhecimento visual e OCR |
| Ferramenta da disciplina | Puppeteer / Browserless | UiPath Community |

### UiPath Community, Studio e Recorder

O UiPath Community é a edição gratuita apresentada no curso para uso individual e estudantil. O Studio é o ambiente visual de criação e edição das automações. O Recorder é um recurso de gravação que transforma ações realizadas pelo usuário em atividades editáveis no Studio.

```mermaid
flowchart LR
    A[Usuário realiza ações] --> B[Recorder grava]
    B --> C[Atividades geradas]
    C --> D[Studio revisa e ajusta]
    D --> E[Bot pronto para testes]
```

**Studio = ambiente de construção e edição. Recorder = gravador de ações.**

O gravador não substitui o Studio. A gravação é um ponto de partida: o desenvolvedor precisa revisar alvos, ordem, condições e resultados. É possível modificar uma atividade gravada sem migrar para outra plataforma.

### Seletor de UI, reconhecimento visual e OCR

| Recurso | Como localiza ou lê | Exemplo |
| --- | --- | --- |
| Seletor de UI | Propriedades internas do elemento | Nome técnico do botão ou campo |
| Reconhecimento visual | Compara a aparência com uma imagem | Botão em aplicativo legado sem árvore acessível |
| OCR (Optical Character Recognition) | Converte texto presente em imagem em texto legível | Ler valor exibido visualmente |

```mermaid
flowchart TD
    A[Identificar elemento desktop] --> B{Propriedades confiáveis disponíveis?}
    B -->|Sim| C[Seletor de UI]
    B -->|Não| D[Reconhecimento visual]
    D --> E[OCR quando for necessário ler texto em imagem]
```

Se o botão muda de posição, mas mantém suas propriedades internas, um seletor estável pode continuar funcionando. Tema escuro, idioma e resolução podem afetar reconhecimento visual; alterações de propriedades também podem afetar seletores. Preferir a técnica mais estável disponível.

### Ambiente de prática do curso

O texto-base apresenta Studio desktop em Windows 10 ou 11, 8 GB de memória disponível como mínimo e 12 GB recomendados, aproximadamente 4,4 GB de espaço livre, conexão à internet e conta Community. Esses são os requisitos citados na aula, não uma consulta aos requisitos atuais. O Studio web existe, mas não integra a atividade desktop estudada.

Etapas: criar conta Community, obter instalador no site oficial, escolher Quick installation e ativar a licença online. Não é necessário cartão de crédito no cenário descrito. Gratuidade e necessidade de ativação online são fatos independentes.

### Primeiro teste com Recorder

1. Abrir o Bloco de Notas e deixá-lo visível ao lado do Studio.
2. Criar um projeto do tipo Processo, por exemplo `primeiroTeste`.
3. Em Gerir Pacotes, instalar a versão estável de `UiPath.UIAutomation.Activities` e clicar em Guardar. `Design.RecoveryPanel` é um pré-requisito, não o pacote principal a instalar sozinho.
4. Abrir Gravador de Aplicação/Web na barra Design (`Ctrl+Alt+R`, conforme aula).
5. Selecionar a área de texto, escolher digitação e escrever uma frase; opcionalmente gravar `Ctrl+S`.
6. Encerrar a gravação e conferir as atividades geradas.
7. Inspecionar o alvo de Type Into e ajustar o que for necessário.

| Atividade | Finalidade |
| --- | --- |
| Use Application | Delimita o aplicativo com o qual as ações interagem |
| Type Into | Digita texto no campo identificado |
| Keyboard Shortcuts | Executa atalhos de teclado |
| Click | Realiza clique no elemento selecionado |

```mermaid
flowchart TD
    A[Use Application - Bloco de Notas] --> B[Type Into - texto]
    B --> C[Keyboard Shortcuts - salvar, se gravado]
    C --> D[Concluir execução]
```

No exemplo do professor, `RichEditD2DPT` identifica tecnicamente o campo de texto do Bloco de Notas. Não é uma coordenada. Os nomes podem variar entre versões. Um título de janela que muda ao salvar um documento pode tornar o alvo frágil, ainda que tenha sido capturado automaticamente.

### Diagnóstico de erros

| Problema | Ação |
| --- | --- |
| Sistema não Windows | Usar Plano B proposto pela disciplina |
| Studio lento | Conferir memória disponível e fechar programas pesados |
| Falta de disco | Liberar espaço conforme requisito da aula |
| Licença não ativa | Conferir conexão e entrar novamente na conta |
| Recorder ausente | Conferir instalação do pacote UIAutomation no projeto |
| Pacote em pré-lançamento | Preferir versão estável indicada |
| Elemento não identificado | Conferir aplicativo aberto e visível, testar alvo adequado |

Plano B: observar o vídeo da aula e identificar as atividades geradas, sua ordem e a propriedade usada pelo Type Into; explicar por que uma mudança de posição não necessariamente quebra um seletor de nome estável.

### Aplicação à Central de Notas desktop

Se o sistema acadêmico fosse um aplicativo Windows sem API, o fluxo n8n continuaria lendo, extraindo, validando e classificando. Um bot UiPath não assistido abriria o sistema, preencheria os campos e confirmaria cada lançamento válido.

```mermaid
flowchart LR
    A[Fluxo low-code] --> B[Nota válida e classificada]
    B --> C[Bot UiPath não assistido]
    C --> D[Aplicativo desktop]
    D --> E[Confirmação ou erro]
```

Evitar continuar cegamente se um campo não for encontrado. Uma falha detectada e registrada permite intervenção humana, enquanto lançar uma nota incorreta silenciosamente prejudica o processo.

### Exercícios de fixação

1. Qual ferramenta apresentada é apropriada para aplicativo desktop Windows sem HTML acessível?
2. O Recorder cria atividades que podem ser editadas depois? Onde?
3. Diferencie seletor de UI e OCR.
4. Por que um título de janela pode ser um identificador frágil?
5. Se o destino da Central de Notas mudar de web para desktop, precisamos abandonar a lógica n8n?

<details>
<summary>Gabarito comentado — Aula 11</summary>

1. UiPath Community, utilizando o Studio desktop.
2. Sim. O Studio permite revisar e ajustar as atividades geradas pelo Recorder.
3. O seletor usa propriedades do elemento; OCR lê texto em imagem.
4. O título pode mudar conforme documento ou estado da janela.
5. Não. Preservamos a lógica anterior e adaptamos a etapa de lançamento com um bot UiPath.

</details>

---

## 4. Aula 12 — Orquestração, versionamento e auditoria

Referência: PDF da Unidade 3, páginas 47–54.

### Os três pilares da operação em escala

Construir um bot funcional é diferente de administrar dezenas de bots. Em uma cozinha, alguém precisa organizar quem usa cada equipamento, manter receitas atualizadas e registrar problemas nos pedidos. Os três pilares resolvem necessidades correspondentes na automação.

| Pilar | Pergunta central | Exemplo |
| --- | --- | --- |
| Orquestração | Quando e onde executar? | Evitar que bots disputem uma máquina |
| Versionamento | O que mudou e qual versão usar? | Voltar a uma versão funcional após falha |
| Auditoria | Quem fez o quê e quando? | Reconstruir execução e mudanças |

### Orquestração

Uma central agenda e dispara os bots, distribui execuções e acompanha seus estados. No modelo apresentado, deve evitar que dois bots tentem usar a mesma máquina ao mesmo tempo. O n8n já desempenha parte desse papel ao iniciar o Puppeteer e registrar o retorno. Na UiPath, o exemplo é o Orchestrator, cuja instalação não é exigida nesta unidade.

| Gatilho no Orchestrator | Funcionamento |
| --- | --- |
| Tempo | Inicia em horários programados |
| Fila | Inicia quando há novos itens para processar |

```mermaid
flowchart TD
    T[Gatilho de tempo] --> O[Orchestrator]
    Q[Novos itens na fila] --> O
    O --> A[Máquina A - bot web]
    O --> B[Máquina B - bot desktop]
    A --> P[Painel de status]
    B --> P
```

O painel de execuções permite acompanhar origem do disparo, estado, máquina, horário inicial e final. Um clique manual em cada bot não oferece sozinho a coordenação necessária em escala.

### Versionamento

Um fluxo visual também é software sujeito a mudanças. Um seletor pode ser ajustado, uma etapa removida ou uma condição modificada. Guardar versões permite identificar alterações, testar correções e recuperar um estado funcional.

```mermaid
flowchart LR
    A[v1 - funcional] --> B[v2 - seletor ajustado]
    B --> C[v3 - nova etapa falha]
    C -->|Rollback| B
```

Analogia com Git: comparar versões facilita localizar uma alteração que introduziu regressão. A aula descreve o Orchestrator associando processos a versões de pacotes. A opção Rollback apresentada retorna especificamente à versão imediatamente anterior utilizada. Isso não deve ser confundido com selecionar arbitrariamente qualquer versão por meio de outros recursos.

### Auditoria

Logs registram acontecimentos; monitoramento acompanha a operação; auditoria reúne rastros para reconstruir ações e execuções, inclusive mudanças realizadas por usuários. No material, a auditoria amplia o acompanhamento de um único workflow para uma operação com vários bots e máquinas.

| Registro | Exemplo fictício |
| --- | --- |
| Origem | Gatilho de fila |
| Máquina | agente-web-01 |
| Início | 08:00:00 |
| Fim | 08:00:12 |
| Resultado | Concluído |
| Versão (complemento útil) | v2 |

Na página Audit do Orchestrator, o PDF destaca usuário, componente, ação e horário, com possibilidade de exportação CSV. Não confundir esse registro de ações administrativas com os dados de cada execução individual: ambos contribuem para rastreabilidade.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant A as Agente
    participant R as Registro de execução
    O->>A: Disparar bot
    O->>R: Registrar origem e início
    A-->>O: Resultado
    O->>R: Registrar fim e estado
```

### Dois cenários

**Rede de filiais:** agendar fechamento de caixa, acompanhar filiais que concluíram ou falharam, atualizar versão somente onde necessário e demonstrar que a operação ocorreu no dia correto.

**Central de Notas:** distribuir lançamentos entre bot web e desktop, prevenir disputa de recursos, ajustar versões sem afetar outros bots e preservar o rastro de cada lançamento. O texto-base cita mais de mil lançamentos anuais no case; não se trata de uma medição da execução do estudante.

### Exercícios de fixação

1. Dois bots disputam uma máquina. Qual pilar resolve a coordenação?
2. Uma versão nova alterou um seletor e passou a falhar. Qual pilar permite investigar a alteração?
3. Qual gatilho do Orchestrator reage a novos itens?
4. A página Audit pode ser exportada em CSV? Quais campos são destacados?
5. Na sequência v1, v2, v3, a v3 falhou. Para qual versão a opção Rollback descrita retorna?

<details>
<summary>Gabarito comentado — Aula 12</summary>

1. Orquestração.
2. Versionamento, com possibilidade de retornar à versão anterior.
3. Gatilho de fila.
4. Sim. Usuário, componente, ação e horário.
5. v2, a versão imediatamente anterior utilizada.

</details>

---

## 5. Revisão integrada

| Conceito | Associação para lembrar |
| --- | --- |
| RPA | Imita ações humanas na interface |
| Bot | Roteiro |
| Agente | Executor |
| Orquestrador | Coordenador |
| Assistido | Usuário inicia |
| Não assistido | Disparo automático |
| Seletor | Identificador de elemento |
| Puppeteer | Controle de navegador |
| Browserless | Navegador hospedado |
| Headful | Janela visível |
| Headless | Sem janela visível |
| Studio | Construir e editar |
| Recorder | Gravar ações |
| OCR | Ler texto em imagem |
| Versionamento | Histórico de mudanças |
| Rollback | Retornar à versão anterior no exemplo |
| Auditoria | Rastro das ações e execuções |

### Pegadinhas importantes

- RPA não é a primeira escolha quando existe integração oficial adequada.
- Puppeteer é a ferramenta web da aula; UiPath Studio é a ferramenta desktop.
- Seletores baseados em propriedades são preferíveis a posições visuais frágeis.
- Não confundir Browserless com Puppeteer nem headless com ausência de navegador.
- Recorder gera atividades que podem ser modificadas no Studio.
- Um bot visual também precisa de versionamento.
- A página Audit permite exportar CSV.
- `NODES_EXCLUDE` não substitui a variável de autorização de pastas.
- Uma licença gratuita pode exigir ativação online.

### Simulado de revisão ativa

1. I: RPA é adequado quando o sistema só oferece interação pela interface. II: RPA reproduz cliques e digitações humanas. Julgue e relacione.
2. I: UiPath Community é gratuito no cenário estudado. II: sua ativação exige conexão online. Julgue e relacione.
3. I: o agente define sozinho o agendamento de todos os bots. II: o orquestrador coordena execuções. Julgue.
4. I: versionamento permite identificar mudanças que quebraram o bot. II: auditoria registra ações da operação. Julgue e relacione.
5. Uma página web muda a posição de um campo, mas preserva seu ID. O bot que usa esse ID necessariamente falha?
6. O Recorder gravou uma atividade incorreta. Qual ferramenta permite ajustá-la?
7. O n8n não consegue ler o CSV e retorna `Access to the file is not allowed`. O que verificar?
8. Uma operação tem 100 computadores com bots. Explique como os três pilares podem ajudar.

<details>
<summary>Gabarito comentado — Revisão integrada</summary>

1. V/V, II justifica I: a capacidade de interagir com a interface explica a adequação.
2. V/V, sem justificativa: a forma de ativação não explica a gratuidade.
3. F/V: o agente executa; a coordenação central é função do orquestrador.
4. V/V, sem justificativa direta: são pilares complementares com finalidades diferentes.
5. Não necessariamente. Um seletor por ID estável não depende da posição visual.
6. UiPath Studio.
7. `N8N_RESTRICT_FILE_ACCESS_TO`, pasta autorizada, grafia e inicialização na mesma sessão.
8. Orquestração distribui e acompanha execuções; versionamento controla mudanças e recuperação; auditoria demonstra quem fez o quê, quando e com qual resultado.

</details>

## Referências

- UniFECAF. [Low-Code Process Automation — Unidade III](../materiais/unidade-03-automacao-robotica-de-processos.pdf), PDF de 60 páginas, aulas 9–12.
- Ferramentas citadas no material: [Puppeteer](https://pptr.dev/), [Browserless](https://www.browserless.io/), [n8n](https://n8n.io/), [UiPath](https://www.uipath.com/) e [Git](https://git-scm.com/).
- Exemplos e exercícios complementares do intensivo de estudo.
