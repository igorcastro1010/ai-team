# V0.9 — Fábrica de Conteúdo

Branch `codex/ai-team/v09-content-factory`, base V0.8.1 `c22b22e` (PR #14). A interface integrada do PR #15 permanece preservada em branch separada; sem merge.

Plano: produção persistente por projeto e chave idempotente; worker de vídeo existente avança CEO, PESQUISADOR, DESIGNER, DEV, QA e CEO por checkpoints curtos. LangGraph despacha etapas determinísticas locais, sem inferência. Aprovação por digest antecede a criação/autorização do VideoJob existente. QA verifica o MP4 real antes da entrega. Cancelamento revoga leases; falhas retomáveis exigem ação explícita. UI automática principal, editor anterior em modo avançado. Corrigir fade que deixa a prévia preta no instante zero.

Testes direcionados por entrega; suíte completa no CI, commits explícitos e PR empilhado na V0.8.1. Nenhum deploy, merge, publicação ou inferência externa. Logo FORTALAKA ainda não fornecida nesta solicitação: não procurar em outros projetos nem fabricar uma logo; preparar o fluxo e registrar essa pendência na homologação do exemplo.

## Estado de retomada

Implementados: tabela privada, LangGraph por etapa com checkpoints SQL, validação de requisitos e roteiro local persistido, mídias isoladas, revisão/CAS, aprovação por digest, fila FFmpeg, QA real, recuperação limitada, cancelamento e projeção no escritório. `/videos` oferece modo automático principal e avançado preservado; prévia pausada corrigida. Versão 0.9.0.

Commits enviados até aqui: `35fec1c`, `1dd2095`, `9f6bc84`, `ccf1f08`, `5622fd5`, `e887496`. Documentação em `docs/v09-content-factory.md`. Localmente: 33 testes Python direcionados passaram; oito testes do módulo da fábrica revalidados após persistir planos concretos. Playwright: fluxo real com escritório, imagem decodificada/prévia visível, revisão, recarga, aprovação e MP4, mais privacidade/CSRF passaram; dois testes avançados anteriores passaram. Lint, typecheck e build passaram; conferir novamente o HEAD no CI antes de concluir.

## Retomada de 07/11 às 08:49

PR empilhado aberto: https://github.com/igorcastro1010/ai-team/pull/16. Mais dois commits enviados: `0d02c80` (documentação) e `dde27c4` (QA rejeita NaN/Inf; 11 testes atuais da fábrica aprovados). API e worker de vídeo locais carregados na V0.9, sem iniciar inferência.

CI de `dde27c4`: Python 569 aprovados/33 ignorados; PostgreSQL, Docker/runtime e Windows aprovados. Quality falhou em quatro larguras do mesmo teste E2E: pressupunha Pesquisador sem histórico, embora o teste da fábrica tivesse persistido uma produção local. Corrigido para comparar a interface com o estado autenticado da API, mantendo a verificação Hermes quando aplicável. Regressão reproduzida no CI; após correção, os oito cenários fábrica+escritório passaram juntos no Windows, incluindo MP4 real, acessibilidade e checkpoints. Typecheck aprovado. Logs em `.data/v09-office-regression.log` e `.data/v09-ci-failure.log`, fora do Git.

Próximos passos: enviar esta correção validada e conferir CI completo do novo HEAD antes de marcar o PR pronto. Não iniciar inferência ou fazer merge/deploy. Logo real FORTALAKA e ARM64 físico continuam pendentes; fixture técnica não é a logo do usuário. Ao terminar, desativar a retomada de 08:49 e informar pendências reais.
