# Digital Frontier Hub · v0.1.3

Acompanhe até quatro caçadas de [Digital Frontier Idle](https://play.digitalfrontieridle.com/) em uma janela. Cada Tamer tem seu próprio perfil de jogo.

**[Baixar o instalador para Windows x64](https://github.com/alvarmiguelmart/digital-frontier-hub/releases/download/v0.1.3/DigitalFrontierHub-Setup.exe)**

Prévia pública para Windows 10 22H2 ou Windows 11 de 64 bits (x64). Mantenha a conexão com a internet e escolha o arquivo **DigitalFrontierHub-Setup.exe**.

> **Aviso** — O instalador ainda não tem assinatura digital. O Windows pode exibir um aviso de fornecedor desconhecido ou bloquear a abertura. Use apenas o link oficial acima.

## Comece a jogar

1. **Abra o instalador.** Ele verifica o .NET Framework 4.8 e o Microsoft WebView2, instala o que faltar, cria atalhos e abre o Hub.
2. **Entre em cada conta com e-mail e senha.** Clique no título de um painel para ampliá-lo. O login pelo Discord exige um navegador externo.
3. **Inicie as caçadas no jogo.** Abra **Relatório** para comparar os resultados. Use **Eco** para acompanhar os números enquanto faz outra coisa.

O Hub começa em português do Brasil, mesmo se o Windows estiver em inglês. O botão de idioma também oferece inglês, espanhol e chinês simplificado. Cada jogo mantém seu próprio idioma.

## Escolha a visualização

| Controle | Como usar |
| --- | --- |
| **Grade 2 × 2** · Alt+0 | Exibe os quatro jogos no mesmo tamanho. |
| **Colunas** | Exibe quatro painéis verticais. |
| **Foco 1 + 3** · Alt+1 a Alt+4 | Amplia um Tamer e mantém os outros três à vista. |
| **Eco** · Alt+E | Troca as animações das caçadas por cartões com gráficos. Clique em **Abrir jogo** para interagir com um Tamer. Desligue o Eco para ver todos os jogos. |
| **Relatório** · Alt+R | Compara as quatro caçadas. Clique na linha de um Tamer ou use Tab e Enter para abrir o jogo. Esc fecha a janela. |
| **Alertas** · Alt+A | Escolha quais eventos acompanhar e consulte os últimos 40 avisos da sessão. |
| **Mudo / Som** | O Hub inicia sem som. Ative o áudio em um painel e no próprio jogo. **Silenciar** desliga o som dos quatro. |
| **+ Meta** | Receba um aviso após mais 5, 25 ou 100 vitórias. Use **Limpar alerta** para cancelar a meta. |
| **↻** | Recarrega somente esse painel, após confirmação. Durante a contagem regressiva, cancela a recuperação automática. |

## Entenda o relatório

O Hub usa os totais da sessão do jogo, inclusive em painéis estreitos e com a janela minimizada. Você pode comparar o líder, a área, o HP, a XP, as vitórias, os DigiOvos, a DATA e os selos. O servidor pode corrigir os resultados antes do próximo salvamento.

- **XP/h, DATA/h, itens/h e vitórias/h** são médias desde o início da leitura, incluindo pausas. Aguarde pelo menos 60 segundos. A contagem de itens soma DigiOvos, DATA, materiais e sucata. A DATA já faz parte desse total.
- **Tendências** mostra a variação da última hora nesta sessão. Cada ponto representa aproximadamente um minuto. Os gráficos da mesma coluna usam a mesma escala no relatório.
- **Um traço** indica um dado indisponível. Se o jogo não fornecer o relatório completo, o Hub usa os valores disponíveis na tela. Nessa situação, a meta pode ficar em espera e a taxa de XP com asterisco usa apenas o nível atual do líder.
- Mudar de Tamer, líder ou área, reiniciar o relatório do jogo ou recarregar o painel inicia uma nova amostra e limpa a meta. Uma interrupção prolongada reinicia as médias.

## Alertas e conexão

Ative separadamente os avisos de DigiOvos, materiais raros e selos, derrota, conexão e metas. O Windows também pode mostrar notificações enquanto o Hub estiver minimizado. As opções de notificação do sistema podem silenciá-las. Consulte **Alertas** para ver o histórico no Hub.

O Eco mantém a caçada conectada pelo próprio jogo. Deixe o Hub aberto, o PC acordado e a internet conectada. O modo de economia não mantém o jogo em execução com o PC suspenso. Uma derrota exige sua intervenção.

Se a rede cair, o Hub aguarda a reconexão do jogo. Se só o relógio da caçada parar, o Hub tenta retomar a exibição sem recarregar a página. Em caso de falha de carregamento temporária ou encerramento inesperado do painel, o Hub tenta reabri-lo até três vezes. Se uma caçada parar de responder, você recebe um aviso antes da tentativa de recuperação. Se o jogo ainda detectar a aba anterior, o Hub aguarda antes de tentar novamente. **Use ↻ durante a contagem para cancelar.** Uma recarga pode perder progresso que o servidor ainda não salvou. Se a sessão terminar, entre novamente.

## Atualizações e privacidade

O Hub verifica atualizações no GitHub ao abrir. Quando existe uma versão mais recente, ele verifica a assinatura do manifesto e a integridade do instalador, baixa o pacote e aplica a atualização ao sair. Execute o instalador outra vez para reparar o Hub.

O WebView2 guarda os perfis em `%LOCALAPPDATA%\Digital Frontier Hub\Web`. O Hub salva idioma, disposição dos painéis, modo Eco e opções de alerta neste PC. As metas, os gráficos e o histórico de alertas somem ao sair.

Para remover o programa, abra **Configurações → Aplicativos**, procure **Digital Frontier Hub** e escolha **Desinstalar**. Os perfis e as preferências são preservados. **Em computadores compartilhados, saia de cada conta antes de fechar ou desinstalar o Hub.**

Os painéis só abrem o site do jogo para PC. Use seu navegador para pagamentos, sites externos ou contas que exigem login por outro serviço. **O jogo proíbe usar várias contas para acumular recursos.** O Hub não oferece macros, comandos compartilhados, transferências ou ações automáticas no jogo. Valem as regras e os limites do servidor.

## Limites desta prévia

Os testes de caçada usam quatro contas descartáveis em um servidor local do jogo para PC. No servidor oficial, o teste cobre as quatro telas de login em português. Ainda falta validar quatro contas autenticadas simultaneamente no servidor oficial e o uso durante várias horas em computadores diferentes.

## Licenças

Os arquivos `exo-2-license.txt` e `rubik-license.txt` incluem os créditos e a licença SIL Open Font License das fontes Exo 2 e Rubik. Para o Microsoft WebView2, consulte `WebView2-LICENSE.txt` e `WebView2-NOTICE.txt`.

## Verificação opcional

SHA-256 do instalador

`383784bfe3319b7b28fa8b0de815798edca5da51083a6656aeefcf029f1cf71f`
