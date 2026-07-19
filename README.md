# Gabriel Rocha — Personal Trainer | Landing Page

Landing page premium para personal trainer, desenvolvida pela ZipPage como peça de portfólio para o nicho fitness/personal training.

## Estrutura de arquivos
```
index.html      → HTML semântico + SEO (meta tags, Open Graph, JSON-LD)
styles.css       → Design system completo (tokens, componentes, responsivo)
script.js        → Interações: menu mobile, accordion FAQ, contadores animados, scroll reveal
assets/
  favicon.svg    → Ícone da marca
```

## Antes de publicar para um cliente real
1. **Fotos**: as imagens do hero e da seção "Sobre" usam banco de imagens (Unsplash) apenas como referência visual. Troque por fotos reais do personal trainer (idealmente em ação, treinando alunos).
2. **Textos**: nome, CREF, telefone, e-mail, valores dos planos e depoimentos são fictícios — ajuste para os dados reais do cliente.
3. **WhatsApp**: os links usam o número `5511900000000` — substitua pelo número real em todos os `href="https://wa.me/..."`.
4. **Domínio**: atualize `canonical`, `og:url` e o schema.org com a URL final do site.
5. **Google Analytics / Pixel**: ainda não incluído — adicionar conforme a stack de marketing do cliente.

## Decisões de design (por que cada escolha existe)
- **Verde energético (#B6FF3C) sobre preto profundo (#0A0B08)**: alto contraste que remete a academia/neon de painel de treino, sem cair em "gradiente roxo genérico". Usado com moderação — grandes áreas ficam pretas, o verde marca só o que importa (CTA, números, destaques).
- **Archivo Black (display) + Inter (corpo) + JetBrains Mono (dados)**: a fonte mono nos números e eyebrows imita a leitura de um "painel de treino" (séries, cargas, tempo) — reforça a ideia de método e dado real, não “achismo”.
- **Etapas numeradas no Método**: only used here porque é uma sequência real (avaliação → plano → execução → reavaliação), não decoração.
- **Palavra gigante contornada no CTA ("VAI.")**: elemento de assinatura visual — textura tipográfica de fundo que remete à energia do nicho sem depender de estoque de fotos.
- **Provas sociais em 3 camadas**: números no hero, resultados quantificados, depoimentos com nome e tempo de acompanhamento — cobre credibilidade para quem ainda não conhece o profissional.

## Checklist de SEO já implementado
- H1 único no Hero, hierarquia H2/H3 nas seções seguintes
- Meta title, meta description, canonical
- Open Graph + Twitter Cards
- Schema.org: `ExerciseGym` (negócio local) + `FAQPage`
- Alt text descritivo em todas as imagens
- HTML semântico (`header`, `main`, `section`, `footer`, `nav`)
- Skip link e foco visível para acessibilidade
- `loading="lazy"` nas imagens fora da primeira dobra

## Correções de responsividade mobile (última atualização)
A página já tinha uma base responsiva razoável, mas os seguintes problemas reais foram corrigidos:

- **Títulos com quebra de linha manual (`<br>`)**: em telas muito estreitas (320-375px), o tamanho mínimo do `clamp()` do H1 e dos H2 ainda era grande demais e forçava palavras a quebrar no meio da linha planejada (ex: "QUANDO O TREINO" virando 2 linhas). Reduzimos o mínimo do clamp especificamente em `@media (max-width: 480px)` e `@media (max-width: 360px)`, e adicionamos `text-wrap: balance` para quebras mais elegantes quando o navegador suporta.
- **Foto de fundo do hero cortando o personal em retrato**: o enquadramento (`object-position: 70% 30%`) foi pensado para tela larga. Em celulares na vertical isso cortava boa parte da pessoa na foto. Adicionado um enquadramento alternativo (`62% 22%`) a partir de 600px.
- **Card flutuante da seção "Sobre" com risco de estourar a tela**: o card em posição absoluta (`left: -20px`) só virava estático abaixo de 480px; entre 481-860px (celulares grandes e tablets em retrato) ele podia ultrapassar a borda do container. Antecipamos esse comportamento para 860px.
- **Acordeão do FAQ cortando texto ao girar o celular**: o `maxHeight` do painel era calculado uma vez, no clique. Se o usuário abria uma resposta e girava o celular (o texto reflui em mais linhas), a altura ficava travada no valor antigo e cortava o final da resposta. Adicionado um listener de `resize` que recalcula a altura do painel aberto.
- **Botões de CTA em coluna cheia no mobile**: "Falar no WhatsApp" e "Ver planos" viravam blocos lado a lado ou empilhados de forma inconsistente. Agora, abaixo de 480px, os CTAs do hero e do painel intermediário ocupam 100% da largura, empilhados — mais fácil de tocar e com hierarquia visual mais clara.
- **3 números do hero (`+9 anos`, `+480 alunos`, `5.0 avaliação`) espremidos em telas de 320-375px**: viraram grid de 2 colunas em vez de forçar os 3 lado a lado.
- **Espaçamento geral reduzido no mobile**: seções com `padding: 120px 0` no desktop ficavam com "ar" excessivo em telas pequenas, empurrando o conteúdo relevante para muito baixo. Reduzido progressivamente em 860px e novamente em 480px.
- **Cards de benefícios e depoimentos (`.grid--3`)**: antes pulavam direto de 3 colunas para 1, sem aproveitar o espaço de tablets em paisagem. Adicionada uma etapa intermediária de 2 colunas entre 861-1024px.
- **`overflow-x: hidden` no `html`/`body`**: proteção extra contra qualquer elemento decorativo (como o texto "VAI." de fundo no painel de CTA) causar scroll horizontal indesejado em telas muito estreitas.

## Performance
- Sem frameworks — HTML/CSS/JS puro, sem dependências além das fontes do Google Fonts
- Animações respeitam `prefers-reduced-motion`
- CSS organizado por tokens/design system, fácil de recolorir o site inteiro trocando as variáveis `:root`
