# AXLBA — Academia de Xadrez

**Aprende · Domina · Compete**

Protótipo web responsivo da AXLBA, com foco em aprendizagem por domínio e prática orientada.

## Abrir
O ponto de entrada do projecto é `index.html`. Depois de activar GitHub Pages em **Settings → Pages → Deploy from a branch → main → /(root)**, o site ficará disponível no endereço GitHub Pages do repositório.

## Incluído nesta versão
- Interface clara premium, adaptável a telemóvel e computador.
- Dashboard de progresso e rating pedagógico interno.
- Quatro etapas do Módulo 1: identidade e valor das peças, laboratório de movimentos, visão de perigo e regras especiais/prova final.
- Avaliação de identidade com três perguntas; a etapa só é concluída após acertar todas.
- Tabuleiro interactivo com validação de movimentos legais através de chess.js.
- Seis exercícios de captura, um para cada tipo de peça.
- Demonstração didáctica de casas controladas.
- Prova de promoção e gravação local do progresso.

## Como testar
1. Abra `index.html` num navegador moderno.
2. Mantenha ligação à internet para carregar chess.js pela CDN e testar os movimentos.
3. O progresso fica guardado no navegador actual através de `localStorage`; limpar os dados do navegador reinicia a experiência.

## Limitações importantes
Esta entrega é ainda um **protótipo frontend**, não uma plataforma de produção. Não inclui autenticação, perfis de alunos, sincronização entre dispositivos, painel administrativo, pagamentos, certificados verificáveis nem validação de domínio no servidor. O rating é pedagógico e não equivale a rating FIDE ou Lichess. A visão de perigo é uma ilustração simplificada, não uma análise completa de todas as casas atacadas. O progresso local pode ser alterado pelo utilizador e não deve ser usado para certificar domínio real.

## Próximas fases de produto
1. Backend com Supabase: autenticação, perfis, progresso e tentativas validadas no servidor.
2. Motor de xadrez e tarefas de domínio com regras completas, puzzles e análise.
3. Módulos 2–4, trilhas por nível, área do treinador e administração.
4. Pagamentos locais, certificados verificáveis, torneios e comunidade.
