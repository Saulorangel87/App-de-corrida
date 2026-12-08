# Fase 6 — Telas: passagem de contexto

Estado em 2026-10-25: Fases 0 a 5 aprovadas pelo dono; as telas da Fase 6 estão todas em código, passaram por auditoria de segurança (`docs/auditoria-seguranca.md`) e estão em produção; falta a revisão final do dono. Depois do MVP entraram registro rápido, resumo da semana, app instalável, lembrete do treino e as mudanças no treino (trocar o dia, "não estou 100%", pausa planejada). Quem continuar (Claude, agy ou outro agente) deve ler, nesta ordem: `AGENTS.md`, `docs/especificacao.md` (seções 9 e 10), `docs/adr/0006-acompanhamento-diario.md` e este arquivo.

## Regras que valem para toda tela
1. **Figma é só referência de estilo (decisão do dono, 2026-10-10).** Não é mais necessário desenhar nem manter o Figma em dia: as telas novas são feitas direto em código, na mesma linha visual das telas de acesso já implementadas (`apps/web/src/components/auth-*.tsx`, tokens da seção 9 da especificação). Arquivo de referência: https://www.figma.com/design/5MXW1UlDcv8avuf144pVd0 (frames: Painel `2:2`, Login `6:2`). O dono revisa o resultado rodando o app; ajustes pedidos por ele valem mais que o desenho.
2. **Mobile:** o layout mobile é definido pelo agente, na mesma identidade visual.
3. **Idiomas:** pt-BR e en. As mensagens do motor vêm em português com códigos de motivo estáveis (`decision.reasons[].code`); o front traduz pelos códigos.
4. **Requisitos:** responsiva (mobile first), WCAG AA, teclado, labels, estados de carregamento/vazio/erro. Fonte Inter; ícones `lucide-react`; sem imagens do Figma por link (salvar em `apps/web/src/assets/`).
5. **Segurança do front:** sessão por cookie (`__Host-passo_session` em produção), sem token em `localStorage`; requisições com `credentials: "include"` para `/api/v1`; CSP restritiva; nada de segredo no bundle. E-mail e senha nunca em URL. Token de e-mail vem no fragmento `#token=`.
6. **Nunca** o front calcula treino, limite ou classificação: só exibe o que a API devolve.

## Ordem sugerida das telas (fluxo do atleta)
1. Cadastro (com "tenho 18 anos ou mais" e consentimento de dados de saúde), verificação de e-mail, login (já desenhado), esqueci/redefinir senha.
2. Entrevista em 8 etapas (salva e continua depois; a etapa de triagem usa o texto oficial do PAR-Q+ de `@passo/shared`, com atribuição).
3. Resultado do perfil: nível, explicação, triagem (liberado, avaliação necessária etc.) e plano escolhido.
4. Painel (já desenhado): treino de hoje, semana, volume, próxima prova.
5. Plano completo (calendário) e detalhe do treino (estrutura, intensidade, motivo, fontes).
6. Check-in diário (< 30 s) e registro pós-treino com mapa de dor clicável.
7. Histórico e estatísticas (sono, carga semanal, dor, aderência).
8. Perfil e configurações (exportar e excluir meus dados, declarar pausa e liberação profissional, reavaliação).

## Telas de autenticação desenhadas no Figma (aguardam aprovação do dono)
Página "Telas", à direita do login. **Aprovadas pelo dono em 2026-10-10 e implementadas** (rotas `/esqueci-a-senha`, `/redefinir-senha`, `/verificar-email`, as mesmas que os e-mails da API já usam; o login passou a `/entrar` e o painel a `/painel`).

| Tela | Estado | Nó |
|---|---|---|
| Esqueci a senha | formulário | `24:26` |
| Esqueci a senha | e-mail enviado (mesma mensagem exista ou não a conta) | `24:176` |
| Redefinir senha | formulário (nova senha + confirmação) | `24:325` |
| Redefinir senha | link inválido ou expirado | `24:477` |
| Redefinir senha | senha alterada | `24:623` |
| Confirmar e-mail | confirmado | `24:767` |
| Confirmar e-mail | link inválido, com reenvio por e-mail | `24:911` |

Pendências do arquivo do Figma: **encerradas por decisão do dono** (o Figma serviu de norte; não será mais editado). O código já está sem o cartão "4,8 ★", sem "Pro" e sem números inventados (painel visual mostra só "5k → 42k"). Os cinco estados com ícone (e-mail enviado, link inválido, senha alterada, e-mail confirmado, falha de confirmação) foram conferidos em captura do código, em desktop e mobile.

## Telas já implementadas (`apps/web/src/routes/`)
| Rota | O que faz | Testes |
|---|---|---|
| `/entrar`, `/esqueci-a-senha`, `/redefinir-senha`, `/verificar-email` | acesso e recuperação de conta. Login recusado por "e-mail não confirmado" e o fim do cadastro oferecem "Reenviar e-mail de confirmação" (`components/resend-confirmation.tsx`, chama `POST /auth/resend-verification` com o e-mail só no corpo) e avisam da caixa de spam; `/verificar-email` sem link também permite reenviar | `e2e/acesso.spec.ts`, `e2e/recuperar-conta.spec.ts` |
| `/entrevista` | 8 etapas, salva cada uma (`PUT /interview/:step`), retoma de onde parou, envia (`POST /interview/submit`); triagem PAR-Q+ com o texto oficial inteiro; menor de 18 mostra aviso e exclusão da conta | `e2e/entrevista.spec.ts` |
| `/resultado` | nível e explicação, triagem (texto oficial do PAR-Q+ conforme o estado), autodeclaração de avaliação (R-TRI-05), plano atribuído | `e2e/entrevista.spec.ts` |
| `/painel` | segue o frame `2:2` do Figma, adaptado: menu lateral (desktop) ou cabeçalho (celular); saudação com semana e objetivo; cartões de resumo da semana (distância, tempo em treino, ritmo médio e sono médio, só do que o atleta registrou); treino de hoje (decisão do motor, motivo e fontes, etapa da escada); volume semanal por dia (feito x planejado); plano da semana; objetivo e progresso do plano; treinos recentes (com o ritmo de cada um); pergunta de saúde e check-in; sem perfil (404) leva à entrevista; sem plano mostra o motivo, ou o cartão "plano concluído" com o próximo objetivo; avaliação "Como foi?" a cada 2 semanas e a sugestão de reavaliar quando foi fácil (R-PLN-22) | `e2e/painel.spec.ts` |
| `/checkin` | check-in do dia (< 30 s, tudo opcional); pergunta a dor ao caminhar só quando o motor pede (`questions`); grava com `PUT /checkins/:date` e volta ao painel com o dia recalculado | `e2e/painel.spec.ts` |
| `/registro/$id` | pós-treino: fez ou não, duração, distância, esforço CR-10 (1 a 10; rótulos de R-CRG-01), mapa do corpo clicável (frente/costas, lado direito/esquerdo), por local: intensidade, tipo e perguntas de R-DOR-15, sintomas cardiopulmonares e de calor, comentário; ritmo médio do treino enquanto se digita distância e duração (só referência, `lib/pace.ts`); grava com `PUT /workouts/:id/log` e mostra a decisão do dia seguinte | `e2e/registro.spec.ts` |
| `/configuracoes` | perfil (foto reduzida no aparelho e enviada como JPEG, nome editável, troca de e-mail com senha e link no endereço novo), idioma, aparelhos conectados (encerrar sessão), triagem e reavaliação, pausa por dor/lesão/doença e registro da liberação profissional (R-PRG-09), refazer a entrevista, baixar meus dados (JSON) e excluir a conta com senha | `e2e/configuracoes.spec.ts` |
| `/historico` | resumo do período (treinos feitos, minutos, ritmo médio, sono médio), colunas de treinos feitos e de carga semanal (sRPE × minutos, com o ritmo da semana na tabela), sono por dia, dor registrada (sem o registro "geral"); período de 4, 8 ou 12 semanas; leitura por coluna e tabela equivalente | `e2e/historico.spec.ts` |
| `/treino/$id` | detalhe do treino agendado: escada da sessão, razão, aquecimento/principal/volta à calma, intensidade, parâmetros do nível do atleta, frequência, limites, progressão/regressão, evidência (com valores provisórios [P] à parte) e fontes com link do DOI; decisão do dia só para hoje | `e2e/treino.spec.ts` |
| `/painel` e `/configuracoes` (pergunta de saúde) | "Mudou algo na sua saúde?" (R-TRI-11): aparece no painel só quando o servidor manda (`screening.healthCheckDue`, a cada 7 dias) e fica sempre em Configurações enquanto houver liberação; "não" grava a data e adia 7 dias, "sim" pede confirmação, expira a triagem e leva ao resultado para refazer o PAR-Q+ | `e2e/saude.spec.ts` |
| `/confirmar-novo-email` | abre o link enviado ao endereço novo (`#token=`), confirma uma vez (`POST /auth/email-change/confirm`), mostra o resultado e leva ao login; link inválido ou expirado mostra o aviso | `e2e/configuracoes.spec.ts` |
| `/privacidade`, `/termos` | Política de Privacidade e Termos de Uso, públicos (sem login e sem chamar a API): índice, data e versão, link para o outro documento; no idioma da tela (português ou inglês), com aviso de que vale o português; os aceites do cadastro ligam aos dois (outra aba) | `e2e/legal.spec.ts` |
| `/painel` (registro rápido e resumo) | o círculo de cada treino da semana registra "fiz" ou "não fiz" com a pergunta de dor (`components/quick-log.tsx`); o painel conta os treinos sem registro (os da pausa planejada não contam); nos 3 primeiros dias da semana, "Como foi a semana N" (`components/week-summary.tsx`) | `e2e/registro-rapido.spec.ts`, `e2e/resumo-semana.spec.ts` |
| `/painel` (não estou 100%) | botão no cartão do treino de hoje, só com treino a fazer e dia ainda sem redução (`components/lighter-day.tsx`); pede ou desfaz o dia mais leve (R-PRG-13) | `e2e/pausa-e-dia-leve.spec.ts` |
| `/treino/$id` (trocar o dia) | "Trocar o dia" com os dias que a API oferece (`moveTo`); recusa traduzida pelo motivo (`components/move-workout.tsx`) | `e2e/treino.spec.ts` |
| `/plano#pausa` e aviso no painel | pausa planejada: datas de início e de volta, prévia da volta pela tabela de R-PRG-08, mudar ou cancelar; treinos dos dias da pausa marcados como pausa (`components/planned-pause.tsx`) | `e2e/pausa-e-dia-leve.spec.ts` |
| `/configuracoes` (lembrete e instalação) | lembrete do treino por notificação, por aparelho e com horário (`components/reminder.tsx`); "Instalar no celular" e aviso sem internet (`components/install-app.tsx`, `public/sw.js`) | `e2e/configuracoes.spec.ts`, `e2e/pwa.spec.ts` |
| `/plano` | plano completo: resumo (semana atual, treinos feitos até hoje, término), semana a semana; semana atual aberta, passadas recolhidas com o que foi feito, futuras só com o contorno do modelo (fase, recuperação, polimento, prova, etapa da escada) marcadas como previsão e sem treinos inventados; cada treino leva a `/treino/$id`; atalho no painel e no cabeçalho | `e2e/plano.spec.ts` |

O mapa do corpo usa os ids de `BODY_REGIONS` (`packages/shared/src/body-map.ts`); o servidor marca `highRiskBoneSite` pela região (R-DOR-03), não confia no cliente. Datas: o cliente sempre manda a data local do atleta (`localToday()`); pausa e liberação usam esse calendário, o servidor aceita hoje ±1 dia (fuso). Padrões para as próximas telas: moldura `FlowLayout` (cabeçalho com idioma e sair); campos de escolha em `components/choice.tsx`; formulário por etapa com `stepResolver` (valida com o esquema compartilhado e mapeia o erro para o campo; o texto vem do i18n); `useRequireUser()` redireciona sem sessão; nada de `style=""` inline (a CSP bloqueia).

Pendências conhecidas desta parte: o texto do PAR-Q+ fica só em português (é a tradução oficial; no app em inglês há um aviso). A mensagem do motor, o treino e os documentos legais saem no idioma da tela (cabeçalho `Accept-Language`).

## Contrato da API (prefixo `/api/v1`, tudo com sessão; erros `{error:{code,message,details?}}`)
| Rota | Uso |
|---|---|
| `POST /auth/register`, `/auth/verify-email`, `/auth/login`, `/auth/logout`, `/auth/forgot-password`, `/auth/reset-password`, `GET /auth/me`, `DELETE /auth/account` | conta (ver `packages/shared/src/auth.ts`) |
| `GET /interview`, `PUT /interview/:step`, `POST /interview/submit` | entrevista (`packages/shared/src/interview.ts`; `GET` inclui `parq` com o texto) |
| `GET /profile`, `POST /profile/screening/evaluation`, `POST /profile/screening/professional-consulted` | perfil e triagem |
| `GET /day/:date` | sessões do dia (com `paused`), `decision`, `checkin`, `questions`, `lighterRequested` e `plannedPause` |
| `GET /plan/week/:date` | semana do plano que contém a data |
| `PUT /checkins/:date` | check-in (substitui); devolve o dia recalculado |
| `POST /pain/:date` | dor ou sintoma avulso |
| `PUT /workouts/:id/log` | pós-treino; devolve `day` e `nextDay` (decisão do dia seguinte) |
| `PUT /profile/pause`, `POST /profile/professional-clearance` | pausa e liberação profissional |
| `GET /history?days=7..180` | sono, dor, carga semanal, aderência e, por semana, `paceKm` e `paceMinutes` (km e minutos dos treinos com distância e duração; o ritmo é minutos ÷ km) |
| `POST /profile/screening/health-change` | corpo `{ changed, date }`; sim → triagem `EXPIRADO` (`saude_mudou`), o dia do motor trava e o atleta refaz a entrevista; não → só registra a resposta |
| `GET /plan/overview/:date` | plano inteiro: `plan` (modelo, objetivo, nível, datas), `currentWeek` e `weeks[]` (`state` past/current/upcoming, `projected`, `sessions`); semanas futuras vêm sem sessões porque dependem do que o atleta fizer; na escada, etapa repetida desloca a previsão |
| `GET /workouts/:id?today=` | detalhe do treino agendado do próprio atleta: sessão, registro (com `logPain`), recorte do catálogo (razão, intensidade, blocos, nível, limites, evidência), referências e `moveTo` (dias para onde o treino pode ir); de outro atleta: 404 |
| `PUT /workouts/:id/date` | trocar o dia: corpo `{ date, today }`; regra quebrada dá `409 MOVE_NOT_ALLOWED` com `details.reason` |
| `PUT /day/:date/lighter` | "não estou 100%": corpo `{ on }`; devolve o dia recalculado (`lighterRequested`) |
| `GET /plan/pause?today=`, `PUT /plan/pause`, `DELETE /plan/pause` | pausa planejada: `{ pause, returnBand }`; corpo `{ startDate, endDate, today }` (uma aberta por vez, até o fim do plano) e `{ today }` para cancelar ou encerrar |
| `GET /push/config`, `GET /push/subscriptions`, `PUT /push/subscription`, `DELETE /push/subscription` | lembrete do treino (Web Push): chave pública, aparelhos do atleta, ligar ou mudar o horário, desligar (endereço sempre no corpo) |
| `GET /account/export` | exportação LGPD (JSON, inclui a foto em base64) |
| `PATCH /auth/profile` | nome do perfil |
| `POST /auth/email-change` | pede a troca de e-mail (senha atual; link no endereço novo; resposta igual exista ou não conta) |
| `POST /auth/email-change/confirm` | confirma pelo link (sem sessão); troca o e-mail e encerra as sessões |
| `PUT /profile/photo`, `GET /profile/photo`, `DELETE /profile/photo` | foto de perfil: corpo `image/jpeg` de até 60 KB, só do dono |
| `GET /plan/review/:date`, `PUT /plan/review/:date` | avaliação do bloco de 2 semanas: `{ due, calendarWeek, felt, advanceSuggested }`; corpo `{ felt: facil|no_ponto|puxado|nao_consegui }` |

`:date` é a data **local** do atleta (`AAAA-MM-DD`); o servidor só aceita hoje ±1 dia. Esquemas de entrada: `packages/shared/src/{auth,interview,training}.ts` (Zod, reutilizáveis no front).
Erros a tratar com tela própria: `409 INTERVIEW_REQUIRED`, `400 UNDERAGE` (`details.canDeleteAccount`), `429 RATE_LIMITED`, `401`.

## Estado do front
`apps/web` está completo para o atleta: React 19, Vite 6, TanStack Router (rotas por arquivo) e Query, React Hook Form com os esquemas Zod de `@passo/shared`, i18next (pt-BR e en), Tailwind 4 (ADR 0007). Moldura das telas logadas em `components/flow-layout.tsx` (menu lateral no desktop, menu hambúrguer no celular). Testes de interface: `pnpm --filter @passo/web e2e`; conferência geral: `pnpm check`. **Movimento (2026-10-17):** esqueletos de carregamento (`components/skeletons.tsx`, mínimo de 300 ms por `lib/use-min-duration.ts`), cartões do painel em sequência, barras do volume que crescem, entrevista que desliza entre etapas, menu do celular que desce e troca de página com View Transitions; tudo em CSS (`index.css`), sem biblioteca, e parado para quem pede menos movimento. Testes em `e2e/movimento.spec.ts`; os demais testes rodam com `reducedMotion: "reduce"`.

## Deploy (estado em 2026-10-25)
Feito, com OK do dono:
- Dockerfile da API (multi-stage, usuário não root, arm64) e serviço no `docker-compose.yml` da VPS.
- Migrações 0008 a 0013 e seed aplicados no banco de produção (backup criptografado antes).
- Chave do Resend no `.env` da VPS; domínio de envio verificado pelo dono.
- Rota `letsgorun-api.devsaulo.com.br` no túnel Cloudflare; API no ar e saudável; nenhuma porta pública nova.
- Front no Cloudflare Pages com domínio `letsgorun.devsaulo.com.br` e SSL ativo; `letsgorun` e `letsgorun-api` excluídos da regra de cabeçalhos da zona; cabeçalhos, recarga de rotas, CORS e login genérico conferidos pela internet.

- **Atualização de 2026-10-17 (OK do dono):** API refeita na VPS com o ritmo no histórico e as dependências novas (PRs #13 e #14, tsup 9). Sem migração nova. Backup antes, imagem anterior em `app-de-corrida-api:previous`, `/health` 200 e rota nova sem sessão 401. Detalhes e como voltar atrás em `ops/README.md`.
- **Atualização de 2026-10-24 (OK do dono):** registro rápido, força e mobilidade sem tempo e km, resumo da semana, app instalável, lembrete do treino (migração 0014, chaves VAPID no `.env` da VPS) e mensagens de erro mais claras. Backup `passo_20261025T003019Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front publicado pela branch `producao`.
- **Atualização de 2026-10-25 (OK do dono):** trocar o dia do treino, "não estou 100%" e pausa planejada (migração 0015, Privacidade `2026-10-25`). Backup `passo_20261025T145926Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.
- **Atualização de 2026-11-08 (OK do dono):** só dependências (PRs #19 a #22, com `postgres` 4). Sem migração. Backup `passo_20261108T112202Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.
- **Atualização de 2026-11-08 (tarde, OK do dono):** e-mail único de incentivo para quem não montou o plano em 3 dias (migração 0017, Privacidade `2026-11-08`, página `/sem-lembrete`). Backup `passo_20261108T120247Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.
- **Atualização de 2026-11-16 (OK do dono):** só dependências (PRs #24, #26, #27 e #28; web-push 4 com `import * as`). Sem migração. Backup `passo_20261116T222618Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.
- **Atualização de 2026-11-22 (OK do dono):** só dependências (PR #29, grupo npm minor/patch com 13 pacotes: hono 4.13.19, @hono/node-server 2.1.9, resend 6.39.0, eslint 10.15, vitest 5.1.1 e outros). Sem migração. Backup `passo_20261122T150746Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.
- **Atualização de 2026-12-08 (OK do dono):** só dependências (PRs #31, #33 e #34: override do cross-spawn, hono 4.13.23, @hono/node-server 2.1.11, postgres 4.2.0, resend 6.41.0, vite 8.4.1 e outros). Sem migração. Backup `passo_20261208T165249Z.dump`, imagem anterior em `app-de-corrida-api:previous`; front pela branch `producao`.

Falta:
- ~~Primeiro envio real de e-mail~~: confirmado pelo dono em 2026-10-11.
- ~~Teste de restauração depois das novas tabelas~~: feito em 2026-10-12 (data em `ops/README.md`).
- Resto da lista de verificação em `docs/auditoria-seguranca.md`, seção 4.

## Pendências do dono
- Confirmar (ou manter os padrões) dos itens dos ADRs 0004, 0005 e 0006.
- Avisar a PAR-Q+ Collaboration (R-TRI-14, não bloqueia).
- Revisar os textos `razao` do catálogo no seed.
- Reler os textos novos de 2026-10-24 e 2026-10-25, já no ar: registro rápido (`quickLog.*`), resumo da semana (`weekSummary.*`), instalar no celular (`install.*`), lembrete (`reminder.*`), aviso de registro não salvo (`log.notSaved`), trocar o dia (`move.*`), não estou 100% (`lighter.*`), pausa planejada (`pause.*`) e a Política de Privacidade `2026-10-25`.
- Aprovar a redação dos textos novos do ritmo (2026-10-17): "Ritmo médio", "Ritmo (min/km)" e "Ritmo médio deste treino: … por km. É só uma referência: não é meta." (em inglês, "Average pace", "Pace (min/km)" e "Average pace for this workout: … per km. It is only a reference, not a target."). Já estão no ar; ajustar se preferir outra redação.

## Dicas de ambiente (Windows)
- Parar o ambiente local: fechar a API (porta 3000) e o Vite (5173) e rodar `docker stop passo-test-db`. Se uma porta continuar aberta, sobrou um processo filho do Node.
- Vitest 5 falha ao iniciar (`#module-evaluator is not defined`) quando o projeto é instalado em pastas muito fundas, como um worktree dentro da pasta temporária; na pasta do projeto roda normalmente.
- Testes da API: subir o Postgres de teste do `AGENTS.md` e exportar `TEST_DATABASE_URL`; `pnpm verify` roda lint, tipos, testes e build.
- No terminal do Windows, heredocs com muitas aspas quebram: crie arquivos com a ferramenta de escrita e use `python -I` para edições em lote.
- Migração nova: editar `packages/db/src/schema.ts` e `pnpm --filter @passo/db db:generate`; SQL manual com `--custom` (RLS e permissões de tabela nova vão numa migração própria, como a 0009).
