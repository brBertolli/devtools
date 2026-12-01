# DevTools

[English](README.md) | **Português**

Um guia para adicionar a qualquer projeto web um pequeno menu de DevTools, que só existe no
ambiente local. Ele não depende de linguagem, framework ou identidade visual.

Uma aba discreta fica na parte de baixo da lateral direita de todas as telas. Com o hover,
um menu com até 5 itens se estica a partir dela. Os itens levam a um Hub de
Desenvolvimento, com ferramentas como guia de estilos, rascunhos e notificações de teste.

![Menu do DevTools aberto a partir da aba](example/images/pt-BR/02-menu.png)

No fim do menu, um link leva da página oficial ao rascunho dela, e do rascunho à página
oficial. O link só aparece quando existe uma página correspondente.

Os rascunhos também podem ter um painel de configuração, na lateral esquerda. Ele muda o
dispositivo, o tema, o layout, os dados e a variação da tela, sem mudar de tamanho.

![Painel de configuração do rascunho aberto na lateral esquerda](example/images/pt-BR/05-draft.png)

Este repositório tem um guia e um exemplo funcional. Ele não é um pacote para instalar: você
cria o DevTools no seu projeto seguindo as regras do guia.

## Quando ele aparece

| Projeto | Ambiente local | Usuário autenticado | DevTools |
|---|---|---|---|
| Com login | Sim | Sim | Disponível |
| Com login | Sim | Não | Indisponível |
| Sem login | Sim | Não se aplica | Disponível |
| Qualquer um | Não | Qualquer situação | Não existe |

> [!IMPORTANT]
> Esconder o ícone não protege o Hub. O servidor precisa conferir o acesso em todas as
> rotas do Hub. Em sites estáticos, o DevTools e o Hub precisam ficar fora da versão
> publicada.

## Como começar

1. Baixe ou clone este repositório.
2. Abra `example/devtools.pt-BR.html` no navegador. Não é preciso instalar nada nem ter
   internet.
3. Leia o [guia](devtools.pt-BR.md) e siga as etapas de
   [Como adaptar a um projeto](devtools.pt-BR.md#como-adaptar-a-um-projeto).
4. Use a [lista de verificação](devtools.pt-BR.md#lista-de-verificação) para revisar o
   resultado.

O exemplo não tem servidor. Ele mostra o comportamento do DevTools, mas não implementa a
segurança exigida pelo guia.

## O que está incluído

| Conteúdo | Inglês | Português |
|---|---|---|
| Guia | [devtools.md](devtools.md) | [devtools.pt-BR.md](devtools.pt-BR.md) |
| Exemplo funcional | [devtools.html](example/devtools.html) | [devtools.pt-BR.html](example/devtools.pt-BR.html) |
| Prints | [images/en](example/images/en) | [images/pt-BR](example/images/pt-BR) |

No GitHub, os links dos exemplos mostram o código. Para ver um exemplo funcionando, abra no
navegador o arquivo que você baixou.

## Licença

Disponível sob a [licença MIT](LICENSE). Você pode usar, modificar e distribuir este
material. Inclua o aviso de autoria e a licença em todas as cópias ou partes substanciais.
