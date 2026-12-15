# Inventário de interface do site Empresa Blindada (GitHub Pages)

Base auditada: `2facf1067d416564e84ce85a4f2fb24cf552667a`. A árvore contém quatro páginas HTML; esta é uma leitura de fonte. Este inventário se limita a este repositório, não pressupõe outra versão do site nem afirma quais recursos estão implantados.

| Página e trecho | Controles e conteúdo vistos no código | O que testar na revisão |
|---|---|---|
| Início: cabeçalho, [index 15–24](../index.html#L15-L24) | Marca → topo e ícones YouTube/TikTok | Nome/foco dos ícones e ordem de tabulação; destino e retorno sem fila confusa, sem abrir via toque involuntário. |
| Início: abertura, [27–37](../index.html#L27-L37) | Pedir diagnóstico grátis; YouTube; TikTok | Ação principal distinguível dos atalhos sociais; claro que o diagnóstico abre o aplicativo de e-mail, não envia, não agenda e não confirma atendimento. Estado sem aplicativo de e-mail; não enviar. |
| Início: últimos vídeos, [39–54](../index.html#L39-L54) | Três cards de Shorts; Ver todos no YouTube; atalho TikTok | Nome de vídeo ainda visível ou acessível ao esconder a legenda, ícone de play decorativo quando houver nome, nova aba informada e imagem quebrada tratada. CSS atual oculta a legenda dos cartões em tela estreita: validar nome não vira apenas “play”. Conferir destinos no fonte ou com fixture; não confundir link/miniatura com vídeo disponível ou público. |
| Início: temas, [56–62](../index.html#L56-L62) | Oito temas; são texto, não filtros | Disposição legível e sem affordance de clique falsa. |
| Início: serviços, [64–76](../index.html#L64-L76) | Quatro cartões: Diagnóstico, Wi-Fi, Backup e Acessos | Ícones e títulos suficientes para identificar serviço, descrição complementar; nenhuma promessa adicional. Não desenhar botões para cartões que são só leitura. |
| Início: diagnóstico e CTA final, [78–91](../index.html#L78-L91) | Três passos e botão Pedir diagnóstico grátis | Cada passo com prioridade e expectativa claras; o mesmo destino e o mesmo significado nos dois CTAs. Nenhuma alegação de envio ou conclusão sem evidência. |
| Início: rodapé, [93–97](../index.html#L93-L97) | Contato, Privacidade e Termos | Links legais e de contato alcançáveis por teclado e toque, inclusive se renderização de imagem falhar. |
| [Privacidade](../privacidade.html) | Finalidade, dados, armazenamento, APIs Google, TikTok, revogação e contato. Links de políticas, permissões Google, contato e Voltar | Navegação, contato e links externos com nome claro; data e texto legíveis, sem esconder política atrás de gesto. Revisão editorial/legal separada; não acionar revogação no ensaio. |
| [Termos](../termos.html) | Termos YouTube/TikTok, contato e Voltar | Link direto, voltar mesmo sem passagem pelo Início, texto integral e leiaute de leitura. Não seguir para autenticação em teste. |
| [Retorno do TikTok](../tiktok-callback.html), não está no menu | Mensagem de retorno e instrução de cópia manual ou de retorno, conforme o estado | Validar apenas com fixtures: sem retorno, cancelado, pendente e retorno simulado. Deixar claro que voltar à tela não significa que a conta já está conectada; não registrar nem anexar dados de autorização, não iniciar login real ou disparar qualquer retorno real. |
| Fora da matriz de páginas | CSS, favicon, logotipo, arquivos de verificação de domínio | Assets são dependências, não telas; verificar presença e imagem indisponível. Nenhuma página 404 própria na árvore; documentar o comportamento do provedor como não verificado. |

## Critério de revisão

- Registrar, para cada linha, **checado / ajustar / não se aplica / bloqueado**, evidência, ação anterior e próximo passo. O Home não encerra a revisão. Capturas por rota/estado com dados fictícios em 390×844 e 1280×800, com foco visível, zoom e leitura por teclado. Conferir sem rolagem horizontal ou controles ocultos; texto de apoio aparece conforme necessário, sem tirar nome ou estado dos ícones.
- Um resumo visual por bloco, detalhe apenas quando útil, identidade consistente entre as quatro páginas. Ações links/contatos devem dizer o que realmente fazem. Diferenciar carregamento, indisponível, retorno e confirmação real. Redução de movimento, contraste, alternativa para imagens e foco ao voltar.
- Conferir links por navegação isolada com as integrações substituídas e não emitir dados pessoais, mensagens, pedidos ou tokens em evidências. Auditoria local não prova operação do canal nem publicação da versão.
- Primeira prioridade: CTA alcançável por teclado, título legível nos vídeos móveis e retorno compreensível no fluxo de autorização simulado. Preservar identidade e textos legais até revisão adequada.

Proposta só de documentação. Nenhum código, site em produção, conta, publicação ou integração alterada.
