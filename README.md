# Treinamentos em Planejamento — página de teste

Página de vendas **de teste/simulação**, pronta para GitHub Pages, criada em
2026-12-16 a pedido do Keyne para validar o **Modelo Página de Vendas Dark**
(5º design system, em `~/workspace/design-system/modelo-pagina-vendas-dark/`).

## Avisos

- **Nada aqui é oferta real.** Marca ("Planeja+"), preços, depoimentos,
  métricas, garantia e condições são fictícios e marcados como
  exemplo/teste na própria página.
- Botões de compra e WhatsApp são links `#` — nenhum checkout ou contato
  real está conectado.
- Conteúdo 100% próprio (treinamentos em planejamento); nenhuma marca, texto,
  imagem ou preço da página de referência foi reutilizado. Nomes de
  ferramentas aparecem só como texto nos tiles, sem logos baixados.

## Estrutura

- `index.html` — página completa (HTML/CSS/JS em um arquivo, sem build).
- `assets/poster-video.webp` — poster 16:9 gerado para a área de vídeo
  (personagem do Keyne + gráfico de Gantt/curva S, sem texto).
- `assets/video-hero.mp4` — vídeo curto de teste (~10s) gerado a partir do
  poster; roda em autoplay mudo em loop no slot do hero, com o poster como
  capa. Para usar um vídeo real, troque o arquivo ou substitua o bloco
  `.player` por um embed (YouTube/Vimeo) mantendo o `aspect-ratio: 16/9`.
- `assets/instrutor.webp` — ilustração do instrutor (imagem-base limpa do
  personagem, sem placas/textos).

## Seções da página

Barra sticky com contador · hero com área de vídeo · ferramentas · 5
formações de planejamento (Cronograma/MS Project, Primavera P6, Curva S,
Planejamento e controle de obras, IA aplicada) · materiais/bônus · suporte ·
instrutor · oferta com ancoragem · garantia · depoimentos (fictícios) ·
"para quem é" · FAQ · CTA final · contato · rodapé · WhatsApp flutuante e
aviso de cookies (ambos de teste).

## Publicar no GitHub Pages (quando conectar)

1. Criar/usar um repositório e enviar esta pasta (`index.html`, `assets/`,
   `README.md`) para a raiz ou para a pasta configurada no Pages.
2. Em Settings → Pages, selecionar a branch e a pasta.
3. Antes de divulgar de verdade: trocar marca, preços, depoimentos,
   garantia, links de checkout/WhatsApp e o vídeo pelos oficiais.
