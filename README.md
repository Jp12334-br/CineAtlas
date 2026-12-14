# CineAtlas

> Cinema, cultura e conhecimento ao alcance de todos.

**Cinemateca digital aberta • Streaming cultural • Museu virtual • Educação • Cinema independente**

**Status:** projeto em planejamento e desenvolvimento inicial.  
**Equipe:** dois desenvolvedores.  
**Nome:** CineAtlas (provisório).  
**Idioma inicial:** português brasileiro.  
**Acesso:** gratuito ao público, conforme a disponibilidade e os direitos de cada obra.

---

## Sumário

- [1. Sobre o projeto](#1-sobre-o-projeto)
- [2. Missão, visão e princípios](#2-missão-visão-e-princípios)
- [3. Público-alvo](#3-público-alvo)
- [4. Objetivos e diferenciais](#4-objetivos-e-diferenciais)
- [5. Experiência e identidade visual](#5-experiência-e-identidade-visual)
- [6. Funcionalidades e ambientes](#6-funcionalidades-e-ambientes)
- [7. Acervo e curadoria](#7-acervo-e-curadoria)
- [8. Direitos autorais e licenciamento](#8-direitos-autorais-e-licenciamento)
- [9. Tecnologias](#9-tecnologias)
- [10. Arquitetura de software](#10-arquitetura-de-software)
- [11. Streaming e player próprio](#11-streaming-e-player-próprio)
- [12. Sistema de recomendação](#12-sistema-de-recomendação)
- [13. Banco de dados](#13-banco-de-dados)
- [14. Integrações e APIs](#14-integrações-e-apis)
- [15. Segurança, privacidade e acessibilidade](#15-segurança-privacidade-e-acessibilidade)
- [16. Infraestrutura e sustentabilidade](#16-infraestrutura-e-sustentabilidade)
- [17. Organização da equipe](#17-organização-da-equipe)
- [18. Roadmap e MVP](#18-roadmap-e-mvp)
- [19. Desenvolvimento e execução local](#19-desenvolvimento-e-execução-local)
- [20. Referências e plataformas de inspiração](#20-referências-e-plataformas-de-inspiração)
- [21. Contribuições e licenciamento do software](#21-contribuições-e-licenciamento-do-software)
- [22. Manifesto](#22-manifesto)

## 1. Sobre o projeto

O **CineAtlas** é uma proposta de plataforma gratuita de streaming audiovisual dedicada à democratização do acesso ao cinema, à preservação da memória histórica, à difusão do conhecimento e à valorização das produções independentes.

O projeto pretende reunir filmes, séries, documentários, animações, animes, curtas-metragens, registros históricos e produções autorais que estejam em domínio público, sob licenças abertas compatíveis ou expressamente autorizadas pelos titulares dos direitos.

Mais do que um serviço convencional de streaming, o CineAtlas busca oferecer a experiência de visitar um **museu através da internet**, no qual cada obra audiovisual seja apresentada como expressão artística, documento histórico ou instrumento de reflexão sobre a sociedade.

A plataforma será direcionada principalmente a cinéfilos, estudantes de cinema e estudantes das ciências humanas, sem restringir o acesso do público geral. O cinema brasileiro e regional terá atenção especial, mas o acervo terá vocação mundial, sem concentração deliberada no Brasil ou nos Estados Unidos. Cinematografias africanas, asiáticas, europeias, latino-americanas, soviéticas e pós-soviéticas, do Oriente Médio e da Oceania terão espaço ao lado de obras contemporâneas e entretenimento para o público geral.

A solução será construída em **Java com Spring Boot**, **PostgreSQL** e **Angular**, contando com processamento próprio de mídia, player integrado e um sistema de recomendação personalizada inspirado em técnicas utilizadas por grandes plataformas de streaming.

> A proposta não é criar uma Netflix gratuita, mas uma cinemateca digital aberta que combine a qualidade de navegação de um streaming, a curadoria de um museu e a profundidade de uma biblioteca acadêmica.

## 2. Missão, visão e princípios

### Missão

Democratizar o acesso ao patrimônio audiovisual e promover o encontro entre cinema, arte, cultura, educação e sociedade por meio de uma plataforma gratuita e acessível.

### Visão

Consolidar uma cinemateca digital de referência para cinéfilos, estudantes, professores, pesquisadores e produtores independentes, contribuindo para a valorização do audiovisual brasileiro e para a circulação de obras de todas as regiões, épocas, idiomas e tradições cinematográficas, incluindo produções populares, autorais e contemporâneas.

### Princípios

- A arte e o conhecimento devem ser acessíveis.
- O cinema constitui patrimônio cultural e instrumento de reflexão.
- A memória histórica deve ser preservada e contextualizada.
- Artistas independentes merecem espaço e reconhecimento.
- O acesso gratuito deve respeitar os direitos autorais.
- A tecnologia deve servir à cultura, e não substituir sua essência.
- A experiência artística deve conviver com acessibilidade e usabilidade.
- A personalização deve incentivar descobertas, diversidade e autonomia, sem estimular consumo compulsivo.
- A curadoria deve respeitar fontes, evidências históricas e diversidade cultural.
- O cinema mundial não deve ser reduzido às indústrias dominantes; tradições menos representadas merecem visibilidade.
- O acervo deve preservar a memória e apoiar a criação contemporânea, sem confundir qualidade artística com antiguidade ou dificuldade de acesso.
- Entretenimento, lazer e descoberta cultural são formas legítimas de utilizar a plataforma.

## 3. Público-alvo

| Público | Necessidades atendidas |
| --- | --- |
| Cinéfilos | Cinema clássico e contemporâneo, de autor, popular, experimental e internacional; críticas e descobertas culturais. |
| Estudantes de cinema e audiovisual | História do cinema, direção, roteiro, fotografia, montagem, linguagem e movimentos cinematográficos. |
| Estudantes de ciências humanas | Obras relacionadas à História, Filosofia, Sociologia, Antropologia, Geografia, Letras e áreas afins. |
| Professores e pesquisadores | Referências, documentários, coleções didáticas e materiais complementares. |
| Cineastas e produtores independentes | Divulgação de produções, portfólio artístico e aproximação com novos públicos. |
| Público geral | Entretenimento gratuito, acessível e culturalmente diverso, incluindo comédias, romances, aventuras, ação, suspense, terror, fantasia, animações e séries contemporâneas autorizadas. |

O posicionamento prioriza os três primeiros segmentos. Não há necessidade de vínculo universitário para utilizar a plataforma.

## 4. Objetivos e diferenciais

### Objetivo geral

Desenvolver e publicar uma plataforma de streaming cultural gratuita que possibilite assistir, descobrir, estudar e valorizar obras audiovisuais legalmente disponibilizadas.

### Objetivos específicos

- Construir um acervo audiovisual mundial de acesso gratuito, com diversidade geográfica, linguística, histórica e estética.
- Ampliar a circulação de cinematografias pouco representadas, sem limitar a curadoria à produção brasileira, norte-americana ou ao cinema antigo.
- Oferecer obras contemporâneas e entretenimento de diferentes gêneros ao público geral, por meio de licenças abertas e parcerias.
- Valorizar o cinema brasileiro, inclusive produções de Mato Grosso e de outras regiões pouco representadas.
- Disponibilizar documentários e fontes audiovisuais para ensino e pesquisa.
- Oferecer espaço para novos artistas, estudantes e produtores independentes.
- Desenvolver uma interface que remeta a uma galeria de arte ou museu digital.
- Implementar um player próprio e uma infraestrutura de distribuição de vídeo sob controle do projeto.
- Integrar APIs para descoberta e enriquecimento de metadados.
- Desenvolver recomendações personalizadas com algoritmos implementados inicialmente em Java.
- Estimular comunidades de discussão, crítica e produção cinematográfica.

### Diferenciais pretendidos

| Streaming convencional | CineAtlas |
| --- | --- |
| Organização principalmente por gênero e popularidade | Organização também por movimentos artísticos, períodos, territórios e temas acadêmicos |
| Ênfase na reprodução | Reprodução, contemplação, contextualização e estudo |
| Catálogo predominantemente comercial | Domínio público, licenças abertas e autorizações de produtores |
| Interface de consumo | Experiência editorial inspirada em museus e cinematecas |
| Recomendação orientada ao engajamento | Afinidade, diversidade, descoberta cultural e visibilidade independente |

## 5. Experiência e identidade visual

A identidade do CineAtlas será inspirada em cinematecas, museus, bibliotecas históricas, galerias de arte e revistas culturais. A página inicial deve provocar a sensação de ingressar em um espaço de exposição, sem comprometer a facilidade de encontrar e assistir a uma obra.

### Direção artística

- Tipografia serifada e editorial nos títulos; tipografia legível no corpo do texto.
- Fotografias, fotogramas e cartazes com destaque e créditos de origem.
- Composições assimétricas, espaçamento generoso e hierarquia visual clara.
- Texturas discretas de papel ou película e transições suaves, opcionais para quem prefere movimento reduzido.
- Exposições com identidade própria e textos curatoriais.
- Ausência de publicidade invasiva, reprodução automática desnecessária e interfaces excessivamente carregadas.

### Paleta inicial sugerida

| Cor | Hexadecimal | Aplicação |
| --- | --- | --- |
| Carvão | `#141412` | Fundos e atmosfera cinematográfica |
| Marfim | `#F0E9DB` | Texto, superfícies claras e contraste |
| Dourado envelhecido | `#AD8C53` | Identidade, detalhes e elementos curatoriais |
| Bordô | `#722F37` | Exposições e acentos visuais |
| Oliva | `#535B4C` | Coleções e elementos secundários |

A paleta é uma proposta, não um design system final. As combinações devem ser testadas quanto ao contraste e à acessibilidade.

### Galerias permanentes sugeridas

| Galeria | Proposta |
| --- | --- |
| Brasil através das lentes | Memória, identidade, cultura e transformações sociais brasileiras |
| O nascimento da sétima arte | Origens do cinema, cinema mudo e primeiras técnicas |
| O século que mudou o mundo | Registros históricos e acontecimentos do século XX |
| A condição humana | Filosofia, sociedade, trabalho e existência |
| O cinema do amanhã | Produções independentes, cinema contemporâneo e experimental |
| Atlas do cinema mundial | Descoberta de cinematografias por países, regiões e tradições |
| Cinema africano e suas diásporas | Diversidade de linguagens, gêneros e produções africanas e diaspóricas |
| Cinema asiático | Japão, Coreia, China, Índia, Sudeste Asiático e outras cinematografias |
| Além das fronteiras | Cinema soviético, pós-soviético e coproduções internacionais |
| Sala de cinema | Entretenimento de diferentes gêneros para todos os públicos |

### Exposições temporárias sugeridas

- **Antes das palavras:** história do cinema mudo.
- **Entre sombras:** expressionismo alemão.
- **Sonhando o futuro:** origens da ficção científica.
- **Memória e resistência:** Holocausto, direitos humanos e preservação histórica.
- **A arte em movimento:** história da animação.
- **O Brasil invisível:** questões sociais no cinema nacional.
- **Novas lentes:** mostra de cinema universitário independente.
- **Vozes do Pantanal:** cultura e audiovisual mato-grossense.
- **Montagem e revolução estética:** história do cinema soviético.
- **Áfricas em cena:** cinematografias africanas clássicas e contemporâneas.
- **Horizontes asiáticos:** tradições cinematográficas do Leste, Sul e Sudeste Asiático.
- **América Latina em movimento:** cinema latino-americano além do Brasil.
- **Novos mundos:** produções contemporâneas, populares e independentes de diferentes países.

Cada exposição poderá reunir obras, ensaios, uma apresentação curatorial, referências e contextualizações. A interface oferecerá também uma busca convencional para usuários que prefiram uma navegação direta.

## 6. Funcionalidades e ambientes

### 6.1 Cinemateca

- Catálogo com busca, filtros, paginação e fichas de obras.
- Reprodução de filmes, séries, episódios, documentários e animações.
- Exploração por gênero, diretor, país, idioma, década, movimento artístico e temática.
- Player próprio com controles acessíveis, legendas e qualidade adaptativa.
- Histórico, favoritos, listas e retomada da reprodução.
- Recomendações personalizadas e seleção editorial.

### 6.2 Museu virtual

- Galerias permanentes e exposições temporárias.
- Coleções temáticas com textos curatoriais.
- Exploração de movimentos cinematográficos e cronologias.
- Contextualização cultural de cada obra, com créditos e procedência.

### 6.3 Academia

- Busca e organização de conteúdos por disciplina ou área do conhecimento.
- Contextualização histórica, análise cinematográfica e materiais complementares.
- Referências bibliográficas e links para artigos científicos.
- Coleções educacionais organizadas por professores e curadores (evolução futura).
- Anotações privadas associadas a instantes do filme, perguntas de discussão e citações em formato ABNT (evolução futura).
- Possibilidade de integração futura com o projeto Athenis, condicionada à compatibilidade técnica e à autorização de uso dos dados.

### 6.4 Cinema independente

- Perfil de produtores, cineastas e coletivos.
- Submissão de filmes, documentários, curtas e trabalhos universitários.
- Verificação de direitos e moderação antes da publicação.
- Filmografia, biografia, créditos e links autorizados de cada produtor.
- Mostras virtuais e espaços de descoberta de novos talentos.

### 6.5 Comunidade e revista (evolução futura)

- Críticas, avaliações e diário de filmes.
- Listas públicas e privadas, discussões moderadas e cineclubes virtuais.
- Seguimento de artistas e usuários, quando houver controles de privacidade adequados.
- Ensaios, entrevistas, artigos e análises cinematográficas.
- Divulgação de festivais, projetos culturais e chamadas para produções independentes.

### 6.6 Administração e curadoria

- Cadastro manual e importação de obras como rascunho.
- Gestão de direitos, fontes, arquivos de vídeo e legendas.
- Controle de usuários, permissões e produtores.
- Gestão editorial de exposições, coleções e destaques.
- Monitoramento de processamento, denúncias, remoções e auditoria.

## 7. Acervo e curadoria

### Composição do catálogo

O catálogo será formado por longas-metragens, curtas, séries, documentários, animações, animes e registros históricos. A organização incluirá gêneros tradicionais e classificações culturais, como cinema brasileiro, cinema mudo, expressionismo alemão, neorrealismo italiano, Nouvelle Vague, cinema soviético e cinema clássico japonês.

### Política de diversidade geográfica e temporal

A curadoria deverá buscar obras de todas as regiões, sem tratar cada continente como uma cultura homogênea. O Brasil terá destaque, mas não será o limite da plataforma. O recorte de cinema soviético deve distinguir a União Soviética como entidade histórica e as diferentes cinematografias das repúblicas que a compunham, bem como as produções posteriores à sua dissolução.

| Região ou tradição | Exemplos de recortes para pesquisa |
| --- | --- |
| Brasil | Cinema nacional, regional, popular, autoral e independente |
| América Latina e Caribe | Argentina, México, Cuba, Chile, Colômbia, Uruguai e outras cinematografias |
| América do Norte | Canadá, Estados Unidos e suas diversas tradições independentes e populares |
| Europa Ocidental | França, Itália, Alemanha, Portugal, Espanha, Reino Unido e países nórdicos |
| Europa Oriental | Polônia, Tchéquia, Romênia, Hungria e outras cinematografias |
| União Soviética e espaço pós-soviético | Cinema soviético, russo, ucraniano, georgiano, armênio e da Ásia Central |
| África | Senegal, Nigéria, Egito, Angola, Moçambique, África do Sul e outros países |
| Ásia Oriental | Japão, China, Coreia, Taiwan e outras tradições |
| Sul e Sudeste Asiático | Índia, Bangladesh, Paquistão, Filipinas, Vietnã, Tailândia, Indonésia e outros países |
| Oriente Médio | Irã, Turquia, Palestina, Líbano e outras cinematografias |
| Oceania | Austrália, Nova Zelândia e produções das ilhas do Pacífico |

O catálogo abrangerá cinema mudo, clássico, moderno e contemporâneo. Não será limitado a obras antigas, documentários ou cinema de autor: comédias, romances, ação, aventura, suspense, terror, fantasia, ficção científica, animações e séries terão espaço quando legalmente autorizadas. A curadoria especializada continuará sendo o posicionamento principal, sem excluir o público que busca simplesmente assistir a um bom filme.

A aquisição de obras recentes dependerá principalmente de licenças abertas e acordos diretos com produtores, estudantes, festivais e distribuidoras. A autorização deverá cobrir os usos pretendidos, inclusive hospedagem, transcodificação, legendagem quando aplicável e exibição no player próprio. Gratuidade para assistir em outro site não autoriza download ou redistribuição.

A navegação permitirá explorar por país de produção (inclusive coproduções), região, idioma original, década, movimento, gênero e período histórico. O título original e suas variantes traduzidas serão preservados. A prioridade de acessibilidade será oferecer legendas em português brasileiro devidamente autorizadas, preservando o áudio original e respeitando a obra.

### Curadoria histórica e educacional

Na área histórica, a curadoria poderá contemplar História do Brasil, República, Era Vargas, ditadura e redemocratização, Holocausto e direitos humanos, guerras mundiais, Guerra Fria, história da ciência e tecnologia, memória regional, cultura indígena e questões sociais. Materiais de propaganda ou violência histórica deverão receber contextualização crítica, referências e avisos adequados.

### Fontes para descoberta de obras

| Fonte | Conteúdo e observações |
| --- | --- |
| [Internet Archive](https://archive.org/details/movies) | Filmes, seriados, animações e documentários. Os direitos declarados por terceiros precisam ser verificados. |
| [Library of Congress](https://www.loc.gov/collections/national-screening-room/) | Filmes clássicos e registros históricos; verificar a declaração de direitos de cada item. |
| [Wikimedia Commons](https://commons.wikimedia.org/) | Vídeos, imagens e arquivos com licenças variadas; preservar atribuição e condições específicas. |
| [Cinemateca Brasileira / BCC](https://www.bcc.org.br/) | Acervo audiovisual brasileiro; consultar disponibilidade e autorização de utilização. |
| [Arquivo Nacional brasileiro](https://sian.an.gov.br/) | Fontes documentais e materiais históricos; verificar acesso e direitos. |
| [National Archives (NARA)](https://catalog.archives.gov/) | Registros históricos e arquivos governamentais dos EUA; nem todo item é de domínio público. |
| [USHMM](https://www.ushmm.org/collections) | Fontes históricas do Holocausto, com condições de acesso e reprodução por item. |
| [Prelinger Archives](https://archive.org/details/prelinger) | Filmes educativos, industriais e documentários antigos. |
| [Blender Studio](https://studio.blender.org/films/) | Animações e produções abertas; conferir licença e versão. |
| [Japanese Animated Film Classics](https://animation.filmarchives.jp/en/index.html) | História da animação japonesa; assistir no acervo não equivale a autorização de redistribuição. |
| [Tela Brasil](https://www.gov.br/pt-br/servicos/assistir-a-obras-audiovisuais-brasileiras-na-plataforma-tela-brasil) | Referência para descoberta do cinema brasileiro, não fonte automática de arquivos reutilizáveis. |
| [FIAF — acervos online](https://www.fiafnet.org/filmsonline) e [diretório](https://www.fiafnet.org/directory) | Rede internacional para descobrir arquivos e contatar instituições em diferentes países. |
| [Mosfilm](https://www.mosfilm.ru/cinema/) e [contatos](https://en.mosfilm.ru/contacts/) | Cinema soviético e russo; consultar titulares e condições de licenciamento. |
| [European Film Gateway](https://www.europeanfilmgateway.eu/) | Acervos cinematográficos europeus; verificar direitos por item. |
| [World Cinema Project / African Film Heritage Project](https://www.film-foundation.org/world-cinema) | Preservação e descoberta de cinematografias pouco representadas, incluindo cinema africano; restaurações não são automaticamente reutilizáveis. |
| [Asian Film Archive](https://asianfilmarchive.org/collection/) | Patrimônio cinematográfico asiático, inclusive cinema independente do Sudeste Asiático. |
| [Korean Film Archive](https://eng.koreafilm.or.kr/) | Cinema coreano, acervos e serviços de visualização; negociar direitos para hospedagem própria. |
| [Indiancine.ma](https://indiancine.ma/about) | Pesquisa e descoberta de cinema indiano; consultar regras de direitos e uso. |
| [Cinemateca Uruguaya](https://cinemateca.org.uy/archivo-filmico) | Preservação de obras uruguaias e internacionais; potencial contato institucional. |

Essas fontes internacionais são pontos de pesquisa e possíveis contatos, não fornecedores ou parceiros já confirmados. Não há garantia de disponibilidade de arquivos para download, API, licença gratuita ou autorização para re-hospedagem.

### Obras candidatas para pesquisa

> **Atenção:** a tabela não é uma lista de obras liberadas. Nenhuma cópia foi individualmente auditada para publicação neste projeto. A inclusão depende da licença, procedência, versão e território de exibição.

| Segmento | Títulos candidatos |
| --- | --- |
| Cinema clássico internacional | Viagem à Lua (1902); O Gabinete do Dr. Caligari (1920); O Garoto (1921); Nosferatu (1922); O Mundo Perdido (1925); O Fantasma da Ópera (1925); The General (1926); Faust (1926); Metropolis (1927); The Hitch-Hiker (1953). |
| Cinema brasileiro | Barro Humano (1929, verificar material efetivamente preservado); Limite (1931); Ganga Bruta (1933); O Descobrimento do Brasil (1937); Sinhá Moça (1953); Rio, 40 Graus (1955). |
| Documentários históricos | The Plow That Broke the Plains (1936); The River (1938); The Battle of Midway (1942); Why We Fight (1942–1945); The Memphis Belle (1944); Nazi Concentration Camps (1945); Duck and Cover (1951); Alma do Brasil (1932). |
| Animações abertas | Elephants Dream (2006); Big Buck Bunny (2008); Sintel (2010); Tears of Steel (2012); Hero (2018); Spring (2019). |
| Animação japonesa histórica | Namakura Gatana (1917); Kumo to Tulip (1943); Momotaro: Umi no Shinpei (1945, contextualizar a propaganda de guerra). |
| Seriados clássicos | The Phantom Empire (1935); Flash Gordon (1936); The Green Hornet (1940), com verificação por episódio. |
| Cinema soviético | O Encouraçado Potemkin (1925); O Homem com uma Câmera (1929); Solaris (1972). |
| Cinema europeu | Ladrões de Bicicleta (1948); La Jetée (1962). |
| Cinema africano | A Negra de... (1966, Senegal/França); Touki Bouki (1973, Senegal). |
| Cinema asiático | Rashomon (1950, Japão); Pather Panchali (1955, Índia); The Housemaid (1960, Coreia do Sul). |
| Oriente Médio | A Separação (2011, Irã). |
| América Latina | Memórias do Subdesenvolvimento (1968, Cuba). |
| Cinema contemporâneo aberto | Consultar as produções recentes do Blender Studio e realizar chamadas de submissão de filmes independentes de diversos países e gêneros. |

Os títulos mais recentes e diversas restaurações podem exigir licenças negociadas. São referências para orientar a curadoria, e não metas obrigatórias de publicação.

### Meta de lançamento e expansão

O MVP terá como meta **30 a 50 obras devidamente verificadas**. Após a validação técnica e editorial, o acervo poderá crescer para 100 e posteriormente 150 obras, conforme a disponibilidade de conteúdo e recursos.

Para um catálogo ampliado de 100 produções, propõe-se uma distribuição editorial inicial por origem principal: Brasil (15), demais países da América Latina e Caribe (12), América do Norte (10), Europa Ocidental (12), Europa Oriental e espaço soviético/pós-soviético (12), África (12), Ásia Oriental (10), Sul e Sudeste Asiático (8), Oriente Médio (6) e Oceania (3). São metas flexíveis, não dados de mercado nem quotas obrigatórias; coproduções manterão todos os países e serão contadas uma única vez para esta estimativa.

Como eixo separado, buscar inicialmente 40 obras clássicas e de patrimônio, 35 contemporâneas (por exemplo, desde 2000) e 25 de períodos intermediários. Documentários, animações, obras independentes e gêneros populares atravessam esses recortes. Reservar espaço editorial visível ao entretenimento para o público geral, sem descaracterizar a proposta cultural. Ajustar as metas à disponibilidade legal, capacidade de tradução e recursos da equipe; não preencher lacunas com material não autorizado.

### Fluxo de produtores independentes

```mermaid
flowchart TD
    A[Cadastro do produtor] --> B[Submissão de obra e documentos]
    B --> C[Verificação de direitos e autorização]
    C --> D{Aprovada?}
    D -->|Não| E[Solicitar ajustes ou recusar]
    D -->|Sim| F[Processamento de vídeo]
    F --> G[Curadoria e revisão de qualidade]
    G --> H[Publicação no acervo]
```

A autorização deverá definir escopo, território, prazo, direitos de reprodução e processamento, uso de imagens e legendas, eventual retirada e condições financeiras. O produtor mantém a titularidade de sua obra conforme os termos acordados.

## 8. Direitos autorais e licenciamento

O acesso gratuito a uma obra em outro site não implica autorização para copiar, armazenar, converter ou redistribuir seus arquivos. O projeto só hospedará obras cuja utilização tenha sido verificada.

No Brasil, o art. 44 da [Lei nº 9.610/1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm) estabelece prazo patrimonial de 70 anos para obras audiovisuais, contado a partir de 1º de janeiro do ano seguinte ao de sua divulgação. Em dezembro de 2026, uma obra divulgada até 1955 terá, em regra, ultrapassado esse prazo no Brasil. Isso não resolve automaticamente os direitos de trilhas, materiais incorporados, versões restauradas, legendas, imagens promocionais e territórios estrangeiros.

| Regime | Condições a observar |
| --- | --- |
| Domínio público | Verificar jurisdição, versão, origem e direitos remanescentes. |
| CC0 | Verificar procedência e direitos de terceiros. |
| CC BY | Atribuir autoria, indicar licença e alterações. |
| CC BY-SA | Cumprir atribuição e compartilhamento de adaptações sob licença compatível. |
| CC BY-NC / BY-NC-SA | Avaliar se a atividade atende à restrição não comercial. |
| CC BY-ND / BY-NC-ND | Não distribuir adaptações sem autorização adicional; avaliar legendas, edições e demais modificações. |
| Autorização direta | Observar o escopo e o prazo da autorização do titular. |

Referência: [Creative Commons — licenças](https://creativecommons.org/share-your-work/cclicenses/).

### Controle editorial obrigatório

Cada obra/versão deverá registrar sua fonte, URL original, titular ou autor, licença, prova de autorização, territórios, validade, créditos, condições de exibição e responsável pela revisão. Nenhuma integração poderá publicar automaticamente conteúdo sem aprovação humana.

Estados propostos: `DRAFT`, `RIGHTS_REVIEW`, `APPROVED`, `PROCESSING`, `QUALITY_REVIEW`, `PUBLISHED`, `REJECTED`, `UNPUBLISHED`.

A publicação deverá ser bloqueada quando não houver autorização válida ou arquivo aprovado. Deverá existir mecanismo de denúncia, retirada de conteúdo e revisão periódica. Antes da operação pública, recomenda-se avaliação jurídica das políticas e contratos.

## 9. Tecnologias

### Stack definida pela equipe

| Tecnologia | Responsabilidade |
| --- | --- |
| Java | Linguagem do back-end |
| Spring Boot | API REST e regras de negócio |
| PostgreSQL | Persistência relacional |
| Angular | Front-end e experiência do usuário |

### Ferramentas complementares propostas

| Tecnologia | Responsabilidade |
| --- | --- |
| Spring Security | Autenticação e autorização |
| Spring Data JPA / Hibernate | Acesso a dados e mapeamento objeto-relacional |
| Spring Modulith | Validação e documentação da modularização |
| Maven | Dependências e build Java (proposta) |
| Flyway | Migrações do banco de dados |
| OpenAPI / Swagger | Contrato e documentação da API |
| TypeScript, HTML5 e SCSS | Interface e design system |
| FFmpeg | Transcodificação, segmentação e processamento de mídia |
| HLS | Protocolo de streaming adaptativo |
| HLS.js + HTMLVideoElement | Motor de reprodução para player próprio |
| Nginx | Proxy reverso e distribuição de mídia local |
| MinIO ou sistema de arquivos | Armazenamento no desenvolvimento |
| Cloudflare R2 ou storage S3 compatível | Armazenamento em produção, a avaliar |
| Docker Compose | Infraestrutura de desenvolvimento |
| JUnit, Mockito e Testcontainers | Testes do back-end e integrações |
| Git, GitHub e GitHub Actions | Versionamento, revisão e CI/CD |
| Redis e pgvector | Evoluções futuras de cache e recomendações |

As versões das ferramentas serão fixadas em arquivos de build e documentação após a definição do ambiente. Redis, pgvector e infraestrutura distribuída não são requisitos iniciais.

## 10. Arquitetura de software

### Estratégia arquitetural

A primeira versão adotará a proposta de um **monólito modular**: uma aplicação Spring Boot dividida por domínios de negócio com dependências controladas. Essa arquitetura reduz a complexidade operacional para uma equipe de duas pessoas e facilita testes, manutenção e eventual extração de componentes.

O processamento de vídeos poderá ser executado por um processo/worker separado, ainda que o controle dos trabalhos permaneça no mesmo sistema. A API não deverá transmitir todos os bytes dos filmes nem executar transcodificação longa na thread da requisição HTTP.

```mermaid
flowchart LR
    U[Usuário] --> WEB[Angular / Player]
    WEB -->|REST HTTPS| API[Spring Boot - monólito modular]
    API --> DB[(PostgreSQL)]
    API --> EXT[APIs e acervos externos]
    API --> JOB[Trabalhos de processamento]
    JOB --> FF[Worker FFmpeg]
    FF --> STORE[(Armazenamento de mídia)]
    STORE --> MEDIA[Nginx / CDN ou endpoint de mídia]
    WEB -->|HLS: playlists e segmentos| MEDIA
```

### Estrutura de repositório sugerida

```text
cineatlas/
├── backend/
│   └── src/main/java/br/com/cineatlas/
│       ├── accounts/
│       ├── authentication/
│       ├── catalog/
│       ├── licensing/
│       ├── streaming/
│       ├── processing/
│       ├── integrations/
│       ├── recommendations/
│       ├── exhibitions/
│       ├── collections/
│       ├── producers/
│       ├── education/
│       ├── community/
│       ├── administration/
│       └── shared/
├── frontend/
│   └── src/app/
│       ├── core/
│       ├── shared/
│       └── features/
│           ├── home/
│           ├── catalog/
│           ├── player/
│           ├── museum/
│           ├── academy/
│           ├── producers/
│           └── admin/
├── infrastructure/
├── docs/
├── .github/workflows/
├── compose.yaml
├── .env.example
└── README.md
```

Estrutura conceitual: os diretórios serão criados conforme a implementação, sem pressupor que já existam.

### Responsabilidades dos módulos

| Módulo | Função |
| --- | --- |
| `accounts` / `authentication` | Cadastro, identidade, autenticação e preferências |
| `catalog` | Obras, pessoas, gêneros, países e metadados |
| `licensing` | Direitos de uso, provas, revisão e validade |
| `streaming` | Disponibilidade, sessões de reprodução e progresso |
| `processing` | Trabalhos de processamento e arquivos derivados |
| `integrations` | Conectores com acervos e APIs externas |
| `recommendations` | Perfil de interesse, candidatos, pontuação e ranking |
| `exhibitions` / `collections` | Galerias, mostras e listas curatoriais |
| `education` | Contextualizações e referências acadêmicas |
| `producers` | Perfis, submissões e relacionamento com produtores |
| `community` | Interações sociais, críticas e moderação |
| `administration` | Operações administrativas e auditoria |

Dentro de cada módulo, poderão existir `controller`, `service`, `repository`, `model` e `dto`, sem impor camadas desnecessárias a módulos simples. A comunicação entre módulos deverá ocorrer por interfaces públicas e eventos quando apropriado.

### Endpoints REST indicativos

| Método | Rota | Responsabilidade |
| --- | --- | --- |
| POST | `/api/v1/auth/register` | Cadastro de usuário |
| POST | `/api/v1/auth/login` | Autenticação |
| GET | `/api/v1/works` | Buscar obras publicadas |
| GET | `/api/v1/works/{id}` | Consultar ficha e créditos |
| GET | `/api/v1/works/{id}/playback` | Resolver fonte de reprodução autorizada |
| PUT | `/api/v1/me/history/{playableId}` | Atualizar progresso de reprodução |
| POST | `/api/v1/me/interactions` | Registrar interação validada |
| GET | `/api/v1/me/recommendations` | Consultar recomendações |
| GET | `/api/v1/exhibitions` | Consultar exposições |
| POST | `/api/v1/producer/submissions` | Enviar obra para avaliação |
| POST | `/api/v1/admin/works` | Cadastrar obra como rascunho |
| POST | `/api/v1/admin/works/{id}/publish` | Publicar após validações |

Rotas propostas, sujeitas à documentação OpenAPI e às regras de autorização. Usuários anônimos poderão navegar e assistir às obras públicas disponíveis; recursos pessoais exigirão autenticação.

## 11. Streaming e player próprio

### Estratégia de reprodução

O CineAtlas pretende reproduzir a maior parte das obras diretamente em seu player, evitando dependência excessiva de players incorporados de terceiros. Isso significa controlar a interface, o processamento, as versões de vídeo, os metadados e a experiência de reprodução — não reimplementar os codecs do navegador.

O Angular utilizará um componente de player com o elemento HTML5 `video`, suporte HLS nativo quando disponível e HLS.js em navegadores compatíveis. Conteúdos que não possam ser legalmente hospedados poderão aparecer como links externos ou incorporações permitidas, claramente identificadas.

### Processamento de vídeo

```mermaid
flowchart TD
    A[Arquivo original autorizado] --> B[Validação técnica e de direitos]
    B --> C[Trabalho de transcodificação FFmpeg]
    C --> D[Versões 360p, 480p e 720p quando adequadas]
    D --> E[Playlists HLS e segmentos]
    E --> F[Armazenamento e controle de qualidade]
    F --> G[Publicação]
    G --> H[Player Angular]
```

O processamento será executado uma vez por versão, e não a cada visualização. A qualidade adaptativa permite ao player alternar entre resoluções de acordo com a conexão e a capacidade do dispositivo. A proporção original, a taxa de quadros e a integridade artística das obras devem ser preservadas; não será necessário ampliar artificialmente filmes de baixa resolução.

### Exemplo inicial de FFmpeg

```bash
ffmpeg -i filme.mp4 \
  -c:v libx264 -c:a aac \
  -force_key_frames "expr:gte(t,n_forced*6)" \
  -hls_time 6 \
  -hls_playlist_type vod \
  -hls_list_size 0 \
  -hls_segment_filename "segmento_%05d.ts" \
  -f hls index.m3u8
```

O comando demonstra a geração de uma única variante HLS. A produção adaptativa exigirá múltiplas variantes, playlists alinhadas e um manifesto principal. Os parâmetros deverão ser ajustados às características de cada arquivo. Não se trata de um pipeline implementado ou testado neste projeto.

### Organização do armazenamento

```text
media/
└── works/0001/edition-01/
    ├── master.m3u8
    ├── 360p/
    │   ├── index.m3u8
    │   └── segmento_00001.ts
    ├── 480p/
    ├── 720p/
    ├── subtitles/
    │   ├── pt-BR.vtt
    │   └── en-US.vtt
    └── images/
        ├── poster.webp
        └── backdrop.webp
```

O PostgreSQL armazenará referências, chaves de objetos, informações de direitos, duração e características técnicas. Os arquivos serão armazenados separadamente. A distribuição poderá ocorrer pelo Nginx no desenvolvimento e por storage/CDN em produção, com URLs e controles de acesso compatíveis com a licença de cada obra.

### Funcionalidades do player

| Recurso | Prioridade |
| --- | --- |
| Reprodução, pausa, volume, barra de progresso e tela cheia | MVP |
| Controle automático e manual de qualidade | MVP |
| Legendas, especialmente em português, quando disponíveis e autorizadas | MVP |
| Retomada da reprodução e histórico | MVP |
| Navegação por teclado e controles acessíveis | MVP |
| Velocidade, seleção de áudio e modo cinema | Evolução |
| Picture-in-Picture e capítulos | Evolução |
| Anotações temporais e referências de estudo | Evolução |

O pipeline deverá contemplar trabalhos idempotentes, tentativas controladas, limites de CPU e armazenamento, registro de falhas, verificação de integridade e revisão humana. O processamento de uploads deverá ser isolado e não poderá executar arquivos arbitrários enviados por usuários.

## 12. Sistema de recomendação

### Objetivo

Desenvolver um mecanismo personalizado, inspirado em técnicas empregadas por grandes plataformas de streaming, mas direcionado à descoberta artística e ao conhecimento. Não se pretende reproduzir o algoritmo proprietário da Netflix.

A recomendação deve combinar relevância individual, diversidade cultural, obras brasileiras, cinematografias de diferentes regiões, produções contemporâneas e independentes e seleção editorial, evitando que o catálogo seja reduzido aos títulos mais populares.

### Evolução prevista

| Versão | Técnica | Características |
| --- | --- | --- |
| V1 | Popularidade + Content-Based Filtering | Recomendações por atributos da obra, preferências e interações individuais; adequado ao início. |
| V2 | Collaborative Filtering | Identificação de padrões entre usuários ou obras a partir de interações suficientes. |
| V3 | Modelo híbrido | Combinação de conteúdo, comportamento, curadoria e diversidade; possibilidade de embeddings e pgvector. |

### V1 — filtragem baseada em conteúdo

Representar obras por características como gênero, temática, movimento artístico, diretor, país, época, idioma, técnica e área acadêmica. O perfil do usuário será atualizado a partir de preferências explícitas e histórico consentido.

Proposta inicial de pontuação:

```text
S = 0,25G + 0,25T + 0,20M + 0,15D + 0,10P + 0,05E
```

| Variável | Similaridade | Peso inicial |
| --- | --- | --- |
| G | Gêneros | 25% |
| T | Temáticas | 25% |
| M | Movimentos cinematográficos | 20% |
| D | Diretores | 15% |
| P | Países | 10% |
| E | Épocas | 5% |

Cada similaridade é normalizada de 0 a 1, por exemplo com Jaccard para conjuntos de atributos ou cosseno para vetores de preferências. A pontuação não é uma probabilidade de o usuário gostar do filme. Os pesos são hipóteses e deverão ser ajustados experimentalmente. Atributos ausentes devem ser tratados de maneira explícita, por exemplo renormalizando os pesos das características conhecidas, sem transformar ausência de dado em desinteresse automaticamente.

Exemplo: um usuário interessado em Metropolis, Nosferatu e O Gabinete do Dr. Caligari poderá receber sugestões relacionadas ao cinema mudo, à Alemanha e ao expressionismo, como Faust e O Golem, desde que disponíveis legalmente no acervo.

### Sinais de preferência

| Interação | Peso indicativo |
| --- | ---: |
| Visualizar a ficha de uma obra | +0,5 |
| Assistir mais de 25% | +1 |
| Adicionar aos favoritos | +3 |
| Assistir mais de 90% | +4 |
| Marcar como gostei | +5 |
| Avaliar com cinco estrelas | +5 |
| Assistir novamente | +3 |
| Marcar como não tenho interesse | -5 |

Os eventos devem ser deduplicados, limitados e agregados por usuário e obra. Marcos de progresso não precisam ser acumulados entre si; pode-se utilizar o maior marco atingido. Abandono não será considerado rejeição automática, e avaliações poderão substituir sinais explícitos anteriores para evitar dupla contagem. Poderá ser aplicado decaimento temporal aos interesses.

### V2 — filtragem colaborativa

Quando houver volume suficiente de interações, poderão ser avaliados algoritmos de vizinhança entre itens/usuários (similaridade por cosseno) e fatoração de matrizes. O sistema poderá sugerir obras que não compartilham os mesmos metadados, mas apresentam padrões de interesse semelhantes.

### V3 — recomendação híbrida

```mermaid
flowchart TD
    A[Preferências e histórico consentido] --> B[Perfil de interesse]
    B --> C[Similaridade de conteúdo]
    B --> D[Filtragem colaborativa]
    E[Curadoria e popularidade] --> F[Conjunto de candidatos]
    C --> F
    D --> F
    F --> G[Ranking por relevância]
    G --> H[Reordenação por diversidade e disponibilidade]
    H --> I[Recomendações personalizadas]
```

### Regras operacionais

- Recomendar somente obras publicadas e disponíveis no território aplicável.
- Para novos usuários, utilizar seleção editorial, interesses escolhidos voluntariamente e obras populares.
- Oferecer recomendações de obras semelhantes mesmo a visitantes anônimos, sem precisar rastrear sua identidade.
- Evitar repetição excessiva e garantir espaço para descobertas fora dos interesses predominantes.
- Reordenar sugestões para reduzir concentração por país, idioma, época, gênero ou popularidade; oferecer seções como “Explore outros cinemas”, “Novas produções” e “Fora do seu radar”, sem impor escolhas ao usuário.
- Priorizar obras não assistidas na seção de descobertas e separar a seção de continuidade.
- Exibir justificativas simples, como 'Porque você demonstrou interesse em cinema mudo'.
- Permitir desativação da personalização e exclusão do histórico.
- Executar cálculos em Java na V1, com consultas indexadas e possibilidade de pré-calcular similaridades conforme o catálogo crescer.

### Avaliação do algoritmo

Serão consideradas métricas de qualidade como Precision@K, Recall@K e NDCG@K, com divisão temporal de dados para evitar vazamento de informação. Também deverão ser avaliadas diversidade, cobertura do catálogo e exposição de produções independentes, contemporâneas e de cinematografias menos representadas. Medir a distribuição das impressões por país, região, idioma e década, considerando a composição e a disponibilidade legal do catálogo. O objetivo não é apenas maximizar horas assistidas.

O [MovieLens](https://grouplens.org/datasets/movielens/) poderá ser usado em experimentos isolados, observadas as condições de sua licença. Ele não substitui os dados e a avaliação do público real do CineAtlas.

## 13. Banco de dados

O PostgreSQL será a fonte principal de dados estruturados. A modelagem inicial é conceitual e será detalhada em um diagrama entidade-relacionamento e nas migrations do Flyway.

| Domínio | Entidades propostas |
| --- | --- |
| Identidade | `users`, `roles`, `user_preferences` |
| Catálogo | `works`, `seasons`, `episodes`, `playable_items`, `editions` |
| Classificação | `genres`, `people`, `credits`, `countries`, `artistic_movements`, `historical_contexts`, `tags` |
| Mídia | `video_assets`, `subtitles`, `processing_jobs` |
| Direitos | `licenses`, `license_evidence`, `rights_reviews` |
| Experiência | `watch_history`, `user_interactions`, `favorites`, `user_lists` |
| Recomendações | `recommendations` (quando necessário persistir resultados), `user_interest_profiles` |
| Museu | `exhibitions`, `collections`, `collection_items` |
| Produção independente | `producers`, `submissions` |
| Academia e comunidade | `academic_references`, `reviews`, `annotations`, `reports` |

### Relacionamentos conceituais

```mermaid
erDiagram
    WORK ||--o{ SEASON : possui
    SEASON ||--o{ EPISODE : agrupa
    WORK ||--o{ PLAYABLE_ITEM : disponibiliza
    EPISODE o|--o{ PLAYABLE_ITEM : corresponde
    PLAYABLE_ITEM ||--o{ EDITION : possui
    EDITION ||--o{ VIDEO_ASSET : inclui
    EDITION ||--o{ LICENSE : autoriza
    EDITION ||--o{ SUBTITLE : inclui
    WORK }o--o{ GENRE : classifica
    WORK }o--o{ ARTISTIC_MOVEMENT : relaciona
    WORK ||--o{ CREDIT : apresenta
    PERSON ||--o{ CREDIT : participa
    USER ||--o{ WATCH_HISTORY : registra
    PLAYABLE_ITEM ||--o{ WATCH_HISTORY : refere
    USER ||--o{ USER_INTERACTION : realiza
    WORK ||--o{ USER_INTERACTION : recebe
    USER ||--o{ REVIEW : escreve
    WORK ||--o{ REVIEW : recebe
    COLLECTION ||--o{ COLLECTION_ITEM : organiza
    WORK ||--o{ COLLECTION_ITEM : integra
```

A entidade `Work` representa a obra cultural; itens reproduzíveis representam um filme ou episódio; edições distinguem versões ou restaurações com mídias e direitos próprios. O detalhamento final deverá definir chaves, cardinalidades, unicidade, integridade referencial e tabelas associativas, incluindo a coerência entre episódio e obra.

A classificação geográfica deverá admitir múltiplos países por obra, idiomas originais e títulos alternativos (por exemplo, tabelas `work_countries`, `work_languages`, `work_titles`), períodos históricos e entidades políticas históricas como a URSS, sem confundi-las com territórios atuais de licenciamento. Índices e filtros devem distinguir origem da obra, idioma e disponibilidade territorial.

A busca inicial poderá utilizar recursos nativos do PostgreSQL, com índices e pesquisa textual; motores externos de busca só deverão ser introduzidos caso haja necessidade comprovada.

## 14. Integrações e APIs

As integrações ajudarão a descobrir obras e enriquecer seus metadados, não a presumir direitos de exibição. O catálogo público será alimentado por dados aprovados e persistidos localmente quando os termos da fonte permitirem.

| API | Utilização |
| --- | --- |
| [Internet Archive API](https://archive.org/services/docs/api/) | Descoberta de obras, metadados e arquivos autorizados |
| [TMDB API](https://developer.themoviedb.org/) | Metadados, elenco, diretores e imagens, de acordo com os termos de uso |
| [Wikimedia Commons API](https://commons.wikimedia.org/wiki/Commons:API) | Mídias abertas e informações de licença |
| [Wikidata](https://www.wikidata.org/wiki/Wikidata:Data_access) | Dados estruturados de pessoas, obras e contexto cultural |
| [Library of Congress API](https://www.loc.gov/apis/) | Registros de acervos culturais e históricos |
| [Crossref API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | Referências bibliográficas e DOI |
| [OpenAlex](https://docs.openalex.org/) | Descoberta de pesquisas e publicações acadêmicas |
| [YouTube Data API](https://developers.google.com/youtube/v3) | Descoberta ou incorporação quando autorizada; não extrair arquivos para re-hospedagem |

### Exemplo de contrato de integração (Java)

```java
public interface CatalogProvider {
    List<ExternalWorkDTO> search(String query);
    ExternalWorkDTO findById(String externalId);
}
```

Cada integração poderá implementar um adaptador próprio, como `InternetArchiveProvider` ou `TmdbProvider`, sem acoplar o catálogo ao formato de uma API específica. O código é ilustrativo; os DTOs, tratamento de erros e contratos serão definidos na implementação.

Exemplos de consulta ao Internet Archive:

```text
https://archive.org/advancedsearch.php?q=collection:feature_films&output=json&rows=50
https://archive.org/metadata/{identifier}
```

### Pipeline de importação

1. Buscar registros em uma fonte externa.
2. Normalizar os campos para um DTO interno e deduplicar por identificadores e metadados.
3. Criar uma obra pendente de revisão.
4. Verificar direitos, origem e condições da fonte.
5. Importar ou produzir mídias e metadados somente quando autorizado.
6. Realizar revisão editorial e técnica.
7. Publicar no catálogo próprio.

Os conectores deverão tratar limites de requisições, indisponibilidade, timeouts, credenciais e cache permitido. A indisponibilidade de uma API de descoberta não deve impedir a reprodução de um filme já hospedado e autorizado. A TMDB não fornece os filmes nem concede direitos de exibição; a utilização de seus metadados e imagens depende dos termos e atribuições aplicáveis.

## 15. Segurança, privacidade e acessibilidade

### Segurança e proteção de dados

- Spring Security com controle de acesso por papéis (`USER`, `PRODUCER`, `CURATOR`, `ADMIN`), conforme necessidade.
- Senhas com hash adaptativo; HTTPS; sessões ou tokens protegidos; CORS restritivo; proteção CSRF quando aplicável.
- Credenciais fora do Git e do código do Angular; uso de variáveis de ambiente e segredos no deploy.
- Validação de entradas, controle de taxa, limites para uploads e proteção contra importação de URLs arbitrárias (SSRF).
- Isolamento do FFmpeg, verificação de arquivos e logs de auditoria de operações administrativas.
- Backups do banco e dos documentos de direitos, com testes de restauração.
- Coleta mínima de dados de reprodução; transparência, exclusão, retenção limitada e desativação de personalização, conforme a LGPD e a base legal aplicável.
- Moderação, denúncia de conteúdo e prevenção de abusos na comunidade.

### Acessibilidade

- Navegação por teclado, foco visível e controles de player rotulados.
- Contraste adequado, textos alternativos, HTML semântico e compatibilidade com leitores de tela.
- Legendas, transcrições e audiodescrição sempre que disponíveis e autorizadas.
- Opção de movimento reduzido e ausência de reprodução automática de áudio.
- Interface responsiva e opção de qualidade reduzida para conexões limitadas.
- Avisos de conteúdo sensível e contexto editorial para registros históricos violentos.

Referências: [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) e [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/).

## 16. Infraestrutura e sustentabilidade

### Desenvolvimento e produção

| Ambiente | Proposta |
| --- | --- |
| Desenvolvimento | Angular, Spring Boot, PostgreSQL e armazenamento local com Docker Compose; FFmpeg e Nginx conforme necessidade. |
| Homologação | Ambiente de teste com dados e mídias autorizados, CI/CD e migrações automatizadas. |
| Produção inicial | Backend, banco de dados gerenciado ou em servidor, storage compatível com S3, distribuição de mídia, domínio próprio e TLS. |
| Evolução | CDN, cache, workers de processamento e componentes independentes quando a demanda justificar. |

### Dimensionamento indicativo

```text
Armazenamento (GB) = obras × duração em segundos × bitrate agregado em Mbps / 8.000
Tráfego mensal (GB) = usuários ativos × horas assistidas × 3.600 × bitrate médio em Mbps / 8.000
```

| Cenário | Hipóteses | Resultado aproximado |
| --- | --- | --- |
| Catálogo | 100 filmes de 90 minutos, variantes somando 4,5 Mbps | 304 GB em HLS |
| Audiência inicial | 1.000 usuários × 4 h/mês, bitrate médio de 1,5 Mbps | 2,7 TB/mês |
| Crescimento | 2.500 usuários × 12 h/mês, bitrate médio de 1,5 Mbps | 20,25 TB/mês |

Valores decimais simplificados, sem contar originais, backups, imagens, overhead, requisições ou variações de bitrate. Não representam uma previsão de demanda.

O [Cloudflare R2](https://developers.cloudflare.com/r2/pricing/) é uma alternativa a avaliar por não cobrar egress direto do R2, mas armazenamento, operações, eventuais outros serviços e infraestrutura continuam gerando custos. A decisão de hospedagem dependerá de testes, limites, termos e preços vigentes. O projeto deverá monitorar tráfego, custos por obra e falhas de reprodução.

### Sustentabilidade cultural e financeira

O acesso do público permanecerá gratuito como objetivo central. Possíveis fontes de manutenção incluem doações voluntárias, patrocínios culturais compatíveis com a identidade do projeto, editais, parcerias com universidades, cineclubes, instituições culturais e festivais. Cada modalidade deve respeitar as licenças das obras e não comprometer a independência da curadoria.

O modelo financeiro, a eventual formalização jurídica e as parcerias ainda deverão ser definidos. Nenhuma parceria mencionada neste documento está confirmada.

## 17. Organização da equipe

O projeto será desenvolvido inicialmente por duas pessoas. A distribuição abaixo é uma proposta que pode ser ajustada conforme as competências e interesses de ambos.

| Desenvolvedor A — Back-end e mídia | Desenvolvedor B — Front-end e experiência |
| --- | --- |
| Spring Boot e arquitetura modular | Angular e componentes |
| PostgreSQL e migrations | Design system e identidade de museu |
| Segurança e API REST | Navegação, catálogo e busca |
| Integrações externas | Player e controles de reprodução |
| Pipeline FFmpeg e armazenamento | Galerias, exposições e área acadêmica |
| Algoritmo de recomendação | Painel administrativo e experiência responsiva |
| Testes de backend | Testes de interface e acessibilidade |

Responsabilidades compartilhadas: decisões arquiteturais, documentação, curadoria, revisão de licenças, testes de integração, segurança, implantação e manutenção.

### Fluxo de trabalho sugerido

- Monorepositório com `backend`, `frontend`, `infrastructure` e `docs`.
- GitHub Issues e Projects para backlog, requisitos e organização das sprints.
- Branch principal protegida, branches curtas por tarefa e pull requests com revisão do outro desenvolvedor.
- Commits descritivos e convenção de nomes acordada, por exemplo Conventional Commits.
- CI com build, lint, testes e verificação de migrations; deploy automatizado após aprovação.
- Registro das decisões importantes em ADRs (Architecture Decision Records).
- Definition of Done: código revisado, testes pertinentes aprovados, documentação atualizada, segurança e acessibilidade verificadas conforme o escopo.

## 18. Roadmap e MVP

A prioridade é demonstrar primeiro o ciclo completo de uma obra: direitos verificados, cadastro, transcodificação, publicação e reprodução em um player com a identidade artística do projeto.

| Sprint | Foco | Entrega prevista |
| --- | --- | --- |
| 0 | Planejamento | Requisitos, design, arquitetura, política de direitos e protótipos |
| 1 | Infraestrutura | Spring Boot, Angular, PostgreSQL, Docker e CI inicial |
| 2 | Identidade | Cadastro, login, papéis e controles administrativos |
| 3 | Catálogo e direitos | Obras, metadados, busca, rascunhos e revisão de licenças |
| 4 | Streaming | Primeira obra autorizada reproduzida em player HLS próprio |
| 5 | Processamento | Pipeline FFmpeg, controle de jobs e mídias derivadas |
| 6 | Integrações | Internet Archive, TMDB e importação pendente de revisão |
| 7 | Experiência pessoal | Histórico, favoritos, progresso e legendas |
| 8 | Recomendação | Filtragem baseada em conteúdo e popularidade |
| 9 | Museu virtual | Galerias permanentes e primeira exposição temporária |
| 10 | Academia | Contextualizações e referências essenciais |
| 11 | Administração e qualidade | Curadoria, auditoria, denúncia, testes e acessibilidade |
| 12 | Publicação | Deploy, monitoramento, validação de direitos e lançamento |

Com sprints indicativas de duas semanas, o planejamento corresponde a cerca de seis meses, mas o prazo depende da disponibilidade da equipe, do acervo e da infraestrutura. As sprints não são compromissos fechados. Segurança, licenciamento e acessibilidade começam desde o início e continuam durante todo o desenvolvimento.

### Checklist do MVP

- [ ] Definir nome, identidade visual e requisitos essenciais.
- [ ] Configurar repositório, ambiente de desenvolvimento e CI.
- [ ] Implementar autenticação e permissões administrativas.
- [ ] Implementar cadastro, busca e filtros de obras.
- [ ] Criar gestão de licenças e aprovação editorial.
- [ ] Reproduzir uma obra autorizada em player próprio.
- [ ] Implementar pipeline FFmpeg e qualidade adaptativa HLS.
- [ ] Disponibilizar legendas autorizadas, quando existentes.
- [ ] Criar histórico, favoritos e continuidade de reprodução.
- [ ] Implementar recomendação V1 e opções de privacidade.
- [ ] Criar página inicial artística, galerias e ao menos uma exposição.
- [ ] Publicar contextualizações e referências iniciais.
- [ ] Selecionar e verificar 30 a 50 obras para lançamento, buscando diversidade de regiões, épocas e gêneros, incluindo obras contemporâneas autorizadas.
- [ ] Disponibilizar filtros por origem, idioma, época e gênero, com suporte a coproduções e títulos originais.
- [ ] Concluir testes, backups, monitoramento, acessibilidade e deploy público.

### Evoluções posteriores

- Portal completo de produtores independentes e mostras universitárias.
- Comunidade, críticas, listas públicas, cineclubes e revista cultural.
- Filtragem colaborativa, modelo híbrido e recomendação semântica.
- Anotações de estudo com marcação de tempo e citações ABNT.
- Integração acadêmica com Athenis, quando viável.
- Internacionalização e novos recursos de acessibilidade.
- Expansão do catálogo e parcerias culturais.
- Escalabilidade de mídia e processamento conforme métricas reais.

## 19. Desenvolvimento e execução local

> O projeto está em planejamento. Os comandos abaixo são um roteiro pretendido, não instruções validadas de um repositório já funcional. Esta seção deverá ser atualizada à medida que os arquivos forem criados.

### Pré-requisitos previstos

- JDK compatível com a versão escolhida do Spring Boot.
- Maven Wrapper ou ferramenta de build definida pela equipe.
- Node.js e npm compatíveis com a versão escolhida do Angular.
- Docker com Docker Compose.
- FFmpeg e FFprobe, disponíveis localmente ou em container.
- Git e uma IDE de preferência.

### Fluxo previsto

Após a criação do repositório e dos arquivos de infraestrutura:

```bash
# Executar na raiz do repositório
cp .env.example .env
# Configurar as variáveis de ambiente locais antes de iniciar
# Serviços previstos de banco e armazenamento
docker compose up -d

# Back-end
cd backend
./mvnw spring-boot:run

# Em outro terminal, a partir da raiz do repositório
cd frontend
npm ci
npm start
```

No Windows, utilizar os comandos equivalentes, como `Copy-Item .env.example .env` no PowerShell e `.\mvnw.cmd spring-boot:run`. Os nomes de serviços, portas e scripts deverão ser documentados no momento da implementação. `npm ci` pressupõe que o `package-lock.json` já exista e esteja versionado.

### Variáveis de ambiente previstas

```dotenv
DB_URL=jdbc:postgresql://localhost:5432/cineatlas
DB_USERNAME=local_user
DB_PASSWORD=replace_me
MEDIA_STORAGE_ENDPOINT=http://localhost:9000
MEDIA_STORAGE_BUCKET=cineatlas-media
MEDIA_STORAGE_ACCESS_KEY=replace_me
MEDIA_STORAGE_SECRET_KEY=replace_me
TMDB_API_TOKEN=
```

Somente valores fictícios deverão ser registrados no `.env.example`. Nunca versionar credenciais reais. As configurações de autenticação, CORS e ambiente de produção serão definidas separadamente.

### Testes previstos

- Testes unitários de regras de catálogo, licenciamento e pontuação de recomendação.
- Testes de integração com PostgreSQL e validação da arquitetura modular.
- Testes de API, autorização, publicação e expiração de direitos.
- Testes de reprodução HLS, qualidade adaptativa, legendas, retomada e comportamento em conexões lentas.
- Testes do Angular e fluxos ponta a ponta.
- Testes de acessibilidade, segurança de uploads, recuperação de backups e desempenho.

## 20. Referências e plataformas de inspiração

### Referências culturais e de produto

| Plataforma | Aspecto a estudar |
| --- | --- |
| [Libreflix](https://libreflix.org/) | Streaming aberto, colaboração e cinema independente |
| [MUBI](https://mubi.com/) | Curadoria especializada, identidade cinéfila e revista editorial |
| [Kanopy](https://www.kanopy.com/) | Cinema e educação, acesso por instituições participantes |
| [Itaú Cultural Play](https://www.itauculturalplay.com.br/) | Curadoria e democratização do cinema brasileiro |
| [Tela Brasil](https://www.gov.br/pt-br/servicos/assistir-a-obras-audiovisuais-brasileiras-na-plataforma-tela-brasil) | Acesso público ao audiovisual nacional |
| [Curta na Escola](https://curtanaescola.org.br/) | Utilização pedagógica de obras audiovisuais |
| [Open Culture](https://www.openculture.com/freemoviesonline) | Curadoria de recursos culturais e educacionais |
| [National Film Board of Canada](https://www.nfb.ca/) | Documentários, animações e recursos de estudo |
| [Cinemateca Brasileira](https://cinemateca.org.br/) | Preservação da memória audiovisual |
| [Letterboxd](https://letterboxd.com/) | Críticas, listas e comunidade cinematográfica |
| [Netflix](https://www.netflix.com/) | Experiência de navegação, reprodução e descoberta de conteúdo |

As referências são fontes de inspiração, não parceiras confirmadas, nem autorização para copiar seus acervos, marcas, código ou interfaces. A disponibilidade dos serviços pode mudar.

### Documentação técnica

- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Spring Modulith](https://docs.spring.io/spring-modulith/reference/index.html)
- [Spring Security](https://docs.spring.io/spring-security/reference/index.html)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Angular](https://angular.dev/)
- [FFmpeg — formatos e HLS](https://ffmpeg.org/ffmpeg-formats.html)
- [HLS.js](https://github.com/video-dev/hls.js)
- [Docker Compose](https://docs.docker.com/compose/)
- [Nginx](https://nginx.org/en/docs/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/)
- [Google — Recommendation Systems](https://developers.google.com/machine-learning/recommendation)
- [MovieLens](https://grouplens.org/datasets/movielens/)
- [pgvector](https://github.com/pgvector/pgvector)
- [Creative Commons](https://creativecommons.org/)

## 21. Contribuições e licenciamento do software

A plataforma pretende incentivar a colaboração de desenvolvedores, curadores, pesquisadores, professores, tradutores e artistas. O modelo de governança, o processo de contribuição pública e a licença do código ainda deverão ser aprovados pela equipe.

A licença do software será independente das licenças das obras audiovisuais, imagens, legendas, ensaios e demais conteúdos. Publicar o código no GitHub não significa autorizar automaticamente sua reutilização, e a gratuidade da plataforma não significa que todas as obras sejam de domínio público.

Antes de receber contribuições externas, o repositório deverá definir arquivos como `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` e `SECURITY.md`, além das políticas de privacidade, termos de utilização, direitos autorais e moderação.

## 22. Manifesto

O cinema é mais do que entretenimento. É memória, expressão, conhecimento e uma das formas pelas quais a humanidade registra sua existência.

Acreditamos que a arte e a cultura devem ser acessíveis a todos, independentemente de suas condições econômicas ou localização geográfica.

O CineAtlas nasce com o propósito de preservar, compartilhar e celebrar o patrimônio audiovisual, oferecendo um espaço de descoberta para cinéfilos, estudantes, pesquisadores, artistas e todos aqueles que desejam compreender o mundo através das imagens.

Queremos que cada visita seja uma experiência: atravessar épocas e fronteiras, conhecer diferentes sociedades, descobrir novas perspectivas e contemplar a arte em suas múltiplas formas. O cinema não pertence a uma única nação, idioma, época ou tradição. Preservamos o passado, celebramos o presente e abrimos espaço para os artistas do futuro. Também acreditamos no direito de simplesmente desfrutar de uma boa história, sem exigir formação acadêmica ou repertório cinéfilo.

Não somos apenas uma plataforma para assistir a filmes. Somos um espaço para conhecer, refletir e experimentar a arte.

> A tecnologia é a infraestrutura; a cultura é a essência.

---

**CineAtlas — Cinema, cultura e conhecimento ao alcance de todos.**
