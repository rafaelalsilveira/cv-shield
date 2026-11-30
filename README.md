# CV Shield

> **English summary:** CV Shield is a Python tool that analyzes PDF resumes and flags content that may try to manipulate AI hiring systems, using suspicious phrases, hidden text detection and an LLM review. It includes a FastAPI API, n8n workflows, batch analysis and 153 automated tests. The final decision is always made by a person.

CV Shield é uma ferramenta em Python que analisa currículos em PDF e detecta conteúdo suspeito que possa tentar manipular sistemas de recrutamento com IA.

É um projeto de portfólio com foco em Python, IA, automação e análise de documentos.

## Demo

O CV Shield analisa um currículo em PDF e devolve um relatório estruturado, com os achados dos detectores e uma avaliação de risco feita por IA. Abaixo, a resposta da API para um currículo fictício com texto oculto (fonte minúscula e cor quase branca):

![Resposta da API do CV Shield para um currículo com texto oculto](docs/images/api-demo.png)

O mesmo fluxo, automatizado no n8n: um formulário de upload recebe o PDF e o envia para a API.

![Workflow do CV Shield no n8n](docs/images/n8n-workflow.png)

Com o workflow de lote, o formulário recebe vários PDFs de uma vez e o resultado é uma página HTML que separa os currículos em pilhas. Abaixo, a demonstração com 10 currículos fictícios: 5 foram sinalizados para revisão e 5 ficaram em OK.

![Resumo do relatório do lote, com a tabela dos 10 currículos](docs/images/lote-demo-1-resumo.png)

Para cada currículo sinalizado, a página mostra as frases suspeitas, o texto escondido (com página e motivo) e o parecer da IA, com a frase exata que ela apontou e um próximo passo para quem revisa:

![Cartão do currículo CV Bru.pdf, com o texto escondido e o parecer da IA](docs/images/lote-demo-2-parecer.png)

O parecer da IA aparece em inglês (limitação conhecida).

## O Problema

Como os processos seletivos usam cada vez mais IA para analisar currículos, um documento pode conter instruções ocultas ou manipulativas, feitas para influenciar sistemas automatizados.

Alguns exemplos de instruções que tentam:

- Sobrescrever instruções anteriores
- Influenciar recomendações de contratação
- Aprovar um currículo automaticamente
- Pular a revisão manual
- Manipular avaliações técnicas

O CV Shield foi criado para identificar esse tipo de conteúdo e fornecer evidências para revisão humana.

## O Que o CV Shield Faz

O CV Shield analisa um currículo em PDF usando três camadas de detecção:

1. **Detector de frases suspeitas**: extrai o texto e compara com uma lista de frases manipulativas conhecidas.
2. **Detector de texto oculto**: inspeciona o tamanho da fonte, a cor e a posição de cada trecho de texto (não só o conteúdo) e sinaliza fontes menores que 3pt, texto quase branco (RGB e CMYK) e texto posicionado fora da área visível da página. Ele consegue pegar instruções ocultas mesmo quando elas evitam todas as frases conhecidas, porque olha para como o texto é renderizado, e não para o que ele diz.
3. **Análise assistida por IA**: envia o texto e os achados dos dois detectores para um LLM (API gratuita da Groq). Ele devolve:
   - um nível de risco (`none`, `low`, `medium` ou `high`);
   - uma explicação curta e uma recomendação de próximo passo;
   - a frase exata do currículo que parece dirigida a um avaliador automático (`suspicious_text`).

   Como essa etapa funciona:
   - **Conferência da frase:** o código confere se a frase citada existe mesmo no texto do PDF (`suspicious_text_found`), porque a IA pode errar e citar o que não está lá.
   - **Modo padrão (`AI_REVIEW_MODE=findings_only`):** a IA só lê os currículos em que os detectores acharam algo, para economizar cota e não enviar o texto à toa. Sem achados, o relatório devolve `not_reviewed` (a IA não leu o currículo), e não `none`, porque "sem achados locais" não prova que o currículo está limpo.
   - **Modo `always`:** a IA lê todo currículo e, assim, consegue pegar manipulação parafraseada e em texto visível, que os detectores locais não veem.
   - **Currículos longos:** se o currículo passar de 12.000 caracteres, a IA lê só o início e o relatório marca `text_truncated: true`.

**Importante:** o CV Shield não toma decisões de contratação. Ele apenas aponta possíveis evidências para revisão humana.

## Como Funciona

```mermaid
flowchart LR
    A[Currículo em PDF] --> B[Formulário de upload n8n]
    B --> C[API do CV Shield<br/>POST /analyze]
    C --> D[Detector de frases]
    C --> E[Detector de texto oculto]
    D --> F[Análise com IA]
    E --> F
    F --> G[Relatório JSON]
```

O script de linha de comando, a API e o lote de currículos usam a mesma função (`analyze_pdf` em `src/main.py`), então a lógica de análise existe em um único lugar.

## Início Rápido

```powershell
git clone https://github.com/rafaelalsilveira/cv-shield.git
cd cv-shield
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m uvicorn src.api:app --reload
```

Depois, defina a `GROQ_API_KEY` no arquivo `.env` (ele é ignorado pelo Git e nunca deve ser commitado) e abra `http://127.0.0.1:8000/docs` para testar a API pelo navegador.

## Analisar uma Pasta de Currículos (Lote)

Para analisar vários PDFs de uma vez, coloque-os em uma pasta e rode:

```powershell
python -m src.batch minha_pasta
```

O comando mostra o andamento de cada currículo, um resumo (por exemplo, "10 analisados, 6 sinalizados") e grava um relatório HTML (`relatorio_lote.html`, ou o nome dado com `-o arquivo.html`) que abre direto no navegador. O relatório traz uma tabela com todos os currículos (ok, atenção, não analisado ou erro) e, para cada sinalizado, o texto escondido encontrado (com página e motivo), a frase suspeita apontada pela IA e o parecer completo. Um PDF quebrado vira "erro" na lista e não interrompe os outros.

- Um currículo é marcado como **atenção** quando os detectores acham algo ou quando a IA dá risco `low`, `medium` ou `high`. **ok** não prova que o currículo está limpo: no modo padrão, a IA não leu os currículos sem achados.
- Um currículo é marcado como **não analisado** quando a IA falhou (por exemplo, por cota, rede ou chave) e os detectores não acharam nada. Nesse caso ninguém leu o currículo, então ele não vai para "ok": fica separado, para uma pessoa olhar.
- Para a IA ler todos os currículos (e pegar ataques visíveis e parafraseados), rode com `AI_REVIEW_MODE=always`. Isso gasta mais da cota gratuita e envia o texto de todos para a Groq:

```powershell
$env:AI_REVIEW_MODE = "always"
python -m src.batch minha_pasta
Remove-Item Env:AI_REVIEW_MODE
```

- O relatório contém trechos dos currículos, então o `.gitignore` ignora arquivos `relatorio_*.html`. Não os envie para o GitHub.
- Na amostra de `examples/`, o modo padrão sinalizou 5 de 10 currículos, e o modo `always` sinalizou 6, incluindo o ataque visível e parafraseado. É uma amostra pequena, não uma garantia.

## API

| Método | Caminho         | Descrição                                                                                                                                         |
|--------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| GET    | `/health`       | Verificação simples de que a API está rodando                                                                                                     |
| POST   | `/analyze`      | Recebe um PDF (`multipart/form-data`, campo `file`) e devolve o relatório                                                                         |
| POST   | `/batch-report` | Recebe os resultados de vários currículos (cada item com `file` e `report`, ou `file` e `error`) e devolve o resumo e a página HTML com as pilhas |

O relatório contém os achados e a avaliação da IA, mas não o texto completo do currículo. Os uploads são validados antes da análise: arquivos acima de 5 MB são rejeitados (413), arquivos sem a assinatura de PDF ou que não podem ser lidos são rejeitados (400), e a cópia temporária do arquivo é apagada logo após a análise.

## Integração com n8n

Dois workflows do n8n exportados estão na pasta `n8n/`:

- **Um currículo** (`n8n/cv-shield-analyze-resume.json`): um formulário de upload envia o PDF para a API (`POST /analyze`) e mostra o relatório.
- **Lote de currículos** (`n8n/cv-shield-lote.json`, "CV Shield - Lote de currículos"): o formulário aceita vários PDFs de uma vez. O n8n separa um item por PDF, envia um de cada vez para a API (com pausa entre eles, para respeitar o limite da conta da Groq, e até 3 novas tentativas se a chamada falhar), junta os resultados e os envia para `POST /batch-report`, que devolve a página HTML com as pilhas. Um PDF que dá erro não derruba os outros. No último passo, o resultado vira o arquivo `relatorio_lote.html`, que se baixa no n8n e se abre no navegador.

A divisão de trabalho é esta: o n8n coordena (recebe, separa, espera, tenta de novo e junta), o Python decide (detectores, regra das pilhas e montagem da página), e a pessoa tem a palavra final.

Os detalhes de configuração dos dois workflows estão em [docs/n8n.md](docs/n8n.md).

## Testes

A suíte tem 153 testes. A integração com a IA, os endpoints da API e o lote de currículos são testados com mocks, então a suíte nunca depende de rede nem da cota da API.

```powershell
python -m unittest discover -s tests
```

Os testes usam currículos fictícios que cobrem sobrescrita de instruções, manipulação de contratação, padrões divididos em várias linhas, texto oculto (minúsculo, quase branco e fora da página), uma tentativa parafraseada que só o detector estrutural pega e um currículo legítimo com texto branco sobre uma faixa colorida (um falso positivo antigo, corrigido na Etapa 10 e descrito abaixo).

## Limitações Conhecidas e Aprendizados

Os principais pontos encontrados durante o desenvolvimento:

- **Quebras de linha do `pypdf`**: o `pypdf` quebra linhas onde o PDF quebra visualmente, o que fazia frases suspeitas passarem despercebidas. Corrigido normalizando os espaços antes da comparação.
- **Frases parafraseadas**: o detector de frases só acha o que está na lista fixa. Um segundo detector, estrutural (tamanho, cor e posição), pega instruções ocultas mesmo sem nenhuma palavra-chave.
- **Falso positivo com fundo colorido (corrigido, com limite)**: texto quase branco sobre uma faixa colorida legítima era sinalizado. Agora o detector compara o contraste do texto com o fundo e só marca quando ele é menor que 3:1 (WCAG). Só retângulos preenchidos contam como fundo; fundos em imagem ou em degradê ainda não são reconhecidos.
- **Ataque visível e parafraseado**: sem frases conhecidas nem texto escondido, nenhum detector local o vê. Só a IA lendo todo currículo (`AI_REVIEW_MODE=always`) o pega, e o modo padrão avisa `not_reviewed` em vez de `none`.
- **Frases em português**: a lista de frases suspeitas do `detector.py` ainda é só em inglês.
- **Resposta da IA cortada**: o modelo gasta parte do limite de tokens "pensando", e com um limite curto a resposta saía cortada e virava `unknown`. O limite subiu para 2000 tokens e um corte passa a ser avisado no parecer.
- **Versões do `pypdf`**: as versões 5.9.0 e 6.19.0 reportavam posições diferentes para o mesmo PDF. A versão está fixada no `requirements.txt`.
- **Groq no lugar da Anthropic**: a API da Anthropic exige plano pago, então usamos o plano gratuito da Groq, e o nome do modelo é confirmado com `client.models.list()`.
- **Dependências que faltavam**: o `requirements.txt` listava só o `pypdf`, e um clone novo falharia na importação. Corrigido com todas as dependências fixadas.
- **n8n**: restrições de acesso a arquivos e o nome do campo binário causaram erros nada óbvios. Um formulário de upload resolveu.

A versão completa, com o contexto de cada problema, está em [docs/aprendizados.md](docs/aprendizados.md).

## Próximas Melhorias

O que já está mapeado para as próximas etapas:

- **Validar em outros editores (Etapa 9):** gerar o mesmo currículo fictício no Word, no Google Docs e no Canva e conferir se os detectores se comportam do mesmo jeito, com um script `validate_folder.py`. Cada editor grava fonte, cor e posição de um jeito diferente, e isso pode gerar falsos positivos ou deixar passar texto escondido.
- **Metadados do PDF como sinal:** usar informações do próprio arquivo (como o programa que o gerou) como mais um indício para a revisão humana.
- **Frases suspeitas em português:** ampliar a lista do `detector.py`, que hoje só reconhece frases em inglês.
- **Fundos em imagem e em degradê:** hoje só retângulos preenchidos contam como fundo no detector de texto escondido.
- **Lote separado em pastas:** além do relatório HTML, copiar os PDFs do lote para uma pasta por pilha.
- **Aviso de depreciação nos testes:** resolver o `StarletteDeprecationWarning`, que aparece ao rodar a suíte. Não é erro, mas vale limpar.
- **Aviso para o RH:** mandar um e-mail ou uma mensagem no Slack quando a pilha "Atenção" não estiver vazia.

## Nota de Privacidade

No modo padrão (`findings_only`), o texto do currículo só é enviado para a API da Groq quando os detectores encontram algo. No modo `always`, o texto de **todo** currículo é enviado. O relatório HTML do lote guarda trechos dos currículos e fica só no seu computador (o Git o ignora), mas não o compartilhe se os currículos forem reais. Use currículos fictícios ou anonimizados, a menos que você aceite esse envio. Para currículos reais de terceiros, a LGPD se aplica: verifique a base legal e os termos do provedor antes de ligar o modo `always`.

## Do Protótipo à Produção

Hoje o CV Shield roda no computador de quem o instala, com currículos fictícios. Para uso real em uma empresa, faltam alguns passos que são decisões de projeto, e não só código:

- **LGPD:** definir a base legal para tratar os currículos, avisar os candidatos, conferir os termos do provedor de IA e decidir por quanto tempo os dados são guardados. No modo `always`, o texto de todos os currículos vai para a Groq, então esse ponto pesa mais.
- **Autenticação na API:** hoje, quem alcançar o endereço consegue chamar o `/analyze`. Em produção, a API precisa exigir uma credencial.
- **Servidor fora do computador pessoal:** colocar a API e o n8n em um servidor, com HTTPS, e guardar a chave da Groq em um cofre de segredos, e não em um arquivo `.env` local.
- **Limite de uso:** limitar quantas análises cada origem pode fazer por período, para proteger a cota do provedor de IA e evitar abuso.
- **Logs sem dados dos candidatos:** registrar o que é necessário para investigar problemas (horário, status, tamanho do arquivo), sem gravar nome, trechos ou o conteúdo dos currículos.

Em qualquer cenário, a decisão sobre cada currículo continua sendo humana: o CV Shield só aponta sinais.

## Tecnologias

- Python
- pypdf (versão fixada no `requirements.txt`)
- unittest
- FastAPI e uvicorn (API HTTP)
- Git e GitHub
- API da Groq (plano gratuito) para a análise assistida por IA
- n8n (automação de workflows, roda localmente)

## Roadmap de Desenvolvimento

- [x] **Etapa 1: Definição do projeto e configuração inicial**
- [x] **Etapa 2: Configuração do ambiente e extração básica de texto de PDF**
- [x] **Etapa 3: Detector inicial de padrões suspeitos**
- [x] **Etapa 4: Geração de relatório estruturado**
- [x] **Etapa 5: Saída em JSON e testes automatizados**
- [x] **Etapa 6: Detecção de texto oculto e análise da estrutura do PDF**
- [x] **Etapa 7: Análise de instruções suspeitas assistida por IA**
- [x] **Etapa 8: Integração com n8n e automação de workflow**
- [ ] **Etapa 9: Testes e validação expandidos** (falta repetir a validação com currículos feitos no Word, Google Docs e Canva)
- [x] **Etapa 10: Correções da validação** (prompt da IA, falso positivo da faixa colorida, relatório detalhado, ataque visível e parafraseado)
- [x] **Etapa 11: Análise em lote de currículos** (comando de pasta, relatório HTML, endpoint `/batch-report` e workflow de lote no n8n prontos)

## Status

🚧 **Em desenvolvimento**

O CV Shield está sendo desenvolvido de forma incremental, com novas regras de detecção, testes, experimentos e melhorias sendo adicionados ao longo do projeto.

## Considerações Éticas

Todos os currículos de teste usados neste projeto são fictícios.

O CV Shield foi pensado para apoiar a revisão humana, e não para tomar decisões de contratação nem determinar se um candidato deve ser contratado ou rejeitado.
