# Requisitos — App Organizador (resumo)

> Resumo fiel do documento completo: [requisitos-app-organizador-v2.docx](requisitos-app-organizador-v2.docx) (versão 2.0, 17/12/2026). Em caso de dúvida, o documento completo manda. As telas estão em [telas/](telas/README.md).

## Visão

Organizador completo de estudos, rotina, tarefas, planejamento de estudos e projetos. Resolve a dor de se perder sem mapa e só assistir aulas: o app mostra o plano, o dia, o próximo passo e o progresso — e registra tudo com o mínimo de esforço. O MVP (Sprints 1–6, 56 telas) é para o autor usar todos os dias; v1 (Sprints 7–9) é a versão compartilhável; v2 (Sprint 10) traz os diferenciais.

## Escopo por sprint

| Sprint | Tema | Fase | Telas | Entrega |
|---|---|---|---|---|
| 1 | Conta e Hoje | **MVP** | 12 | Boas-vindas, login/cadastro, onboarding, tela Hoje com meta e blocos, sessão manual |
| 2 | Timer e sessões | **MVP** | 6 | Timer de foco completo com registro automático de sessão |
| 3 | Plano de estudos / Mapa | **MVP** | 8 | Trilha com fases, tópicos, assistir→praticar→entregar, já sei isso, anotações |
| 4 | Diário e Histórico | **MVP** | 10 | Diário de bordo e histórico com streak, meta semanal e gráfico |
| 5 | Tarefas e Caixa de entrada | **MVP** | 11 | Tarefas por área/prioridade/prazo, caixa de entrada rápida e próximo passo |
| 6 | Projetos e Configurações básicas | **MVP** | 9 | Projetos por fase com links e configurações de meta/fuso — fecha o MVP |
| 7 | Hábitos e Calendário | v1 | 9 | Hábitos com streak e calendário semanal em blocos |
| 8 | Kanban e Metas | v1 | 9 | Quadro Kanban por projeto e metas com prazo |
| 9 | Conta avançada e compartilhamento | v1 | 14 | Recuperar senha, perfil, LGPD, exportar/excluir, tema, página pública e convites |
| 10 | Diferenciais | v2 | 10 | Revisão espaçada, relatório/planejamento da semana, gamificação e lembretes |
| 11 | Estados do sistema | geral | 6 | Carregamento, erros, offline, sessão expirada e feedback em todas as telas |

## Requisitos funcionais (62)

| ID | Requisito | Critério de aceite | Fase |
|---|---|---|---|
| RF01 | Cadastrar usuário com nome, e-mail e senha. | Cadastro válido cria a conta, inicia sessão e leva ao onboarding; e-mail duplicado mostra erro claro. | MVP |
| RF02 | Entrar e sair da conta (login/logout). | Credenciais corretas abrem a tela Hoje; incorretas mostram erro sem revelar qual campo falhou. | MVP |
| RF03 | Manter a sessão ativa com segurança e expirar após período de inatividade definido. | Usuário não precisa logar a cada abertura; sessão expirada pede login sem perder dados. | MVP |
| RF04 | Recuperar senha por e-mail com link temporário. | Link expira em no máximo 1 hora e só pode ser usado uma vez. | v1 |
| RF05 | Editar nome e trocar senha informando a senha atual. | Alteração só é salva com senha atual correta. | v1 |
| RF06 | Excluir a conta e todos os dados associados. | Exclusão pede confirmação explícita e remove os dados de forma irreversível. | v1 |
| RF07 | Exibir a meta diária de estudo (padrão 2 horas) e quanto já foi cumprido hoje. | Barra de progresso e tempo restante atualizam após cada sessão registrada. | MVP |
| RF08 | Exibir os blocos do dia: 20 min de revisão codando, 50 min de aula, 40 min de prática sem copiar e 10 min de registro. | Blocos somam a meta padrão de 2h e podem ser marcados como concluídos. | MVP |
| RF09 | Permitir ajustar a meta diária e a duração dos blocos nas configurações. | Nova meta vale a partir do dia seguinte, sem reescrever o histórico. | MVP |
| RF10 | Mostrar o próximo tópico sugerido a partir do Mapa. | Sugestão é o primeiro tópico incompleto da fase atual. | MVP |
| RF11 | Permitir registrar uma sessão manualmente (duração e tipo), sem usar o timer. | Sessão manual entra no total do dia e do Histórico. | MVP |
| RF12 | Exibir mensagem de conclusão ao atingir a meta do dia. | Mensagem aparece uma vez por dia, sem bloquear o uso. | MVP |
| RF13 | Iniciar, pausar, retomar e encerrar um timer de foco ligado a um bloco ou tópico. | Tempo decorrido é exibido em minutos e segundos e sobrevive à troca de tela dentro do app. | MVP |
| RF14 | Oferecer durações rápidas (ex.: 25, 40 e 50 minutos) e duração personalizada. | Ao terminar, o app avisa com som/vibração quando permitido pelo navegador. | MVP |
| RF15 | Ao encerrar, registrar automaticamente a sessão de estudo com data, duração e tópico. | Sessão aparece no total do dia e no Histórico sem ação extra do usuário. | MVP |
| RF16 | Permitir descartar uma sessão encerrada por engano, com confirmação. | Sessão descartada sai de todos os totais e gráficos. | MVP |
| RF17 | Exibir as fases da trilha em ordem, com percentual de progresso de cada uma. | Percentual reflete tópicos concluídos e atualiza ao marcar itens. | MVP |
| RF18 | Listar os tópicos de cada fase com estado (não iniciado, em andamento, concluído). | Fase atual é destacada; fases futuras ficam visíveis, sem bloqueio rígido. | MVP |
| RF19 | Marcar, por tópico, as etapas assistir, praticar e entregar. | Tópico só é concluído com as três etapas marcadas (ou pelo atalho do RF20). | MVP |
| RF20 | Atalho “já sei isso” para concluir um tópico conhecido e acelerar a trilha. | Tópico é marcado como concluído com registro de que foi pelo atalho. | MVP |
| RF21 | Desmarcar etapas e reabrir tópicos concluídos. | Progresso da fase e da trilha recalcula imediatamente. | MVP |
| RF22 | Criar trilhas personalizadas e tópicos próprios. | Usuário monta a própria trilha sem alterar a padrão dos outros. | Futuro |
| RF23 | Compartilhar uma trilha com amigos por link. | Quem recebe pode copiar a trilha para a própria conta. | Futuro |
| RF24 | Criar um registro por dia com três campos: o que estudei hoje, o que travou e próximo passo. | Registro salva com a data do dia e pode ser editado no mesmo dia. | MVP |
| RF25 | Listar registros anteriores em ordem cronológica inversa e abrir cada um. | Busca por palavra-chave encontra registros antigos. | MVP |
| RF26 | Sugerir o campo “próximo passo” de ontem na tela Hoje. | Usuário vê onde parou antes de começar a sessão. | MVP |
| RF27 | Editar e excluir registros de dias anteriores. | Exclusão pede confirmação; edição mantém a data original. | v1 |
| RF28 | Exibir a sequência atual de dias estudados (streak) e o recorde. | Streak segue as regras da seção 6 e atualiza ao registrar sessão. | MVP |
| RF29 | Exibir meta semanal e horas estudadas na semana atual. | Semana começa na segunda-feira, no fuso do usuário. | MVP |
| RF30 | Gráfico de barras com minutos estudados nos últimos 7 dias. | Dias sem estudo aparecem zerados, sem sumir do gráfico. | MVP |
| RF31 | Listar sessões recentes com data, duração e tópico. | Lista paginada ou com rolagem, da mais recente para a mais antiga. | MVP |
| RF32 | Totais acumulados: horas totais, dias estudados e tópicos concluídos. | Totais batem com a soma das sessões e conclusões registradas. | v1 |
| RF33 | Listar marcos de projeto por fase da trilha, com status (ideia, em andamento, concluído). | Cada fase tem pelo menos um marco sugerido; status é editável. | MVP |
| RF34 | Cadastrar projeto próprio com título, descrição e fase associada. | Projeto aparece na fase escolhida e na lista geral. | MVP |
| RF35 | Adicionar links de deploy e de repositório GitHub a cada projeto. | Links abrem em nova aba e são validados como URL. | MVP |
| RF36 | Editar e excluir projetos. | Exclusão pede confirmação e não afeta o progresso da trilha. | MVP |
| RF37 | Configurar meta diária, meta semanal, durações dos blocos e fuso horário. | Alterações refletem nas telas Hoje e Histórico. | MVP |
| RF38 | Tema claro/escuro com preferência salva. | Tema escolhido persiste entre sessões e dispositivos. | v1 |
| RF39 | Exportar os próprios dados (sessões, diário, progresso, projetos, tarefas, caixa de entrada, hábitos, compromissos, metas e revisões) em arquivo legível (JSON ou CSV). | Arquivo contém todos os dados do usuário, sem dados de terceiros. | v1 |
| RF40 | Página pública de apresentação com link para cadastro. | Visitante entende a proposta sem precisar de conta. | v1 |
| RF41 | Lembretes de estudo em horário configurável. | Lembrete só é enviado com permissão do usuário. | v2 |
| RF42 | Ranking de constância entre amigos que aceitaram participar. | Participação é opcional e pode ser desativada a qualquer momento. | Futuro |
| RF43 | Criar, editar, concluir e excluir tarefas com título, área (Estudo, Faculdade, Trabalho, Pessoal), prioridade e prazo opcional. | Tarefa concluída sai da lista ativa, pode ser desfeita pelo toast e exclusão pede confirmação. | MVP |
| RF44 | Listar e filtrar tarefas por área, prioridade e prazo, destacando as de hoje e as atrasadas. | Filtro por área mostra só as tarefas daquela área; atrasadas ficam visíveis sem sumir. | MVP |
| RF45 | Caixa de entrada rápida: anotar um item em segundos, só com texto, e organizar depois (virar tarefa, compromisso ou descartar). | Item anotado aparece na caixa até ser organizado; organizar cria a tarefa/compromisso e remove o item da caixa. | MVP |
| RF46 | Botão “só o próximo passo” na tela Hoje, sugerindo uma única ação a partir do próximo tópico do plano, tarefa prioritária de hoje e próximo passo do diário. | Sempre há uma sugestão acionável quando existe pendência; concluir a ação sugere a seguinte. | MVP |
| RF47 | Tela Hoje ampliada: tarefas do dia, bloco de estudo, hábitos do dia (v1), próximo compromisso (v1) e progresso da meta em uma tela. | Ao abrir, o usuário vê o dia inteiro sem navegar; itens concluídos refletem na hora. | MVP |
| RF48 | Repetição de tarefas (diária, semanal ou dias da semana) para rotinas recorrentes. | Ao concluir uma ocorrência, a próxima é criada na data certa sem duplicar. | MVP |
| RF49 | Criar hábitos com meta diária (quantidade ou sim/não), dias da semana e registro rápido de progresso. | Registrar progresso leva no máximo dois toques a partir da tela Hoje/Hábitos. | v1 |
| RF50 | Streak por hábito e histórico de cumprimento, seguindo a lógica de dia cumprido da RN13. | Sequência e recorde atualizam ao registrar; dia sem registro quebra a sequência sem apagar o histórico. | v1 |
| RF51 | Calendário semanal em blocos de horário (trabalho, faculdade, estudo, descanso e compromissos próprios). | Semana exibida de segunda a domingo no fuso do usuário, sem rolagem horizontal no celular. | v1 |
| RF52 | Criar, editar e excluir compromissos com início, fim e repetição opcional, alertando conflito de horário. | Compromisso sobreposto mostra aviso de conflito e só salva com confirmação do usuário. | v1 |
| RF53 | Quadro Kanban por projeto com colunas A fazer, Fazendo e Feito, e cartões criáveis, editáveis e movíveis entre colunas. | Mover um cartão atualiza o quadro e o progresso do projeto imediatamente. | v1 |
| RF54 | Cartão com título, descrição, prazo e prioridade, ligado ao projeto. | Cartão vencido é destacado; concluir move para Feito mantendo o histórico. | v1 |
| RF55 | Metas com prazo (ex.: terminar um módulo até uma data) e barra de progresso ligada a tópicos, tarefas ou valor manual. | Progresso recalcula ao concluir itens ligados; meta atrasada gera alerta visual. | v1 |
| RF56 | Alerta de meta atingida e de meta atrasada, sem bloquear o uso. | Mensagem aparece uma vez por evento e pode ser dispensada. | v1 |
| RF57 | Revisão espaçada: gerar revisões do que foi estudado há 1, 3 e 7 dias, a partir de tópicos concluídos e registros do diário. | Tela de revisão do dia lista só o que vence hoje; nada vencendo mostra estado vazio orientando. | v2 |
| RF58 | Cartões de revisão frente/resposta, com avaliação simples (lembrei / não lembrei) que reagenda a próxima revisão. | “Não lembrei” traz a revisão de volta mais cedo; “lembrei” avança o intervalo. | v2 |
| RF59 | Relatório da semana: horas estudadas, tarefas e hábitos cumpridos, streak e onde mais travou (do diário). | Relatório fecha no domingo à noite e pode ser consultado depois. | v2 |
| RF60 | Planejar a próxima semana a partir do relatório: ajustar meta, blocos e prioridades. | Ajustes valem para a semana seguinte sem reescrever o histórico. | v2 |
| RF61 | Gamificação leve: XP por sessão de estudo, tarefa e hábito cumpridos, com níveis. | XP vem só de ações reais registradas; nenhuma ação pode ser farmada repetindo cliques. | v2 |
| RF62 | Conquistas desbloqueáveis (ex.: 7 dias de streak, primeira fase concluída) com aviso único. | Conquista desbloqueada fica registrada e não repete o aviso. | v2 |

## Requisitos não funcionais (26)

| ID | Requisito | Critério de aceite | Fase |
|---|---|---|---|
| RNF01 | Tela principal (Hoje) carrega e fica utilizável em até 3 segundos em conexão móvel comum (4G). | Medição em aparelho intermediário, sem cache, dentro do limite. | MVP |
| RNF02 | Ações comuns (marcar etapa, salvar diário, encerrar timer) respondem em até 1 segundo, com retorno visual imediato. | Usuário percebe a ação como instantânea; falhas mostram mensagem e permitem tentar de novo. | MVP |
| RNF03 | Disponibilidade alvo de 99% ao mês na v1, compatível com hospedagem de baixo custo. | Indisponibilidades são comunicadas e não causam perda de dados. | v1 |
| RNF04 | Timer continua correto ao trocar de aba ou bloquear a tela do celular. | Ao voltar, o tempo exibido corresponde ao tempo real decorrido. | MVP |
| RNF05 | Interface mobile-first: projetada primeiro para telas a partir de 360 px de largura e adaptada para tablet e desktop. | Nenhuma tela exige rolagem horizontal no celular. | MVP |
| RNF06 | Navegação principal com no máximo 5 destinos (Hoje, Plano, Tarefas, Diário, Mais), alcançável com o polegar. | Usuário troca de tela com um toque, sem menus escondidos. | MVP |
| RNF07 | Acessibilidade nível WCAG 2.2 AA nos fluxos principais: contraste mínimo de 4,5:1, foco visível, textos alternativos e alvos de toque de pelo menos 44 px. | Verificação com leitor de tela e navegação por teclado nos fluxos principais. | v1 |
| RNF08 | Textos em pt-BR, curtos e diretos, com mensagens de erro que dizem o que fazer. | Nenhuma mensagem de erro expõe termos técnicos internos. | MVP |
| RNF09 | Estados vazios orientam o primeiro uso (ex.: nenhum registro de diário ainda). | Tela vazia explica o próximo passo em vez de mostrar apenas espaço em branco. | MVP |
| RNF10 | Senhas armazenadas apenas com hash forte e salt (bcrypt ou argon2), nunca em texto puro. | Inspeção do banco não revela nenhuma senha legível. | MVP |
| RNF11 | Autenticação por token JWT de curta duração com renovação segura, ou sessão equivalente com cookies httpOnly. | Token não fica acessível a scripts da página quando usado cookie httpOnly. | MVP |
| RNF12 | Todo o tráfego sob HTTPS, com redirecionamento de HTTP para HTTPS. | Nenhuma página ou chamada de API responde sem criptografia. | MVP |
| RNF13 | Proteção contra XSS (escape de conteúdo do usuário), CSRF (quando usar cookies) e injeção de SQL (consultas parametrizadas/ORM). | Testes básicos de injeção não executam código nem alteram dados de terceiros. | MVP |
| RNF14 | Cada usuário acessa somente os próprios dados, verificado no servidor em toda requisição. | Trocar IDs na requisição não expõe dados de outra conta. | MVP |
| RNF15 | Limite de tentativas de login e mensagens genéricas de erro de credencial. | Tentativas repetidas são bloqueadas temporariamente. | v1 |
| RNF16 | Coletar apenas dados necessários ao funcionamento e informar a finalidade no cadastro. | Texto de privacidade curto e acessível antes da criação da conta. | v1 |
| RNF17 | Consentimento explícito para usos opcionais (lembretes, ranking entre amigos). | Nenhum uso opcional é ativado sem ação do usuário. | Futuro |
| RNF18 | Exportação completa dos dados do usuário em formato legível (ver RF39). | Exportação entregue em até 1 minuto para contas comuns. | v1 |
| RNF19 | Exclusão definitiva da conta e dos dados, com confirmação (ver RF06). | Após excluir, login deixa de funcionar e dados não são recuperáveis. | v1 |
| RNF20 | Nenhum dado de estudo é vendido ou compartilhado com terceiros para publicidade. | Política de privacidade declara isso de forma explícita. | v1 |
| RNF21 | Arquitetura preparada para crescer de dezenas para milhares de usuários sem reescrita, com banco relacional e API sem estado. | Novos usuários não exigem mudança estrutural. | v1 |
| RNF22 | Código organizado em camadas (interface, API, banco), com nomes claros e README de instalação. | Outra pessoa consegue rodar o projeto seguindo o README. | MVP |
| RNF23 | Versionamento com Git/GitHub, commits pequenos e descritivos. | Histórico permite entender a evolução e reverter erros. | MVP |
| RNF24 | Compatível com as versões atuais de Chrome, Safari, Firefox e Edge, em Android, iOS e desktop. | Fluxos principais testados nesses navegadores. | v1 |
| RNF25 | Estrutura de textos preparada para internacionalização, com pt-BR como idioma inicial. | Adicionar um idioma não exige reescrever as telas. | Futuro |
| RNF26 | Backup automático do banco de dados com retenção mínima de 7 dias na v1. | Restauração testada ao menos uma vez. | v1 |

## Modelo de dados (conceitual)

Usuário · Trilha · Fase · Tópico · Progresso do tópico · Sessão de estudo · Registro de diário · Projeto · Tarefa · Item da caixa de entrada · Hábito · Registro de hábito · Compromisso (calendário) · Cartão Kanban · Meta · Revisão (espaçada) · Conquista/XP.

Decisões: progresso separado do tópico (cada usuário no seu ritmo); sessão guarda duração em minutos; diário, tarefas, hábitos e compromissos usam o dia civil no fuso do usuário; XP é derivado de ações registradas, nunca um número editável solto.

## Arquitetura

React + TypeScript (Vite, Tailwind) · Node.js + Express (REST/JSON) · PostgreSQL + Prisma · JWT ou cookie httpOnly, senha com bcrypt/argon2 · Vercel (front) · Railway/Render (API e banco) · Git + GitHub.

Recursos da API: `/auth`, `/me`, `/trilha`, `/progresso`, `/sessoes`, `/diario`, `/historico`, `/projetos`, `/tarefas`, `/caixa-entrada`, `/hoje`, `/habitos`, `/calendario`, `/kanban`, `/metas`, `/revisoes`, `/relatorio-semana`. Todas as rotas, exceto cadastro, login e página pública, exigem autenticação e filtram pelo usuário da sessão. Erros em pt-BR, sem detalhes internos.
