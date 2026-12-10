# Skills e MCPs: quando usar cada um

Guia prático das skills e integrações (MCPs) do Claude Code usadas no SistemaEXTREMETEAM.
Você não precisa decorar nomes: pedindo em linguagem normal, o Claude escolhe a skill certa.
As tabelas servem para saber **o que existe** e **em que momento vale pedir**.

## Skills deste repositório (`.claude/skills/`)

| Skill | Quando usar | Exemplo de pedido |
|---|---|---|
| `graphify` | Entender o código: onde fica algo, o que depende do quê. Já roda sozinha pelas regras do `CLAUDE.md`. | "onde é gerado o PIX da mensalidade?" · `/graphify` para recriar o grafo |
| `apple-design` | Só em projeto novo ou landing sem identidade própria. **Aqui não**: a Extreme Team tem identidade própria no `DESIGN.md` (preto e dourado, componentes `.et-*`). | "landing estilo Apple para outro projeto" |
| Strix (9 skills) | Pentest de verdade, com prova de exploração. Veja a seção abaixo. | "faz um pentest no staging" |

### Strix: 9 skills, 3 momentos

Todas vêm da mesma ferramenta (`usestrix/strix`, travadas em `skills-lock.json`). O Claude escolhe a certa:

1. **Antes de um lançamento grande:** "faz um pentest completo" → `penetration-testing-with-strix`,
   `web-app-penetration-testing`, `api-security-testing`, `owasp-top-10-testing`,
   `find-security-vulnerabilities-in-code` ou `application-security-testing`, conforme o alvo.
2. **Depois do relatório:** "corrige as vulnerabilidades do Strix" → `fix-security-vulnerabilities-with-strix`.
3. **Uma vez só:** "coloca o Strix no CI do GitHub" → `ci-security-scanning-with-strix`.
   `managed-pentesting-with-strix` é a mesma coisa pela nuvem paga (app.strix.ai).

Pré-requisito: Docker + chave de um LLM (`STRIX_LLM` e `LLM_API_KEY`) ou conta em app.strix.ai.
Sem isso nenhuma delas roda. Relatórios de auditoria **não** vão para o repositório (ele é público).

## Skills e comandos dos plugins (valem em todos os projetos)

| Momento | Use | Como pedir |
|---|---|---|
| Revisar a mudança antes do commit/PR | `code-review` | `/code-review` |
| Deixar o código mais simples | `simplify` | `/simplify` |
| Revisão rápida de segurança, sem atacar | `security-review`, `devsecops-flask-review` (Flask + PostgreSQL + Docker, encaixa neste projeto) | `/security-review` · "revisão DevSecOps das rotas de pagamento" |
| Feature nova grande | `feature-dev` | "implementa o check-in por QR code" |
| Commit e PR | `commit-commands` | `/commit` |
| Telas e CSS | `frontend-design` + `DESIGN.md` | "redesenha a tela de alunos" |
| Acessibilidade e textos de interface | `design:accessibility-review`, `design:ux-copy` | "audita a acessibilidade do login" |
| Gráficos e dashboards | `dataviz`, `frontend-react-motion`, `react-3d-motion` (3D, cuidado com o peso) | "dashboard de inadimplência" |
| Relatórios e documentos | `docx`, `pdf`, `xlsx`, `pptx`, `apresentacoes-pro` | "relatório de mensalidades em xlsx" |
| Estudar | `aprender-linguagens`, `professor-de-provas` | "me ensina SQL" |

Não se aplicam a este projeto: as skills `dart-*`/`flutter-*` (são do repositório `dart`),
`prisma-composer` (AgroSolo, LojaL-rio, Sistema-academia) e as `data:*` de BigQuery/Snowflake.

## MCPs (integrações)

| MCP | Para que serve aqui | Exemplo |
|---|---|---|
| **Supabase** | Banco e auth do sistema: tabelas, migrations, logs, avisos de segurança/desempenho. | "lista as tabelas do Supabase" · "roda os advisors de segurança" |
| **Render** | Deploy, logs e variáveis de ambiente (se o serviço estiver lá). | "mostra os erros do último deploy" |
| **GitHub** (via `gh api`) | PRs, CI, issues. | "o CI do meu PR passou?" |
| **Figma** | Design → código e código → design. | "implementa essa tela do Figma: <link>" |
| **Canva** | Posts e artes da academia. | "arte de promoção de matrícula" |
| **Gamma** | Apresentações. | "apresentação da Extreme Team para parceiros" |
| **Gmail / Google Drive / Docs** | Ler e-mails e arquivos da conta. | "procura o e-mail do Mercado Pago sobre o webhook" |

Com cuidado: no Supabase, `apply_migration` e `execute_sql` mexem direto no banco de produção.
Peça para o Claude mostrar o SQL antes de aplicar.

Os MCPs dos plugins `design` e `data` (Slack, Notion, Linear, Asana, Atlassian, Intercom,
Amplitude, Hex, Definite, BigQuery) não conectam nas sessões na nuvem e não são usados por este
projeto. Se você não usa essas ferramentas, desative esses plugins.

## Observações

- O hook do graphify em `.claude/settings.json` procura o `graphify` no `PATH` (e em
  `~/.local/bin`). Se não estiver instalado, como nas sessões na nuvem, o hook é ignorado em vez
  de dar erro.
- O plugin `understand-anything` faz o mesmo papel do graphify. Mantenha só um deles.
