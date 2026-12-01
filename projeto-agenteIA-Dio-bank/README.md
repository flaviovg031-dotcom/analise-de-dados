# DIO Bank

**Sua vida financeira, sob uma nova inteligência.**

O **DIO Bank** é um projeto educacional de organizador financeiro pessoal com uma interface conversacional. A proposta é permitir que uma pessoa consulte contas, saldos e transações em português e receba explicações simples, apoiadas em dados financeiros estruturados.

O projeto é desenvolvido no contexto do desafio da DIO sobre **Model Context Protocol (MCP), Pluggy, Plaid Sandbox e Lovable**.

> **Aviso:** a primeira versão utiliza dados fictícios de demonstração. Ela não representa uma instituição financeira, não acessa contas bancárias reais e não realiza pagamentos ou transferências.

## Índice

- [Objetivo e público](#objetivo-e-público)
- [Onde o usuário utiliza o assistente](#onde-o-usuário-utiliza-o-assistente)
- [O que o assistente responde](#o-que-o-assistente-responde)
- [Arquitetura e origem dos dados](#arquitetura-e-origem-dos-dados)
- [Como usar o DIO Bank](#como-usar-o-dio-bank)
- [Configurar os servidores MCP no Codex](#configurar-os-servidores-mcp-no-codex)
- [Consultar dados no Plaid Sandbox](#consultar-dados-no-plaid-sandbox)
- [Como executar o projeto](#como-executar-o-projeto)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Melhoria escolhida](#melhoria-escolhida)
- [Publicação e repositório](#publicação-e-repositório)
- [Evidências do desafio](#evidências-do-desafio)
- [Situação da implementação](#situação-da-implementação)
- [Referências](#referências)

## Objetivo e público

O objetivo do DIO Bank é organizar informações financeiras pessoais em uma experiência simples de conversa. O usuário pergunta sobre sua vida financeira; o assistente identifica a intenção, consulta a fonte disponível, organiza os resultados e explica os números.

**Público inicial:** alunos da DIO e um grupo controlado de usuários de teste.

**Idioma da experiência:** português brasileiro (`pt-BR`).

**Escopo do MVP:**

- Listar contas, tipos de conta e moedas.
- Consultar saldo atual e saldo disponível por conta.
- Diferenciar dinheiro disponível, dívidas e limites de crédito.
- Consultar transações por período e conta.
- Apresentar as cinco transações mais recentes.
- Resumir movimentações por categoria.
- Analisar receitas, despesas e fluxo de caixa quando os dados permitirem.
- Explicar resultados em linguagem simples, sem inventar informações.

O MVP é somente de leitura. Não inclui pagamentos, transferências, contratação de crédito ou qualquer operação bancária de escrita.

## Onde o usuário utiliza o assistente

Na primeira entrega, o cliente utiliza o DIO Bank diretamente em uma aplicação web publicada, com o **chat financeiro como principal experiência**. O aplicativo é construído no Lovable e pode ser aberto em navegadores de desktop e celular.

O assistente foi pensado para responder no contexto em que o usuário precisa entender suas finanças. Nesta versão do desafio, esse contexto é o próprio DIO Bank. A arquitetura poderá ser adaptada futuramente para incorporar o assistente a produtos de outras indústrias, como lojas ou agências de viagem.

## O que o assistente responde

Exemplos de perguntas que o usuário pode fazer:

- “Quais contas estão disponíveis?”
- “Qual é o saldo de cada conta?”
- “Quanto tenho disponível?”
- “Mostre minhas cinco transações mais recentes.”
- “Quanto gastei no período consultado?”
- “Quais categorias concentraram minhas despesas?”
- “Como ficou meu fluxo de caixa?”

As respostas devem indicar o período consultado, a moeda, a quantidade de registros analisados e eventuais limitações. Quando não houver dados suficientes, o assistente deve explicar a limitação em vez de estimar ou inventar valores.

## Arquitetura e origem dos dados

A arquitetura separa a interface, o assistente, as ferramentas MCP e os provedores de dados. A configuração local de MCP no Codex é utilizada durante o desenvolvimento e **não é transferida automaticamente para o aplicativo publicado**.

| Componente | Papel no projeto | Origem dos dados |
|---|---|---|
| Lovable | Construção da interface web e experiência de chat | Interface do produto |
| Codex | Ambiente de desenvolvimento que utiliza os servidores MCP configurados localmente | Ferramentas MCP disponíveis na sessão do Codex |
| Pluggy Docs MCP | Consultar documentação, conceitos, referências de API e exemplos de integração Pluggy | Documentação pública da Pluggy; não fornece por si só os dados bancários fictícios deste exercício |
| Plaid Sandbox MCP | Preparar um Item de teste e apoiar consultas de dados fictícios | Ambiente Sandbox da Plaid |
| Plaid Sandbox API | Retornar contas, saldos e transações do Item de teste | `https://sandbox.plaid.com` |
| Supabase | Backend previsto para autenticação, persistência e regras de acesso | PostgreSQL e serviços Supabase, quando conectados |
| Camada MCP/backend do DIO Bank | Ponte futura entre o assistente publicado e ferramentas financeiras | A ser implementada e protegida no servidor |

### Pluggy e Plaid têm funções diferentes

- **Pluggy:** no roteiro deste desafio, o servidor `https://mcp.pluggy.ai/mcp` é usado para consultar a documentação viva da Pluggy. A conexão de documentação é remota, usa Streamable HTTP e não exige chave de API para as consultas públicas de documentação.
- **Plaid:** o Sandbox fornece o laboratório de dados fictícios usado para criar um Item de teste e ler contas, saldos e transações. A Plaid é utilizada aqui como ambiente de testes; ela não representa o Open Finance brasileiro.

Não existe transferência automática de dados entre a Pluggy e a Plaid. Para uma futura conexão real via Pluggy, o DIO Bank precisará implementar a integração de dados com suas próprias credenciais, consentimento do usuário e controles de segurança.

### Fluxo de uma pergunta

1. O usuário envia uma pergunta no chat.
2. A aplicação identifica o tipo de informação solicitado.
3. A camada de serviços consulta a ferramenta ou fonte de dados autorizada.
4. O backend organiza os registros e realiza os cálculos necessários.
5. O assistente explica os resultados em português.
6. A interface apresenta a resposta, tabelas ou gráficos quando forem úteis.

Para a aplicação publicada, essa execução deve ocorrer por um backend seguro. Não se deve chamar um servidor MCP local do computador do desenvolvedor diretamente pelo navegador.

## Como usar o DIO Bank

1. Acesse o endereço da aplicação publicado (preencher em [Publicação e repositório](#publicação-e-repositório)).
2. Confira o aviso **“Ambiente de demonstração — dados fictícios”**.
3. Abra a área **Assistente financeiro**.
4. Escolha uma sugestão de pergunta ou escreva sua própria pergunta em português.
5. Envie a mensagem pelo botão de envio ou pela tecla Enter, conforme a interface implementada.
6. Confira o período, a moeda e os dados que fundamentam a resposta.
7. Inicie uma nova conversa ou consulte o histórico, quando esses recursos estiverem habilitados.

Sugestões para testar a experiência:

- “Mostre minhas contas e seus tipos.”
- “Qual é o saldo atual e o saldo disponível de cada conta?”
- “Liste as cinco transações mais recentes.”
- “Agrupe as despesas por categoria.”
- “Explique três padrões observados nas transações consultadas.”

> Os comandos acima descrevem a experiência esperada. A disponibilidade de cada consulta depende de a fonte de dados correspondente estar conectada e validada na versão publicada.

## Configurar os servidores MCP no Codex

Esta seção descreve a configuração local utilizada durante o desenvolvimento. Ela não configura, sozinha, as integrações do site publicado.

### 1. Pluggy Docs MCP — Streamable HTTP

No Codex (aplicativo ou ambiente compatível):

1. Abra **Settings / Configurações → MCP servers**.
2. Escolha **Add server / Adicionar servidor**.
3. Informe o nome `pluggy` ou `pluggy-docs`.
4. Selecione **Streamable HTTP** como transporte.
5. Informe a URL `https://mcp.pluggy.ai/mcp`.
6. Deixe autenticação e cabeçalhos vazios para consultar a documentação pública.
7. Salve e reinicie o Codex, se solicitado.
8. Em uma conversa nova, execute `/mcp` e confirme que o servidor está disponível.

Exemplo equivalente em `config.toml` do Codex:

```toml
[mcp_servers.pluggy]
url = "https://mcp.pluggy.ai/mcp"
```

Teste com uma pergunta como:

> Use o MCP da Pluggy para explicar o que é um Item e a diferença entre Item, conta e transação. Inclua as fontes consultadas.

Outra verificação útil:

> Use o MCP da Pluggy para listar os endpoints de transações e explicar método, caminho e finalidade de cada um. Consulte somente a documentação; não execute operações de escrita.

**Importante:** o Pluggy Docs MCP é uma fonte de documentação. A configuração acima não conecta uma conta bancária nem importa transações para o DIO Bank.

### 2. Plaid Sandbox MCP — STDIO

O servidor da Plaid utilizado no desafio é executado localmente pelo Codex. Ele precisa do `uv`/`uvx` e das credenciais Sandbox da Plaid.

#### Criar/acessar uma conta de desenvolvedor Plaid

1. Acesse o [Plaid Dashboard](https://dashboard.plaid.com/).
2. Entre na área **Developers → Keys**.
3. Copie o **Client ID** e o **Sandbox Secret**.
4. Utilize somente as credenciais do ambiente **Sandbox**.
5. Não publique esses valores, não os coloque em prompts compartilhados e não os inclua em capturas de tela.

#### Instalar o uv no Windows

Abra o PowerShell e execute o instalador oficial:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Feche e abra novamente o PowerShell e confira a instalação:

```powershell
uv --version
Get-Command uvx | Select-Object -ExpandProperty Source
```

O segundo comando mostra o caminho completo do executável `uvx`. Guarde esse caminho para preencher a configuração do Codex. O caminho pode variar de um computador para outro.

#### Configurar no Codex

O Codex guarda a configuração MCP do usuário em:

```text
%USERPROFILE%\.codex\config.toml
```

Abra o arquivo com o Bloco de Notas:

```powershell
notepad "$env:USERPROFILE\.codex\config.toml"
```

Preserve as configurações que já existirem. Adicione o bloco abaixo e substitua:

- `C:/Users/SEU_USUARIO/.local/bin/uvx.exe` pelo caminho real exibido por `Get-Command uvx`;
- `SEU_CLIENT_ID_SANDBOX` pelo Client ID Sandbox;
- `SEU_SECRET_SANDBOX` pelo Secret Sandbox.

```toml
[mcp_servers.plaid]
command = "C:/Users/SEU_USUARIO/.local/bin/uvx.exe"
args = ["mcp-server-plaid"]
startup_timeout_sec = 60

[mcp_servers.plaid.env]
PLAID_CLIENT_ID = "SEU_CLIENT_ID_SANDBOX"
PLAID_SECRET = "SEU_SECRET_SANDBOX"
```

Use barras `/` no caminho mostrado no exemplo para evitar problemas de escape no TOML. Se o servidor `plaid` já existir no arquivo, edite a seção existente em vez de criar uma seção duplicada.

Salve o arquivo, reinicie o Codex e abra uma conversa nova. Execute `/mcp` e confirme se o servidor `plaid` aparece ativo.

> O exemplo segue a configuração do guia prático da DIO. Se a distribuição do servidor Plaid mudar, consulte o repositório e a documentação oficiais da Plaid antes de atualizar o comando.

## Consultar dados no Plaid Sandbox

Com o servidor Plaid disponível no Codex, valide o fluxo em etapas.

### Etapa A — verificar o servidor

Peça ao Codex:

> Verifique se o MCP `plaid` está disponível nesta conversa. Explique para que servem `/accounts/get` e `/transactions/get`. Não crie uma conexão ainda e não mostre credenciais.

### Etapa B — criar um Item de teste

Peça ao Codex:

> Use o MCP Plaid Sandbox para criar um Item de teste com o produto `transactions`, utilizando somente dados fictícios. Não exiba Client ID, Secret ou access_token na resposta. Informe apenas se a criação funcionou e se o token foi obtido.

O roteiro da DIO sugere a instituição **First Platypus Bank (`ins_109508`)** quando a ferramenta permitir escolher a instituição. Caso a ferramenta não permita essa escolha, não afirme que ela foi utilizada; registre qual instituição foi efetivamente confirmada.

Um **Item** representa a conexão de teste com uma instituição. A conexão pode disponibilizar várias contas, e cada conta pode ter várias transações.

### Etapa C — consultar contas, saldos e transações

Peça ao Codex:

> Continue usando o Item e o access_token obtidos anteriormente. Consulte somente `https://sandbox.plaid.com`, usando `/accounts/get` e `/transactions/get`. Consulte os últimos 90 dias incluindo a data atual e percorra todas as páginas. Mostre as contas em uma tabela com nome, tipo, saldo atual, saldo disponível e moeda. Depois mostre as cinco transações mais recentes com data, descrição, valor, conta e situação. Informe o período e a quantidade de registros consultados. Não mostre credenciais nem tokens.

Se o token anterior não estiver mais disponível na sessão, informe isso antes de criar outro Item. Não crie conexões repetidas sem necessidade.

### Regras de interpretação dos dados

- Na Plaid, valores positivos de transação representam saídas; valores negativos representam entradas.
- Preserve a moeda retornada pela API. Não transforme USD em BRL sem executar e declarar uma conversão real.
- Saldo de cartão e de empréstimo pode representar dívida, não dinheiro disponível.
- Disponível em um cartão pode representar limite de crédito, não saldo bancário.
- Separe transações pendentes das confirmadas nos totais.
- Transferências entre contas não devem ser classificadas automaticamente como consumo.
- Campos ausentes devem aparecer como “Não informado”.
- Não trate os saldos do Sandbox como atualização bancária em tempo real.

Os endpoints de leitura usados no exercício são `POST /accounts/get` e `POST /transactions/get`. Para a consulta de transações, confira a paginação e informe a quantidade total de registros efetivamente recuperados.

## Como executar o projeto

O código-fonte deve ser exportado do Lovable para o repositório GitHub `dio-bank`.

Depois de exportar:

1. Clone o repositório:

   ```bash
   git clone https://github.com/SEU_USUARIO/dio-bank.git
   cd dio-bank
   ```

2. Confira o `package.json` e utilize o gerenciador de pacotes indicado pelo projeto. Para um projeto que use npm:

   ```bash
   npm install
   npm run dev
   ```

3. Abra no navegador o endereço local informado pelo terminal.
4. Para gerar uma versão de produção, utilize o script de build definido no `package.json` (normalmente `npm run build`).

Os comandos acima pressupõem que o Lovable tenha exportado um projeto JavaScript/TypeScript com scripts npm. Se a estrutura exportada utilizar outro gerenciador ou scripts, siga os comandos presentes no `package.json` real.

### Supabase

O Supabase é o backend definido para a evolução do DIO Bank. Quando estiver conectado, deverá concentrar autenticação, persistência e regras de acesso por usuário.

As variáveis públicas necessárias ao frontend devem ser configuradas conforme a integração gerada pelo projeto. Segredos de Plaid, Pluggy e do provedor de IA devem permanecer exclusivamente em secrets do backend, como Supabase Edge Functions ou o serviço de backend escolhido.

Não coloque `PLAID_SECRET`, `PLAID_ACCESS_TOKEN`, `PLUGGY_CLIENT_SECRET` ou chaves privadas de IA em variáveis `VITE_`, `NEXT_PUBLIC_` ou qualquer outra variável exposta ao navegador.

## Segurança e privacidade

- Use apenas dados fictícios no ambiente de demonstração.
- Não solicite nem armazene senhas bancárias.
- Não exponha Client ID, Secret, access token ou API keys em prints, commits, logs públicos ou mensagens do chat.
- Não versione arquivos `.env` com valores reais.
- Mantenha segredos no backend ou na configuração local privada do Codex.
- Aplique autenticação e políticas de Row Level Security (RLS) no Supabase antes de armazenar dados associados a usuários.
- Garanta que cada usuário só consiga consultar os próprios dados.
- Mantenha as operações financeiras em modo somente leitura.
- Antes de uma futura integração Pluggy em produção, implemente consentimento explícito, gestão de autorização, revogação e os controles exigidos para o tratamento de dados financeiros.

## Melhoria escolhida

A melhoria proposta para o DIO Bank é a **análise de padrões de despesas por categoria e período**. Além de listar as transações, o assistente deverá agrupar os registros, calcular totais e médias, identificar concentrações de gastos e explicar até três observações relevantes.

A análise deve sempre informar qual conjunto de dados foi considerado. Uma amostra de cinco transações não pode ser apresentada como se representasse todo o período quando a análise utilizou um conjunto maior.

**Estado da melhoria:** validar e registrar o que estiver efetivamente implementado na versão publicada antes da entrega final.

## Publicação e repositório

- **Nome do repositório:** `dio-bank`
- **URL do GitHub:** `https://github.com/SEU_USUARIO/dio-bank` *(substituir pelo endereço real após criar o repositório)*
- **URL da aplicação publicada:** `PREENCHER_APOS_PUBLICACAO`
- **Plataforma de interface:** Lovable
- **Backend previsto:** Supabase

Não submeta este README com URLs de exemplo. Substitua os campos acima pelos endereços reais depois da publicação.

### Exportar do Lovable para o GitHub

1. Abra o projeto DIO Bank no Lovable.
2. Conecte sua conta GitHub, caso ainda não esteja conectada.
3. Crie ou selecione o repositório público `dio-bank` na sua própria conta.
4. Exporte/sincronize o código para esse repositório.
5. Confirme no GitHub que o `README.md` está na raiz e que o restante do código foi enviado.
6. Depois de publicar a aplicação, atualize a URL neste documento.

## Evidências do desafio

Antes da entrega, registre evidências visuais que comprovem o funcionamento real:

- Captura da configuração MCP da Pluggy, sem dados secretos.
- Captura do servidor Plaid Sandbox ativo no Codex, sem credenciais.
- Tabela de contas e saldos retornados pela Plaid.
- Tabela com as cinco transações mais recentes.
- Conversa no DIO Bank demonstrando uma pergunta e uma resposta baseada nos dados.
- Captura do aviso de que os dados apresentados são fictícios.
- Captura da aplicação publicada.

Revise cada captura antes de anexá-la ao repositório. Oculte Client ID, Secret, access token, chaves de API, dados pessoais e qualquer identificador sensível.

## Situação da implementação

Atualize esta lista conforme cada etapa for efetivamente testada. Não marque como concluída uma etapa que apenas foi planejada ou configurada, mas ainda não foi validada.

- [ ] Interface web implementada no Lovable.
- [ ] Chat funcional em português.
- [ ] Modo demonstração identificado e funcional.
- [ ] Servidor Pluggy Docs MCP validado no Codex.
- [ ] Servidor Plaid Sandbox MCP validado no Codex.
- [ ] Item Sandbox criado e confirmado.
- [ ] Contas e saldos consultados pela API Sandbox.
- [ ] Transações consultadas com paginação completa.
- [ ] Respostas do chat verificadas com dados estruturados.
- [ ] Supabase conectado, com autenticação e RLS testados.
- [ ] Backend seguro para execução das ferramentas MCP implementado.
- [ ] Aplicação publicada.
- [ ] Código exportado para repositório GitHub público.
- [ ] README e evidências revisados.

## Referências

### Materiais do desafio DIO

- [Apresentação da aula — MCP, Pluggy e Plaid Sandbox](https://hermes.dio.me/files/assets/e0d3f15d-6418-4ca0-98a7-4130b7832c43.pdf)
- [Guia prático — configuração, consultas, erros comuns e especificação Lovable](https://hermes.dio.me/files/assets/0e56ff91-f2bd-4f37-bd37-a330f5a844f2.pdf)
- [DIO Agent — repositório GitHub](https://github.com/digitalinnovationone/dio-agent)

### Documentação oficial

- [Pluggy Docs — Servidor MCP](https://docs.pluggy.ai/pt/docs/developer-tools/mcp)
- [Pluggy Docs — Início rápido](https://v2.docs.pluggy.ai/pt/docs/quickstart)
- [Plaid — Sandbox overview](https://plaid.com/docs/sandbox/)
- [Plaid — Transactions API](https://plaid.com/docs/api/products/transactions/)
- [Plaid — Sandbox API](https://plaid.com/docs/api/sandbox/)
- [Plaid — AI coding toolkit / Sandbox MCP](https://github.com/plaid/ai-coding-toolkit/tree/main/sandbox)
- [Astral — instalação do uv](https://docs.astral.sh/uv/getting-started/installation/)
- [Codex — configuração de servidores MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
- [Supabase — documentação](https://supabase.com/docs)

---

**DIO Bank — projeto educacional de Open Finance, MCP e inteligência artificial.**
