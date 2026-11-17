---
titulo: "Módulo 6: Desafio Final - O Ciclo Colaborativo Completo no GitHub"
trilha: "web scraping"
nivel: "avançado"
tempo_estimado: "45 minutos"
pre_requisitos: "Módulos 1 ao 5 (GitHub) e Trilha de Git"
autor: "Pi Júnior"
revisor: "Equipe Técnica"
atualizado_em: "17/11/2026"
---

# Módulo 6: Desafio Final - O Ciclo Colaborativo Completo no GitHub

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Executar de ponta a ponta o fluxo colaborativo oficial de 6 passos da Pi Júnior sem consultar tutoriais passo a passo.
- Integrar gestão ágil (Issue e Kanban) com engenharia de software (Branch, Commits, Push, Pull Request e Code Review).
- Manter o ambiente local limpo e sincronizado após a conclusão de um ciclo de entrega na nuvem.

---

## 1. Mapa do conceito

### O que é

Este módulo é a simulação completa do fluxo de trabalho real de um consultor de projetos da Pi Júnior. Você vai percorrer os **seis pilares da colaboração**: (1) manter o repositório clonado e atualizado, (2) criar uma branch vinculada a uma tarefa planejada, (3) desenvolver com commits limpos e seguros, (4) publicar a branch na nuvem, (5) abrir um Pull Request rastreável e (6) passar por revisão, merge e sincronização final.

### Por que importa na Pi Júnior

Seja desenvolvendo um extrator de dados em **web scraping**, um painel em **dashboards** ou um fluxo de **agentes de IA**, este ciclo de 6 passos é o padrão operacional da empresa. Quem domina o *porquê* de cada etapa nunca trava quando um `push` é rejeitado ou quando um colega atualiza a `main` no meio do dia.

### Como se conecta com o resto

- **Vem antes:** Módulos 1 ao 5 da trilha de GitHub e toda a trilha de Git local.
- **Vem depois:** Nenhum.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
| :--- | :--- |
| **Ciclo de 6 Passos** | Fluxo padrão: Clonar/Atualizar -> Branch -> Commits -> Push -> Pull Request -> Revisão e Merge. |
| **Rastreabilidade** | Capacidade de ligar uma linha de código a um commit, a um PR e à issue que originou a demanda. |
| **Sincronização Pós-Merge** | Ato de voltar à `main`, puxar a versão integrada (`git pull`) e apagar branches já utilizadas. |
| **Segurança de Repositório** | Garantia de que nenhuma chave de API, token ou dado sensível entrou no histórico remoto. |

---

## 2. Mínimo para começar

### O essencial

- **Passo 1 (Base):** `git switch main` + `git pull` (Nunca inicie uma tarefa a partir de uma base desatualizada).
- **Passo 2 (Isolamento):** `git switch -c feat/<numero-issue>-<descricao>` (Trabalhe isolado da `main`).
- **Passo 3 (Registro):** `git add` seletivo + `git commit` semântico (Nunca envie segredos ou arquivos temporários).
- **Passo 4 (Nuvem):** `git push -u origin <branch>` (Torne seu trabalho visível e seguro no GitHub).
- **Passo 5 e 6 (Revisão e Fechamento):** PR com `Closes #X` -> Code Review -> Merge -> Limpeza local e remota.

### Preparação do ambiente

Certifique-se de que está autenticado no GitHub, com o repositório de treino clonado na sua máquina e sem alterações não comitadas pendentes. Consulte o [guia de fluxo do GitHub (GitHub Flow)](https://docs.github.com/pt/get-started/using-github/github-flow).

Para conferir que o seu ambiente local está limpo e pronto para iniciar o desafio final, execute:

```bash
git switch main && git status

```

O resultado deve confirmar que você está na branch `main` e exibir *"nothing to commit, working tree clean"*.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
| --- | --- | --- | --- | --- |
| [Fluxo do GitHub (GitHub Flow) - GitHub Docs](https://docs.github.com/pt/get-started/using-github/github-flow) | documentação oficial | pt | 10 min | Revisar a visão geral do ciclo de vida de branches e Pull Requests. |

### Estou pronto para o desafio?

* [ ] Sei explicar de memória os 6 passos do fluxo colaborativo e por que cada um existe.
* [ ] Sei como resolver se o GitHub recusar meu `push` com a mensagem `fetch first`.
* [ ] Estou com o terminal aberto na pasta do repositório de treino e com a `main` limpa.

---

## 3. Desafio aberto

### Contexto

Você foi encarregado de entregar uma melhoria na documentação interna do projeto da Pi Júnior, desde a formalização da demanda no quadro da equipe até a entrega final revisada e integrada na branch oficial (`main`).

### Enunciado

Execute o ciclo colaborativo completo de ponta a ponta:

1. Abra uma **Issue** detalhada no repositório propondo a criação de um arquivo de consulta rápida com os principais comandos de Git e GitHub (`docs/guia-rapido.md`) e posicione o cartão no quadro Kanban (*Projects*).
2. No seu computador, atualize a `main`, crie uma branch vinculada ao número dessa issue e escreva o guia em Markdown dentro de `docs/guia-rapido.md`, garantindo que nenhum arquivo de rascunho pessoal ou arquivo sensível de teste (`.env`) vaze para o Git.
3. Envie a branch para o GitHub e abra um **Pull Request** completo, vinculando o fechamento automático da issue (`Closes #...`), documentando como conferir a formatação e solicitando a revisão de um colega (ou líder).
4. Participe do processo de revisão (realizando ajustes se solicitados pelo revisor ou revisando o PR de um parceiro) e, após o merge ser concluído na `main`, sincronize seu ambiente local apagando a branch obsoleta.

### Requisitos e restrições

- Todo o fluxo deve ser rastreável: Issue -> Branch com número da issue -> PR com `Closes #numero` -> Merge -> Issue fechada automaticamente.
- Arquivos temporários ou de teste locais (como um arquivo `.env` criado para simular segredos) **não podem** aparecer nos arquivos alterados do Pull Request.
- Ao final, o comando `git branch` local deve listar apenas a `main`, e o arquivo `docs/guia-rapido.md` deve estar presente nela após o `git pull`.
- Tempo sugerido: 45 minutos.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Comece sempre pelo planejamento na nuvem (criando a Issue e movendo o Kanban) antes de digitar qualquer comando `git switch -c` no seu terminal.

??? tip "Pista 2: uma ferramenta ou conceito útil"

    Antes de dar `git push`, rode `git status` e `git diff --staged` para auditar seus arquivos e garantir que o `.gitignore` bloqueou qualquer arquivo sensível de teste.

??? tip "Pista 3: um ponto de atenção"

    Depois que o PR for aprovado e integrado na interface web do GitHub, você ainda estará na sua branch antiga no terminal. Lembre-se de rodar `git switch main`, depois `git pull` e, por fim, `git branch -d <nome-da-branch>` para encerrar o ciclo com chave de ouro.

### Critérios de pronto

O desafio está concluído quando:

- [ ] A Issue original consta como **Closed** automaticamente após a integração do Pull Request.
- [ ] O arquivo `docs/guia-rapido.md` está integrado na branch `main` do repositório remoto sem nenhum arquivo sensível ou rascunho lixo.
- [ ] O histórico remoto (`git log --oneline` na `main`) mostra a entrega concluída e a sua máquina local está limpa e atualizada.

---

## 4. Pergunta de pesquisa

### A pergunta

Imagine que, mesmo com todo o cuidado, você comitou e deu `git push` de uma **chave de API secreta** para um repositório no GitHub, e percebeu isso logo após abrir o Pull Request. Por que simplesmente apagar a linha da chave em um novo commit **não resolve** o problema de segurança, e quais são as duas ações obrigatórias imediatas que você deve tomar?

### Por que essa pergunta

Vazamento de credenciais é o incidente mais grave em projetos de tecnologia. Saber como agir imediatamente diante de um vazamento protege tanto a Pi Júnior quanto os clientes que confiam seus sistemas à empresa.

### Por onde começar (opcional)

* Palavras-chave para buscar: *vazamento chave api github o que fazer, removing sensitive data from a repository github, revogar token vazado*.

### Como responder

Escreva de 3 a 6 linhas na sua nota (seção 5) contendo:

1. a resposta, com suas palavras;
2. as fontes consultadas (com link);
3. se possível, como você testou ou simulou a prevenção na prática.

---

## 5. Entregável documentado

### O que entregar

1. Ciclo completo executado no repositório (Issue fechada, PR integrado e ambiente sincronizado).
2. Uma **nota em Markdown** com o modelo abaixo.

**Onde entregar:** na pasta `entregas/<seu-nome>/semana-02/modulo-06/`, por meio de um **Pull Request** final.

**Nome do arquivo:** `docs/nota-m06-<seu-nome>.md`

### Estrutura de arquivos sugerida

```text
.
├── docs/
│   └── nota-m06-<seu-nome>.md
├── src/
│   └── utilitario.py
├── entregaveis/
│   └── .gitkeep
├── .gitignore
└── README.md

```

### Modelo da nota

```markdown
# Módulo 6 (GitHub - Desafio Final): nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases.

## O que eu fiz
Links da Issue e do Pull Request, descrição do fluxo de 6 passos executado e os principais comandos utilizados.

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei durante o ciclo colaborativo, e como saí dele.

## Resposta à pergunta de pesquisa
Minha resposta sobre por que apagar a chave num novo commit não basta e o que fazer imediatamente.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passo a passo resumido do ciclo colaborativo completo para que outro trainee consiga executar.

## Dúvidas que ficaram
O que ainda gostaria de aprofundar antes de iniciar os projetos reais nas trilhas técnicas.

```

---

Links verificados em: 17/11/2026
