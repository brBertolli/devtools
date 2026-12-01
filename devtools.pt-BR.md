# DevTools

[English](devtools.md) | **Português**

Guia para adicionar um DevTools a qualquer projeto web. Ele define quando o DevTools
aparece, como se comporta e quais ferramentas pode oferecer. Não depende de linguagem,
framework ou identidade visual.

Para ver o resultado, abra o [exemplo funcional](example/devtools.pt-BR.html) no navegador. Ele
não precisa de instalação nem de internet.

## Como usar este guia

1. Copie para a documentação do projeto, em uma mesma pasta, este guia, a pasta `example/`
   e o arquivo `LICENSE`. Assim, os links do exemplo e as imagens continuam funcionando.
   Se copiar só um idioma, remova o link para o outro no topo do guia.
2. Siga as etapas de [Como adaptar a um projeto](#como-adaptar-a-um-projeto).
3. Registre as escolhas do projeto em outro arquivo e mantenha este guia genérico.

Cada regra tem um destes níveis:

- **Obrigatório:** faz parte do DevTools em todos os projetos.
- **Recomendado:** é o padrão. O projeto pode mudar, desde que registre o motivo.
- **Opcional:** depende das necessidades do projeto.

## Visão geral

O DevTools dá acesso rápido aos recursos de desenvolvimento sem atrapalhar o uso da tela.
Ele tem três partes:

| Parte | O que faz |
|---|---|
| **Ícone** | Uma aba discreta na parte de baixo da lateral direita |
| **Menu** | Um painel que se estica a partir da aba com o hover e tem no máximo 5 itens |
| **Hub de Desenvolvimento** | Página que reúne as ferramentas |

![Ícone discreto na parte de baixo da lateral direita de uma tela comum](example/images/pt-BR/01-icon.png)

## Quando o DevTools aparece

As condições abaixo são **obrigatórias**:

1. O projeto está no ambiente local.
2. O usuário está autenticado, **se o projeto tiver login**.

Em projetos com login, as duas condições valem juntas. Em projetos sem login, como um site
institucional, basta o ambiente local.

| Projeto | Ambiente local | Usuário autenticado | Ícone | Rotas do Hub |
|---|---|---|---|---|
| Com login | Sim | Sim | Aparece | Abrem |
| Com login | Sim | Não | Não aparece | Não abrem |
| Sem login | Sim | Não se aplica | Aparece | Abrem |
| Qualquer um | Não | Qualquer situação | Não existe | Não existem |

| Regra | Nível |
|---|---|
| Em projetos com login, qualquer usuário autenticado tem acesso, sem conferir permissões | Obrigatório |
| O acesso continua quando um usuário entra na conta de outro, se o projeto tiver esse recurso | Obrigatório |
| O ícone aparece em todas as telas, inclusive nas públicas, nos rascunhos e no Hub | Obrigatório |
| Só uma configuração explícita no servidor identifica o ambiente local | Recomendado |
| Se essa configuração não existir ou for inválida, o DevTools fica indisponível | Recomendado |

Se o projeto tiver login, as telas públicas também exigem autenticação para mostrar o ícone.

### Como identificar o ambiente local

Use uma configuração do servidor, como `APP_ENV=local`. Não confie só no endereço
digitado: um projeto pode usar `localhost`, `127.0.0.1`, um subdomínio ou um domínio de
desenvolvimento, e todos podem apontar para o ambiente local.

Também não use apenas o tipo de build. Uma build de produção pode rodar na máquina local,
e uma build de desenvolvimento pode ser publicada por engano.

### O que conta como projeto com login

Se qualquer parte do projeto tiver login, ele é um **projeto com login**. Por exemplo, um
site público com uma área administrativa exige autenticação para mostrar o DevTools em
qualquer tela. **(Recomendado)**

O tipo de projeto é uma definição fixa. Não use a falta de uma sessão para concluir que o
projeto não tem login, porque isso liberaria o DevTools para quem ainda não entrou.
**(Recomendado)**

## Segurança

Como não há verificação de permissões, o ambiente local e a autenticação são as únicas
barreiras. Em projetos sem login, **o ambiente local é a única barreira**. Esconder o ícone
no navegador **não protege** as rotas.

Um site estático não tem um servidor da aplicação para conferir o acesso. Nesse caso, inclua
o DevTools e o Hub só no servidor de desenvolvimento e deixe os dois fora da versão
publicada. Esses arquivos não podem ser enviados ao servidor público, nem mesmo ocultos.

| Regra | Nível |
|---|---|
| O servidor confere as condições do projeto em todas as rotas do Hub, inclusive nas que executam ações | Obrigatório, exceto em sites estáticos |
| Em sites estáticos, a versão publicada não inclui o DevTools nem o Hub | Obrigatório |
| O servidor informa à página se o DevTools está disponível, e o navegador não decide sozinho | Obrigatório, exceto em sites estáticos |
| As rotas do Hub só são registradas no ambiente local; nos outros, o endereço resulta em 404 | Recomendado |
| Em projetos com login, uma página do Hub leva à tela de entrada quando o usuário não está autenticado | Recomendado |
| A publicação falha se o servidor de destino estiver configurado como local | Recomendado, principalmente em projetos sem login |
| Em projetos sem login, o servidor local só aceita conexões da própria máquina | Recomendado |
| Nenhuma ferramenta mostra senhas, tokens, chaves ou variáveis de ambiente | Recomendado |
| O ambiente local usa dados fictícios, sem cópias de dados reais | Recomendado |
| Serviços auxiliares, como a caixa de e-mails de teste, só aceitam conexões da máquina local | Recomendado |

Em projetos com login, uma ferramenta que permite entrar como outro usuário sem senha
funciona antes da autenticação. Ela contraria a segunda condição e não faz parte deste guia.

## Ícone

| Regra | Nível |
|---|---|
| Fica discreto, na lateral direita da página | Obrigatório |
| Fica na parte de baixo da tela, e não no meio da altura | Obrigatório |
| Tem um nome que leitores de tela conseguem anunciar | Recomendado |
| Usa o símbolo `</>` | Recomendado |
| A base fica a 20% da borda inferior, ou seja, a 4/5 da altura da tela | Recomendado |
| É uma aba de 32 × 24 px encostada na borda, com os cantos esquerdos arredondados | Recomendado |
| Usa cores neutras e 50% de opacidade em repouso | Recomendado |
| Fica totalmente visível com foco ou com o menu aberto | Recomendado |
| Fica abaixo de modais e gavetas | Recomendado |
| Não cobre botões nem conteúdo importante | Recomendado |
| Não aparece na impressão | Recomendado |

Se o ícone cobrir algo importante, ajuste a altura, mas mantenha-o na parte de baixo da
tela. Em telas estreitas, outra opção é aumentar a margem lateral do conteúdo.

## Menu

![Menu aberto a partir da aba, com quatro itens](example/images/pt-BR/02-menu.png)

### Conteúdo

| Regra | Nível |
|---|---|
| Tem no máximo 5 itens | Obrigatório |
| Leva ao Hub de Desenvolvimento e às suas ferramentas | Obrigatório |
| A Página Inicial do Hub ocupa o primeiro lugar | Recomendado |
| Um item só aparece quando a página dele existe | Recomendado |
| O item da página atual fica destacado | Recomendado |
| Com 5 itens, uma nova ferramenta entra só no Hub ou substitui um item do menu | Recomendado |

Lista sugerida, que muda conforme as ferramentas do projeto:

| Lugar | Item | Rota sugerida |
|---|---|---|
| 1 | Página Inicial | `/dev` |
| 2 | Guia de Estilos | `/dev/styleguide` |
| 3 | Rascunhos | `/dev/drafts` |
| 4 | Comunicação | `/dev/communication` |
| 5 | Livre | Definida pelo projeto |

Adapte os nomes e as rotas ao idioma e aos padrões do projeto.

### Link da página atual

O menu termina com um link entre a página oficial e o rascunho dela. O texto é a rota da
página oficial, como `/pedidos`, seguida de um ícone.

| Página aberta | Para onde o link leva | Ícone |
|---|---|---|
| Oficial, com rascunho | Rascunho da mesma página | Lápis |
| Rascunho, com página oficial | Página oficial | Seta |
| Sem página correspondente | O link não aparece | — |

| Regra | Nível |
|---|---|
| O link fica no fim do menu, depois dos itens | Obrigatório |
| O texto é a rota da página oficial, nos dois sentidos | Recomendado |
| O nome para leitores de tela e a dica dizem se o link abre o rascunho ou a página oficial | Recomendado |
| O servidor informa a página correspondente, e o navegador não tenta adivinhar o endereço | Recomendado |
| O link mantém os parâmetros da rota, como o número em `/pedidos/123`, mas não leva a busca nem a âncora do endereço | Recomendado |
| Uma rota longa é cortada com reticências | Recomendado |

Esse link muda conforme a página e **não conta** no limite de 5 itens. Em projetos com
login, ele também só aparece para quem está autenticado. Por isso, na tela de entrada, quem
ainda não entrou não vê o link.

### Comportamento

Abrir com o hover é **obrigatório**. Os outros comportamentos são **recomendados**:

| Ação | Resultado |
|---|---|
| Passar o mouse no ícone | Abre o menu, e a aba desliza junto com ele |
| Levar o mouse do ícone até os itens | Mantém o menu aberto |
| Tirar o mouse do DevTools | Fecha depois de 200 ms, se o menu não estiver fixado nem tiver um item em foco |
| Clicar no ícone | Fixa o menu aberto; se ele já estiver fixado, fecha |
| Clicar no painel durante a abertura | Fixa o menu aberto, sem acionar nenhum item |
| Tocar no ícone | Funciona como o clique, sem depender do hover |
| Pressionar Enter ou Espaço no ícone | Funciona como o clique |
| Pressionar Tab com o menu aberto | Passa pelos itens, na ordem |
| Levar o foco para fora do DevTools | Fecha o menu |
| Pressionar Esc | Fecha o menu; se o foco estava no DevTools, ele volta para o ícone |
| Clicar ou tocar fora | Fecha o menu |
| Escolher um item | Abre a página e fecha o menu |

### Abertura e fechamento

A aba e o painel funcionam como uma peça só. Estas regras são **recomendadas**:

1. **Fechado:** o painel fica recortado atrás da aba. Ele não aparece, não recebe cliques
   nem foco e não bloqueia a página.
2. **Abertura:** o recorte se estica para a esquerda e para cima, em 320 ms. A base e a
   lateral direita do painel não saem do lugar.
3. **Aba:** desliza para a esquerda junto com o painel, em 280 ms. Ela para do lado de fora
   do canto inferior esquerdo, que é reto para a aba e o painel parecerem um bloco só.
4. **Conteúdo:** começa a aparecer depois de 200 ms. O título entra primeiro e a lista,
   50 ms depois.
5. **Fechamento:** o conteúdo some primeiro, em 100 ms. Em seguida, o painel volta para
   trás da aba em 200 ms. A aba começa a voltar depois de 60 ms e leva 280 ms.

A abertura usa a curva `cubic-bezier(0.2, 0.8, 0.2, 1)`, que começa rápida e termina suave.

![Etapas da abertura: aba em repouso, painel se esticando e conteúdo aparecendo](example/images/pt-BR/08-opening.png)

**Evite cliques acidentais.** A aba se desloca ao abrir, e um item do menu pode parar
embaixo do mouse. Por isso, os itens só aceitam cliques depois de 320 ms, quando o painel
termina de abrir. A espera vale mesmo sem animação e não afeta o teclado.

### Aparência

Todas as regras desta tabela são **recomendadas**:

| Característica | Padrão |
|---|---|
| Posição | Encostado na borda direita e alinhado à base inicial da aba; cresce para cima |
| Largura do painel | 224 px, ou menos se a tela for estreita |
| Altura | Acompanha o conteúdo e deixa pelo menos 16 px livres no topo da tela; se não couber, tem rolagem interna |
| Cantos | Só o superior esquerdo é arredondado |
| Itens | No mínimo 32 px de altura, com um ícone neutro de 16 px |
| Animação | Segue as etapas acima; desativada para quem prefere menos movimento |
| Temas | Acompanha os temas do projeto |
| Foco | Sempre visível |

![Menu aberto no tema escuro](example/images/pt-BR/03-menu-dark.png)

Em telas estreitas, o menu abre com um toque e não ultrapassa a largura da tela:

![Menu aberto em uma tela de celular](example/images/pt-BR/07-phone.png)

### Acessibilidade

Estas regras são **recomendadas**:

- O ícone é um `<button>`, com `aria-expanded` e `aria-controls`.
- O menu é uma lista de links dentro de `<nav>`. Não use `role="menu"`, que exige outro
  comportamento de teclado.
- Com o menu fechado, os itens não recebem foco.
- O item da página atual usa `aria-current="page"`.
- Os textos têm contraste de pelo menos 4,5:1.

## Hub de Desenvolvimento

![Hub com um cartão para cada ferramenta](example/images/pt-BR/04-hub.png)

| Regra | Nível |
|---|---|
| Reúne as ferramentas de desenvolvimento do projeto | Obrigatório |
| Mostra um cartão por ferramenta, com nome e uma frase sobre o que ela faz | Recomendado |
| Cada ferramenta abre na própria página | Recomendado |
| Serviços externos ao projeto abrem em uma nova aba | Recomendado |

### Ferramentas

| Ferramenta | Para que serve | Nível |
|---|---|---|
| Guia de Estilos | Consultar cores, componentes e padrões de tela | Recomendado |
| Rascunhos | Avaliar telas antes de implementá-las | Recomendado |
| Páginas de erro | Ver cada erro sem precisar provocá-lo | Recomendado |
| Caixa de e-mails de teste | Ler os e-mails enviados em desenvolvimento | Recomendado, se o projeto enviar e-mails |
| Comunicação | Disparar notificações de teste | Opcional |

A caixa de e-mails de teste pode usar um serviço como o Mailpit. O projeto pode ter outras
ferramentas, desde que cada uma tenha uma [ficha](#ficha-de-uma-ferramenta).

### Guia de Estilos

- Mostra os componentes reais do projeto, com suas variações e estados. **(Recomendado)**
- Todo componente reutilizável novo entra no guia. **(Recomendado)**

### Rascunhos

![Rascunho com o painel de configuração aberto em cima, à esquerda, e o DevTools recolhido embaixo, à direita](example/images/pt-BR/05-draft.png)

Se o projeto tiver rascunhos configuráveis:

| Regra | Nível |
|---|---|
| A configuração do rascunho fica em outro painel, com formato diferente do DevTools | Obrigatório |
| O ícone do painel fica em cima, na lateral esquerda | Obrigatório |
| O painel fecha ao sair dele | Obrigatório |
| As listas de opções têm altura máxima e rolagem interna | Obrigatório |
| O painel tem sempre o mesmo tamanho; espaços cinza ocupam os lugares sem opção | Obrigatório |
| Em telas estreitas, a visualização de computador não está disponível | Obrigatório |
| O ícone do DevTools continua visível no rascunho | Obrigatório |
| Os dois painéis têm símbolos e posições diferentes e não cobrem um ao outro | Recomendado |
| O rascunho usa dados fictícios e não grava nada no sistema | Recomendado |

#### Painel do rascunho

O painel abre a partir de um segundo ícone, que só aparece nos rascunhos. Ficar em
cima, na lateral esquerda, e fechar ao sair são regras **obrigatórias**. A altura exata e
as outras regras desta tabela são **recomendadas**:

| Característica | DevTools | Painel do rascunho |
|---|---|---|
| Para que serve | Ir para as ferramentas | Configurar o rascunho aberto |
| Onde aparece | Em todas as telas | Só nos rascunhos |
| Lado | Direito | Esquerdo |
| Altura | Embaixo, com a base a 20% da borda inferior | Em cima, com o topo a 20% da borda superior |
| Símbolo | `</>` | Controles de ajuste |
| Como abre | Hover, clique, toque ou teclado | Clique, toque ou teclado, mas não com o hover |
| Direção da abertura | Para a esquerda e para cima | Para a direita e para baixo |
| Como fecha | Ao sair dele, se não estiver fixado, ou pelas outras ações da seção [Comportamento](#comportamento) | Ao sair dele ou pelas outras ações abaixo; não pode ser fixado |

O painel do rascunho fecha quando:

- o mouse sai dele, depois de 200 ms; se o mouse voltar antes, ele continua aberto;
- a pessoa clica ou toca fora dele;
- o foco do teclado vai para fora dele;
- a pessoa clica no ícone, pressiona Esc, abre o DevTools ou sai do rascunho.

Outros comportamentos:

- Clicar em uma opção não fecha o painel. As escolhas continuam valendo depois que ele fecha.
- Se a última ação foi no teclado e o foco está no painel, ele continua aberto, mesmo que o
  mouse saia. Isso evita que ele feche enquanto a pessoa digita. Se a última ação foi com o
  mouse, ele fecha ao sair.
- Guarde qual foi a última ação. Não use só `:focus-visible`: um campo de texto tem esse
  estado até quando é clicado com o mouse.
- Se Esc fechar o painel com o foco dentro dele, o foco volta para o ícone.
- Só um dos dois painéis fica aberto por vez.
- A animação, a largura e a proteção contra cliques acidentais seguem as regras do DevTools.

O painel aberto pode cobrir o título ou o início do conteúdo. Essa área volta a aparecer
quando ele fecha.

#### Opções do painel

Os grupos aparecem nesta ordem. A ordem e os controles são **recomendados**:

| Grupo | O que muda | Controle |
|---|---|---|
| Dispositivo | Largura do rascunho: computador ou celular | Ícones |
| Tema | Tema claro ou escuro, só no rascunho | Ícones |
| Layout | Estrutura da página | Combobox com busca |
| Dados | Conteúdo fictício, como lista cheia, vazia, carregando ou com erro | Combobox com busca |
| Variações | Versões visuais da página | Lista vertical |

Dispositivo e Tema ficam lado a lado. Cada ícone tem uma dica e um nome para leitores de
tela. O projeto pode acrescentar outros grupos. **(Opcional)**

#### Tamanho fixo e listas

O painel tem o mesmo tamanho em todos os rascunhos do projeto, seja qual for a quantidade
de opções. O limite de altura, a rolagem interna e os espaços cinza são **obrigatórios**. As
medidas e os outros detalhes são **recomendados**:

- A lista de variações tem **5 espaços** de 32 px, separados por 4 px. O projeto pode usar 4,
  desde que use o mesmo número em todos os rascunhos.
- Se faltarem opções, espaços cinza completam a lista. Por exemplo, 3 variações deixam 2
  espaços cinza. Eles não recebem clique nem foco, e leitores de tela os ignoram.
- Se houver mais opções que espaços, a lista rola por dentro. Um número ao lado do nome do
  grupo mostra o total de opções.
- Quando o painel abre, a lista mostra a opção escolhida.
- Um nome longo é cortado com reticências, e a dica mostra o nome completo.
- Um grupo sem opções continua no painel. O combobox fica desativado, com o texto "Sem opções
  neste rascunho", e a lista mostra só espaços cinza.
- A lista do combobox abre por cima dos outros grupos, sem mudar o tamanho do painel. Ela
  mostra até 5 itens por vez e rola por dentro.

Com as medidas deste guia e uma linha de auxiliares, o painel tem cerca de 224 × 500 px. Sem
auxiliares, tem cerca de 468 px de altura. Se a tela for baixa e ele não
couber, o painel inteiro tem rolagem interna.

#### Combobox

![Combobox de dados filtrando as opções durante a digitação](example/images/pt-BR/09-draft-search.png)

Estas regras são **recomendadas**:

- A lista é filtrada a cada letra. A busca ignora maiúsculas e acentos.
- Sem resultados, aparece "Nenhuma opção encontrada", e a escolha atual não muda.
- As setas para cima e para baixo percorrem a lista, e Enter escolhe o item destacado.
- O primeiro Esc fecha só a lista. O segundo fecha o painel.
- Se a pessoa sair sem escolher, o campo volta a mostrar a opção atual.
- A lista fica dentro do painel. Não use o `<select>` do navegador: a lista dele pode abrir
  fora do painel e fazê-lo fechar durante a escolha.
- O campo usa `role="combobox"`, e a lista usa `role="listbox"`, com itens `role="option"`.
  `aria-expanded`, `aria-controls` e `aria-activedescendant` mantêm leitores de tela
  informados.
- Em telas de toque, o texto do campo tem pelo menos 16 px. Assim, alguns navegadores não
  aplicam zoom ao tocar nele.

#### Telas estreitas

![Painel no celular, com um espaço cinza no lugar do ícone de computador](example/images/pt-BR/10-draft-phone.png)

Um celular não tem largura para mostrar a visualização de computador. Não oferecer essa
opção em telas estreitas é **obrigatório**. Os outros detalhes são **recomendados**:

- Com menos de **768 px** de largura, a opção Computador não aparece, e o rascunho usa a
  visualização de celular.
- A regra considera a largura disponível, não o tipo de aparelho. Por isso, ela também vale
  para uma janela estreita no computador.
- Um espaço cinza ocupa o lugar do ícone, e o painel mantém o tamanho.
- A escolha anterior fica guardada. Se a largura voltar a ser suficiente, a opção reaparece
  com essa escolha. Isso também vale ao girar o aparelho ou mudar o tamanho da janela.

#### Auxiliares

Os auxiliares são atalhos personalizados para testar o rascunho. Eles são **opcionais**:
cada sistema define os seus, conforme a necessidade do ambiente. Um sistema pode não ter
nenhum. Nesse caso, a linha de auxiliares não aparece.

Se houver auxiliares, estas regras são **recomendadas**:

- Eles ficam em uma linha no **fim do painel**, depois de todos os grupos, **alinhados à
  direita**.
- Cada um é só um ícone de 16 px em uma área de 28 × 28 px, sem texto, borda nem fundo.
- Os ícones usam uma cor neutra e só ganham destaque com o hover ou o foco.
- Cada ícone tem uma dica e um nome para leitores de tela, como "Emitir toast".
- Os auxiliares não gravam nada no sistema.
- Todos os rascunhos do projeto usam os mesmos auxiliares, para manter o tamanho do painel.

O exemplo tem dois auxiliares, só para ilustrar:

- **Emitir toast:** mostra um aviso rápido de teste na tela.
- **Restaurar opções:** volta às opções iniciais do rascunho.

Testes de e-mail, sino e outros avisos completos ficam na ferramenta Comunicação.

### Páginas de erro

- Mostra as páginas de erro reais do projeto, como 403, 404, 500 e 503. **(Recomendado)**
- Para mostrar uma página, não é preciso provocar uma falha no sistema. **(Recomendado)**

### Comunicação

![Comunicação depois do disparo de um aviso global de teste](example/images/pt-BR/06-communication.png)

A ferramenta dispara notificações de teste na hora, sem esperar o evento real. Por exemplo,
ela mostra um aviso de vencimento sem que nada tenha vencido. Inclua apenas os tipos que o
projeto usa, como aviso na tela, aviso global, sino, e-mail ou notificação no celular.

Se o projeto adotar a ferramenta, estas regras são **recomendadas**:

- O aviso só aparece para quem fez o disparo.
- O e-mail vai sempre para a caixa de teste, nunca para um endereço real.
- A notificação no celular vai só para um aparelho de teste.
- O conteúdo é fictício e identificado como teste.
- O disparo não altera os dados que causariam o aviso real.

### Ficha de uma ferramenta

Antes de desenvolver uma ferramenta nova, preencha esta ficha no arquivo do projeto.
**(Recomendado)**

| Campo | O que informar |
|---|---|
| Nome e objetivo | O que a ferramenta resolve |
| Rota | Onde ela abre |
| Dados | Quais dados usa e de onde eles vêm |
| Ações | Se só consulta ou também altera algo |
| Riscos | O que pode dar errado e como evitar |
| Menu | Se ocupa um dos 5 lugares |

O acesso não entra na ficha, porque segue a mesma regra em todas as ferramentas.

## Como adaptar a um projeto

### 1. Ligue as condições de acesso

Crie uma única verificação no servidor e use o mesmo resultado no ícone e nas rotas. A
lógica é esta, em qualquer linguagem:

```text
Projeto com login:  disponível = ambiente configurado como "local" E usuário autenticado
Projeto sem login:  disponível = ambiente configurado como "local"
```

Use só a linha que corresponde ao projeto. Se um projeto sem login passar a ter login, mude
a verificação antes de publicar a novidade.

| Tecnologia | Ambiente local | Autenticação, se houver login |
|---|---|---|
| Laravel | `app()->environment('local')` | Middleware `auth` |
| Next.js | Variável lida só no servidor, como `APP_ENV === "local"` | Sessão conferida no servidor |
| Site estático | DevTools incluído só no servidor de desenvolvimento | Não se aplica |
| Outros | Configuração equivalente, lida no servidor | Verificação de sessão do projeto |

No Next.js, não use só `NODE_ENV`, porque ele indica o tipo de execução ou build. Também não
use uma variável `NEXT_PUBLIC_`, que fica disponível no navegador.

### 2. Registre as rotas do Hub

Proteja todas as rotas, inclusive as que recebem ações. Confira se as rotas não existem
fora do ambiente local. Em um site estático, confira também se os arquivos do DevTools e do
Hub não estão na versão publicada.

### 3. Monte o DevTools uma única vez

Coloque o componente na estrutura comum a todas as telas. Se houver mais de uma estrutura,
como área pública e administração, inclua o DevTools em todas, sem repetir o ícone. Se o
projeto tiver login, remova o ícone quando o usuário sair da conta, sem esperar que a página
seja recarregada.

### 4. Defina as ferramentas e o menu

Escolha as ferramentas do Hub e até 5 itens para o menu. Use esta estrutura como referência:

```json
{
  "title": "Desenvolvimento",
  "maxItems": 5,
  "closeDelay": 200,
  "readyDelay": 320,
  "items": [
    { "label": "Página Inicial", "href": "/dev", "icon": "home" },
    { "label": "Guia de Estilos", "href": "/dev/styleguide", "icon": "styles" },
    { "label": "Rascunhos", "href": "/dev/drafts", "icon": "drafts" },
    { "label": "Comunicação", "href": "/dev/communication", "icon": "message" }
  ],
  "pages": [
    { "path": "/pedidos", "official": "/pedidos", "draft": "/dev/drafts/pedidos" }
  ]
}
```

`closeDelay` é a espera antes de fechar. `readyDelay` é a espera antes de os itens aceitarem
cliques e deve ser igual a `--dt-open`. Os dois valores são em milissegundos.
`pages` liga cada página oficial ao rascunho dela; envie ao navegador só a página atual.

A configuração do painel do rascunho fica em `DRAFT`, no exemplo. `slots` define os espaços
das listas, `groups` define os grupos e as opções, `minWidth` define a largura mínima de uma
opção, e `helpers` define os auxiliares. Com
`helpers` vazio, a linha de auxiliares não aparece.

### 5. Aplique a identidade do projeto

No exemplo, a aparência usa os tokens `--dt-*`. Ligue cada um ao token equivalente do
projeto, nos temas claro e escuro:

| Token | O que controla |
|---|---|
| `--dt-surface` | Fundo do ícone e do menu |
| `--dt-text` | Texto principal |
| `--dt-muted` | Ícone em repouso e ícones dos itens |
| `--dt-border` | Bordas |
| `--dt-hover` | Fundo no hover |
| `--dt-focus` | Contorno do foco |
| `--dt-radius` | Arredondamento |
| `--dt-font` | Fonte |
| `--dt-z` | Camada do DevTools, abaixo de modais e gavetas |
| `--dt-bottom` | Distância entre a base do ícone e a borda inferior da tela |
| `--dt-tab-width` e `--dt-tab-height` | Tamanho do ícone |
| `--dt-menu-width` | Largura do painel do menu |
| `--dt-open` e `--dt-close` | Duração da abertura e do fechamento do painel |
| `--dt-ease` | Curva da animação |

Reaproveite os componentes do projeto quando eles atenderem às regras deste guia.

### 6. Registre as escolhas do projeto

Crie outro arquivo, como `devtools-nome-do-projeto.md`, com:

- se o projeto tem login e as condições de acesso usadas no código;
- as rotas e os itens do menu;
- as ferramentas escolhidas e suas fichas;
- as recomendações que mudaram e os motivos;
- as pendências e o histórico de decisões.

## Lista de verificação

### Obrigatório

- [ ] Em projetos com login, no ambiente local, o ícone aparece em todas as telas para
      qualquer usuário autenticado.
- [ ] Em projetos com login, no ambiente local, o ícone não aparece e as rotas do Hub não
      abrem para quem não está autenticado.
- [ ] Em projetos sem login, no ambiente local, o ícone aparece em todas as telas e as
      rotas do Hub abrem.
- [ ] Fora do ambiente local, o ícone e as rotas do Hub não existem.
- [ ] O servidor protege todas as rotas do Hub, inclusive as que executam ações. Em sites
      estáticos, a versão publicada não inclui o DevTools nem o Hub.
- [ ] Se o projeto permite entrar na conta de outro usuário, o DevTools continua disponível.
- [ ] O hover abre um menu com no máximo 5 itens, que leva ao Hub.
- [ ] O ícone fica na parte de baixo da lateral direita, e não no meio da altura.
- [ ] O menu termina com o link entre a página oficial e o rascunho dela. Sem página
      correspondente, o link não aparece.
- [ ] Se houver rascunhos configuráveis, o painel deles é separado, tem outro formato, abre
      a partir de um ícone em cima, na lateral esquerda, e fecha ao sair.
- [ ] O painel do rascunho tem sempre o mesmo tamanho, com poucas ou muitas opções.
- [ ] As listas têm altura máxima e rolagem interna, e espaços cinza completam o que falta.
- [ ] Em telas estreitas, a visualização de computador não está disponível.

### Recomendado

- [ ] Testes automatizados cobrem as combinações de acesso que se aplicam ao projeto.
- [ ] Sem a configuração de ambiente, o DevTools fica indisponível.
- [ ] A publicação falha se o servidor de destino estiver configurado como local.
- [ ] O menu funciona com mouse, toque e teclado.
- [ ] A aba e o painel abrem e fecham como uma peça só.
- [ ] Um clique rápido na aba não aciona um item do menu.
- [ ] O painel fechado não bloqueia cliques na página.
- [ ] O mouse vai do ícone até os itens sem que o menu feche.
- [ ] Se houver auxiliares, eles são ícones discretos, alinhados à direita, no fim do painel.
- [ ] O combobox filtra durante a digitação e funciona com mouse, toque e teclado.
- [ ] Clicar no combobox com o mouse não impede o painel de fechar ao sair.
- [ ] O ícone não cobre conteúdo importante, inclusive no celular.
- [ ] Os temas, o foco visível e a preferência por menos movimento funcionam.
- [ ] Nenhuma notificação de teste chega a pessoas reais.

## Sobre o exemplo

O [exemplo funcional](example/devtools.pt-BR.html) mostra o DevTools em uma aplicação fictícia.
Tudo fica em um único arquivo, e nada é enviado para fora da página.

- **Controles da demonstração:** as caixas do topo simulam o ambiente, o tipo de projeto e
  a autenticação. As listas ao lado mudam o tema e a
  quantidade de variações do rascunho. Esses controles não fazem parte do DevTools e foram ocultados nos
  prints.
- **O que reaproveitar:** os blocos marcados como **1. DEVTOOLS**, no CSS e no JavaScript,
  servem de referência para o componente. Os blocos **2. PAINEL DO RASCUNHO** e o HTML
  desse painel são opcionais. As cores `--dt-*` do tema escuro estão no bloco 3. O restante
  é só demonstração.
- **Limite:** o exemplo não tem servidor. Por isso, ele mostra o comportamento, mas **não
  implementa a segurança** exigida por este guia. Ele também usa endereços com `#` no lugar
  das rotas reais.
- **Caixa de e-mails:** no exemplo, ela é uma tela simulada e abre na mesma aba.

O exemplo e os prints também existem em inglês. Se o exemplo mudar, atualize as duas versões
e refaça os prints de `example/images/`. Se houver diferença entre
o exemplo e o texto, vale o texto.
