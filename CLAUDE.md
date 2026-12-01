# PG Vet Clínica Veterinária (Praia Grande, SP)

Site estático de uma página: `index.html` (HTML, CSS e JS inline, sem build) + `assets/`.
Layout inspirado na referência Kibory (painéis empilhados, palavra gigante no topo e no rodapé).
Identidade: artesanal e cartoon, a partir do logo da clínica (contorno grosso verde-escuro, sombra chapada, leve rotação, desenhos à mão).

## Paleta e fontes
- Lima #8BC53D (logo e fachada), verde-mata #1D4A2A (tinta), vermelho-placa #E2311F, creme #FFF6E6, sol #FFC93A, rosa #F8E3DC.
- Google Fonts: Bagel Fat One (títulos), Nunito (texto), Gochi Hand (anotações à mão).
- As palavras gigantes (`data-ajusta`) se ajustam à largura do painel por JS, com qualquer fonte.

## Estrutura (ordem na página)
1. Abertura: topo, "pgvet" gigante, cachorro em figurinha, etiquetas de serviço, cartão verde com o slogan e selo 5,0.
2. Sobre: logo + texto da descrição do Google + 3 números.
3. Serviços: consultas (cartão vermelho) + exames, vacinas importadas, cirurgias, farmácia. Cada um abre o WhatsApp com mensagem pronta.
4. Especialidades: cardiologia, oftalmologia, anestesista, "e outras", ao redor da foto do gato; polaroids.
5. Avaliações (amarelo): 5,0 e 208 avaliações, com link para o Google. Sem depoimentos (não temos os textos).
6. Agendar: montador de mensagem de WhatsApp (nome do pet, espécie, assunto).
7. Como chegar: endereço, acessibilidade, mapa do Google.
8. Rodapé verde com "pgvet" em lima.
Botão fixo de WhatsApp.

## Dados reais (não inventar nada além disso)
- Nome: PG Vet Clínica Veterinária (Google: "Pg Vet Clinica Veterinaria")
- Slogan (Instagram e fachada): "Aqui, o seu pet é o amor das nossas vidas"
- Endereço (Google Maps): Av. Pres. Kennedy, 11584, Vila Caiçara, Praia Grande, SP, 11705-750
- WhatsApp e telefone: (13) 99808-2828. Links usam 5513998082828.
- Instagram: @pgvetbrunolisboa
- Google: nota 5,0, 208 avaliações; entrada acessível para cadeira de rodas
- Serviços (descrição do Google e placa): consultas, exames de imagem e laboratório, vacinas importadas, cirurgias, farmácia; especialidades como cardiologia, oftalmologia, anestesista, entre outras; preços acessíveis, "tudo com amor e dedicação"
- Sem e-mail público: não colocar e-mail.

## Regras do cliente
- Não escrever nomes de donos ou funcionários no texto da página. O nome só aparece onde é da marca (logo e @ do Instagram).
- Sem preços e sem horários (o Maps mostra "fecha 18:00" e o muro mostra outro horário: confirmar).
- Fotos: gato e cachorro preto foram postados pela própria clínica no Google Maps; o yorkshire foi postado por um cliente. Não usar banco de imagens.

## Pendências (confirmar com a clínica)
- [ ] Horário de funcionamento (hoje a página manda ver no Google Maps ou no WhatsApp).
- [ ] Autorização para usar as fotos e o logo (principalmente a foto postada por cliente).
- [ ] A nota 5,0 e as 208 avaliações vão ficar desatualizadas: revisar de tempos em tempos.
- [ ] No lançamento: remover `<meta name="robots" content="noindex, nofollow">` e o header X-Robots-Tag do `vercel.json`; trocar a URL do og:image/canonical se houver domínio próprio.
