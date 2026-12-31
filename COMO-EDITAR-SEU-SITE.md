# Como editar seu site modelo — Portfólio + Orçamento

Este guia é para você, profissional autônomo ou criativo, que recebeu um dos 6 sites prontos e quer personalizá-lo sem precisar saber programar.

## O que você recebe

Um único arquivo HTML por perfil:

- `tatuador-piercer.html`
- `fotografo-videomaker.html`
- `personal-trainer.html`
- `marceneiro-serralheiro.html`
- `confeiteira-cake-designer.html`
- `dj-musica-banda.html`

Cada arquivo é um site completo e independente. Você pode hospedá-lo em qualquer serviço gratuito de site estático (veja a seção "Como publicar" abaixo).

## O único lugar que você precisa editar

No topo de cada arquivo, dentro da tag `<script>`, existe um bloco marcado assim:

```js
// ==========================================
// EDITE AQUI — apenas esta parte é do cliente
// ==========================================
const CONFIG = {
  nome: "Fulano de Tal",
  profissao: "Tatuador / Piercer",
  localizacao: "São Paulo, SP",
  whatsapp: "5511999999999",
  // ...
};
// ==========================================
// FIM DA EDIÇÃO DO CLIENTE
// ==========================================
```

**Edite apenas entre esses dois comentários.** Não apague, não mova e não edite nada fora desse bloco. O restante do arquivo controla o visual e o funcionamento do site.

## O que cada campo significa

| Campo | O que preencher | Exemplo |
|-------|----------------|---------|
| `nome` | Seu nome ou nome do estúdio | `"Estúdio Traço Fino"` |
| `profissao` | Sua profissão | `"Tatuador / Piercer"` |
| `localizacao` | Cidade e estado | `"São Paulo, SP"` |
| `whatsapp` | Seu número de WhatsApp, apenas dígitos, com DDI (55) e DDD | `"5511999999999"` |
| `cores` | Cores do site (veja abaixo) | `"#0a0a0a"`, `"#e5e5e5"`, `"#b91c1c"` |
| `imagens` | Caminhos ou URLs das fotos | Veja abaixo |
| `textoHeroi` | Frase de destaque na página inicial | `"Traço preciso. Higiene cirúrgica."` |
| `sobre` | Texto da seção "Sobre" | `"Agulhas descartáveis..."` |
| `depoimentos` | Lista de depoimentos de clientes | Veja abaixo |
| `faq` / `regras` | Perguntas frequentes ou regras de encomenda | Veja abaixo |
| Outros | Dependem do perfil (pacotes, materiais, sabores, repertório, links) | Veja o arquivo |

### Telefone do WhatsApp

Preencha apenas com números, sem espaços, parênteses ou traços. Sempre com o código do país (55 para o Brasil) e o DDD.

**Exemplo correto:** `"5511999999999"`  
**Exemplo errado:** `"(11) 9999-9999"` ou `"11 99999-9999"`

Se esse campo ficar vazio ou inválido, o botão do WhatsApp aparece desativado e o site não quebra.

### Cores

Cada site já vem com uma paleta pronta do seu nicho. Se quiser mudar, edite apenas os três valores dentro de `cores`:

```js
cores: {
  fundo: "#0a0a0a",     // cor de fundo do site
  texto: "#e5e5e5",     // cor do texto principal
  acento: "#b91c1c",    // cor de destaque (botões, destaques)
},
```

Use códigos hexadecimais (ex: `#ffffff`, `#000000`). Você pode encontrar cores em sites como [coolors.co](https://coolors.co) ou [adobe.com/color](https://color.adobe.com).

### Imagens

O site já vem com **imagens placeholders de alta qualidade do Unsplash** (fotos ilustrativas profissionais, alta resolução) para você ver o resultado final. Antes de enviar para clientes, substitua pelas **suas próprias fotos profissionais** dos trabalhos reais.

**Como substituir:**

No bloco `imagens`, troque cada link do Unsplash pelo link da sua foto.

**Recomendação:** use fotos profissionais ou bem iluminadas, com boa resolução. Tamanhos sugeridos:

- Imagem do herói (capa): pelo menos 1200 px de largura.
- Fotos da galeria: pelo menos 1000 px de largura, proporção 4:5 (retrato) ou 16:9 (paisagem), dependendo do site.

Se não tiver hospedagem própria para as imagens, pode usar serviços gratuitos como [Imgur](https://imgur.com), [PostImages](https://postimages.org) ou o Google Drive (link direto). Cole o link direto da imagem no lugar do link do Unsplash.

**Exemplo:**

```js
imagens: {
  hero: "https://seusite.com/fotos/capa.jpg",
  galeria: [
    { src: "https://seusite.com/fotos/trabalho1.jpg", cat: "fineline", alt: "Descrição da foto" },
    { src: "https://seusite.com/fotos/trabalho2.jpg", cat: "oldschool", alt: "Descrição da foto" },
  ],
},
```

O campo `alt` é uma descrição curta da foto (importante para acessibilidade e busca no Google).

**Onde cada imagem aparece:**

- `hero` — imagem de destaque na capa do site (primeira coisa que o cliente vê)
- `galeria` / `catalogo` / `videos` — fotos dos trabalhos na grade de projetos
- Outros campos (como `antes` / `depois` no personal trainer) são imagens específicas de cada nicho

## Repositório de imagens locais (`img/`)

O site vem com uma pasta `img/` contendo **15 fotos profissionais reais de alta qualidade baixadas do Pexels**, uma para cada nicho e seção do site:

| Arquivo | Uso | Nicho |
|---------|-----|-------|
| `img/tatuador-hero.jpg` | Capa do site | Tatuador / Piercer |
| `img/tatuador-galeria.jpg` | Galeria de tatuagens | Tatuador / Piercer |
| `img/tatuador-sobre.jpg` | Seção sobre o estúdio | Tatuador / Piercer |
| `img/fotografo-hero.jpg` | Capa do site | Fotógrafo / Videomaker |
| `img/fotografo-galeria.jpg` | Galeria de eventos | Fotógrafo / Videomaker |
| `img/fotografo-sobre.jpg` | Seção sobre o fotógrafo | Fotógrafo / Videomaker |
| `img/personal-hero.jpg` | Capa do site | Personal Trainer |
| `img/personal-antes.jpg` | Antes (comparação de aluno) | Personal Trainer |
| `img/personal-depois.jpg` | Depois (comparação de aluno) | Personal Trainer |
| `img/marceneiro-hero.jpg` | Capa do site | Marceneiro / Serralheiro |
| `img/marceneiro-galeria.jpg` | Galeria de projetos | Marceneiro / Serralheiro |
| `img/confeiteira-hero.jpg` | Capa do site | Confeiteira / Cake Designer |
| `img/confeiteira-catalogo.jpg` | Catálogo de bolos | Confeiteira / Cake Designer |
| `img/dj-hero.jpg` | Capa do site | DJ / Músico / Banda |
| `img/dj-videos.jpg` | Vídeos de apresentações | DJ / Músico / Banda |

Todas são fotos reais em **JPG de alta resolução** (muitas acima de 2000 px de largura), prontas para uso em sites profissionais.

**Para substituir pelas suas próprias fotos:** basta colocar seus arquivos de imagem na mesma pasta `img/` e atualizar o caminho no bloco `CONFIG`. Exemplo:

```js
hero: "img/minha-foto-capa.jpg",
galeria: [
  { src: "img/meu-trabalho-1.jpg", cat: "fineline", alt: "Minha tatuagem fineline" },
],
```

**Tamanhos recomendados para suas fotos reais:**
- Capa (hero): pelo menos 1200 px de largura
- Galeria/catálogo: pelo menos 1000 px de largura

### Textos (herói, sobre, depoimentos, FAQ)

- `textoHeroi`: a frase grande que aparece logo abaixo do seu nome na página inicial. Mantenha curta e direta.
- `sobre`: texto da seção "Sobre". Pode ter 2 a 3 parágrafos.
- `depoimentos`: lista de clientes satisfeitos. Cada item tem `autor` e `texto`.
- `faq` / `regras`: perguntas e respostas (cuidados pós-tatuagem, regras de encomenda de bolo, etc.). Cada item tem `pergunta` e `resposta`.

**Dica de escrita:** escreva como se estivesse falando com um cliente. Frases curtas, sem jargões. Exemplo: em vez de "Procedimentos de biossegurança", escreva "Usamos agulhas descartáveis e higienizamos tudo entre cada cliente".

## Como testar antes de publicar

1. Abra qualquer navegador (Chrome, Firefox, Safari, Edge).
2. Clique duas vezes no arquivo HTML do seu perfil.
3. O site abrirá no navegador exatamente como ficará online.
4. Clique nos botões do WhatsApp para verificar se abrem uma conversa com o número certo.
5. Preencha o formulário de orçamento e confirme que a mensagem chega ao WhatsApp.

## Como publicar (hospedar gratuitamente)

Você não precisa de servidor próprio. Qualquer um desses serviços hospeda seu arquivo HTML de graça:

### 1. Netlify Drop (mais rápido)
1. Acesse [netlify.com](https://netlify.com) e crie uma conta gratuita.
2. Arraste a pasta contendo seu arquivo HTML para a área de upload do Netlify Drop.
3. Ele gera um link (ex: `seunome.netlify.app`) imediatamente.

### 2. GitHub Pages
1. Crie uma conta no [GitHub](https://github.com).
2. Crie um repositório público.
3. Envie (upload) o arquivo HTML nele.
4. Vá em Settings > Pages e escolha a branch principal.
5. O site fica disponível em `seuusuario.github.io/nome-do-repositorio`.

### 3. Vercel
1. Acesse [vercel.com](https://vercel.com) e crie uma conta gratuita.
2. Importe ou faça upload do arquivo HTML.
3. Ele gera um link automático.

### 4. Qualquer hospedagem de site estático
Se já tem hospedagem com cPanel ou similar, basta enviar o arquivo HTML pela pasta `public_html` ou `www`.

## Como usar o link publicado

Depois de publicar, você terá um link único (ex: `seudominio.com.br` ou `seunome.netlify.app`). Coloque esse link:

- Na bio do Instagram
- Nos destaques do Instagram
- No status do WhatsApp
- No cartão de visitas
- Sempre que alguém pedir orçamento

## O que vem pronto nos sites (não edite)

Cada site inclui, além do bloco `CONFIG`:

- **Animações de entrada**: elementos aparecem suavemente ao rolar a página (respeita `prefers-reduced-motion`)
- **Elementos decorativos**: gradientes de fundo sutis na seção herói
- **Cartões interativos**: efeito de elevação e destaque ao passar o mouse
- **Botão flutuante do WhatsApp**: com efeito de pulso suave para chamar atenção
- **Tipografia diferenciada por nicho**: cada site usa fontes adequadas ao seu público
- **Responsividade**: funciona perfeitamente em celular, tablet e desktop

Você não precisa editar nada disso — apenas o bloco `CONFIG` e suas próprias fotos.

## Checklist antes de enviar para o cliente

- [ ] Nome, profissão e cidade preenchidos no `CONFIG`
- [ ] Telefone do WhatsApp com DDI e DDD, apenas números
- [ ] Fotos próprias substituindo as imagens do Pexels na pasta `img/`
- [ ] Textos do herói, sobre e depoimentos revisados
- [ ] Botão do WhatsApp abre uma conversa real
- [ ] Formulário envia uma mensagem pré-preenchida para o WhatsApp
- [ ] Site aberto no celular e funciona bem (menu hamburger abre, fotos cabem na tela)

## Precisa de ajuda?

Se tiver dificuldade para editar o bloco `CONFIG` ou publicar o site, peça ajuda a alguém com um pouco de familiaridade com computador — não é necessário saber programar. As únicas regras são: edite só o bloco marcado, não apague as aspas ou vírgulas do JavaScript, e mantenha o telefone com apenas números.

Boas vendas!