## Perfil profissional e idiomas

- Inglês: intermediário (B1) — confirmar o nível com uma autoavaliação ou certificado antes de publicar como proficiência comprovada.
- Não declarar fluência, certificação ou experiência profissional que não tenha evidência verificável.


# Portfólio — plano de evidências verificáveis

Este documento separa o que existe no código do que precisa ser demonstrado em execução. Não use screenshots ou métricas inventadas.

## Regras para apresentar os projetos
1. Use apenas demonstrações acessíveis e funcionais; confirme URL, login, navegação e fluxos principais.
2. Grave uma demonstração curta de cada projeto, com dados fictícios e sem mostrar chaves, tokens, números pessoais, dados de clientes ou credenciais.
3. Explique decisões técnicas e limites. Um recurso no código que ainda não foi implantado deve ser descrito como “implementado no repositório / pendente de rollout”.
4. Mostre autoria com histórico de commits e descreva separadamente trabalho próprio, contribuições externas e forks.
5. Só use badge de build/teste passando depois de o workflow terminar com sucesso.

## Evidências por projeto

### TymerBook
- [ ] Corrigir a diferença de marca na demo (a aplicação ainda pode apresentar nome antigo).
- [ ] Demonstrar cadastro/login, sessão, isolamento entre duas contas/tenants e fluxo de agenda.
- [ ] Validar integração WhatsApp com conta de teste.
- [ ] Demonstrar build, Prisma validate e testes automatizados.
- [ ] Configurar variáveis privadas e rever o armazenamento legado de JWT no localStorage.

### Remote Codex
- [ ] Demonstrar acesso somente por Tailscale/HTTPS privado.
- [ ] Demonstrar autenticação, encerramento de sessão e limite de tentativas.
- [ ] Verificar que tokens do serviço não aparecem no ambiente do terminal.
- [ ] Configurar tópico ntfy privado no servidor e confirmar notificação no telefone; hoje o push é opcional e fica desligado sem secrets.
- [ ] Documentar que o terminal não é sandbox e executa com as permissões do usuário do sistema.

### Radar Licitações
- [ ] Executar unittest discover.
- [ ] Demonstrar coleta com fonte oficial PNCP, cache, deduplicação e validação.
- [ ] Mostrar como as chaves de LLM são carregadas de variáveis de ambiente, nunca de código.
- [ ] Incluir exemplo de edital real com dados públicos e link de origem.

### Prospector IA
- [ ] Executar pytest e Ruff.
- [ ] Demonstrar importação CSV, validação de URLs, bloqueio de redes privadas e exportação segura.
- [ ] Demonstrar backup e restauração com cópia de segurança.
- [ ] Confirmar que a aplicação continua ligada apenas a localhost.

### BELLAVIA
- [ ] Aplicar migração SQL em staging e verificar pedidos anonimamente (acesso negado).
- [ ] Implantar as Edge Functions revisadas e cadastrar secrets no Supabase.
- [ ] Testar PIX/boleto, webhook válido/inválido e status de pagamento com transação de teste.
- [ ] Testar upload de imagem com usuário não-admin (deve ser negado).
- [ ] Não reativar cartão até haver tokenização hospedada pelo provedor.

### Munik Beauty Hub
- [ ] Aplicar a migração de isolamento tenant em staging.
- [ ] Testar duas contas: uma não deve ler nem referenciar clientes/serviços da outra.
- [ ] Executar Vitest, ESLint e build.

### Shift-Sure
- [ ] Aplicar as duas migrações em staging.
- [ ] Testar perfis privados e view public_profiles.
- [ ] Testar candidatura sem aceitar termos (deve ser negada).
- [ ] Testar aceite simultâneo por duas sessões; somente uma deve reservar o plantão.
- [ ] Executar ESLint e build.

### SAGA Acadêmico
- [ ] Revogar as antigas chaves Gemini expostas e cadastrar uma nova chave privada na Vercel.
- [ ] Configurar service account Firebase e tokens Upstash na Vercel.
- [ ] Atribuir custom claims student/teacher a contas de teste.
- [ ] Testar IA sem token, com token inválido, sem role e acima do rate limit (deve negar).
- [ ] Testar regras no Firebase Emulator antes de implantá-las no Realtime Database.

### MUSA (contribuição externa)
- [ ] Demonstrar funcionamento offline, exportação e limpeza local.
- [ ] Explicar que o PIN é uma trava de interface, não criptografia do dispositivo.
- [ ] Manter a atribuição: software contribuído por mim; pesquisa e propriedade da ArteCeb/idealizadores.

## Projetos adicionais revisados nesta rodada

### Visual Agent C
- [ ] Demonstrar o montador de prompt offline no Android e validar histórico local.
- [ ] Explicar que não chama GPT-6 nem gera imagens automaticamente.
- [ ] Testar Service Worker com recursos locais e sem requisições externas durante a captura.
- [ ] Não apresentar o histórico local como criptografado.

### Nexus Learn
- [ ] Manter o estado “scaffold” visível até existir autenticação, API e fluxos reais.
- [ ] Declarar Prisma/backend como proposta enquanto a dependência e o serviço não forem implementados.
- [ ] Antes de beta, implementar sessões seguras, autorização por objeto e isolamento entre estudantes.
- [ ] Não inserir registros acadêmicos de teste com dados pessoais reais.

### Reddit DE Videos
- [ ] Executar unittest e testar um lote pequeno com material próprio/licenciado.
- [ ] Demonstrar que o TTS atual é gTTS e que a sincronização de legendas é por frase, não palavra.
- [ ] Registrar a licença/autorização de cada história e do vídeo de fundo.
- [ ] Não usar contadores decorativos de upvotes como métricas reais; não automatizar scraping/publicação sem autorização.

### A Rua das Casas Novas
- [ ] Executar compileall e validação estática do notebook Colab.
- [ ] Fazer render curto em ambiente com Blender/FFmpeg/Modal e inspecionar vídeo e áudio.
- [ ] Confirmar licenças de narração, vozes, música e imagens.
- [ ] Manter segredos do Modal/ElevenLabs em secret store; não commitar áudio ou credenciais.

### Parcel Shift
- [ ] Playtest com pelo menos dois clientes no Roblox Studio.
- [ ] Testar tentativas de pickup/entrega fora de alcance, repetição de portão, spam de assistência e desconexão.
- [ ] Verificar lag, mobile, gamepad e respawn.
- [ ] Documentar que pontuação é de sessão e que persistência DataStore ainda não existe.

### Motion Project
- [ ] Rodar npm ci e npm run check.
- [ ] Fazer preview curto e conferir erros de console, safe area e quadro final.
- [ ] Verificar licença dos assets/fontes usados.
- [ ] O projeto não é um serviço público de captura de URLs; o renderizador trabalha sobre a cena local.

### MUSA Site (contribuição externa)
- [ ] Manter atribuição à ArteCeb e aos idealizadores da pesquisa.
- [ ] Revisar com os responsáveis se os textos públicos de entrevistas/questionários têm consentimento e não identificam participantes.
- [ ] Não publicar respostas brutas nem dados que permitam reidentificar participantes.
- [ ] Executar o checker da CSP e confirmar os headers no domínio de produção.

### Flor Cadáver e NutriPlus
- Conteúdo de promoção de saúde com alegações não comprovadas e/ou falsa aparência de afiliação pública foi desativado no branch atual.
- [ ] Não reativar checkout ou alegações médicas até haver documentação verificável, revisão responsável e conformidade aplicável.
- [ ] Confirmar que links de pagamento/campanhas antigas foram encerrados diretamente nos provedores; remover do Git não revoga campanhas externas.

### Mizura
- O bot foi desativado porque continha credenciais expostas e um fluxo de assinatura para conteúdo adulto.
- [ ] Revogar o antigo token do Telegram e o token do provedor de pagamento.
- [ ] Não reutilizar as credenciais nem reativar o fluxo de acesso/venda.

## Estado conhecido dos pipelines (25 dez 2026)
- GitHub Actions foi configurado em vários repositórios.
- Os primeiros jobs terminaram sem executar passos (runner_id 0, zero steps). A repetição também terminou antes de iniciar; isso é um problema de alocação do runner, não uma aprovação nem um resultado de teste.
- SAGA tem deploy de produção Vercel READY no commit do workflow de segurança (d0d8df2).
- MUSA tem deploy de produção Vercel READY no commit da atualização do Service Worker (f6cc140).
- TymerBook, BELLAVIA, Munik e Shift-Sure estão ligados a projetos Vercel, mas ainda não receberam deploy inicial nesta revisão.
- Remote Codex, Radar e Prospector são locais/infraestrutura privada e não foram publicados na Vercel.
