# Guias de automação da InterACTI

Dois guias interativos em português para quem cria fluxos de atendimento na InterACTI.

| Guia | O que você pode fazer |
| --- | --- |
| [Variáveis do sistema](index.html) | Pesquisar 136 variáveis em 15 categorias, consultar a função de cada uma e copiar o código com as chaves. |
| [Chamar API Externa](api-externa.html) | Configurar uma requisição, mapear valores, simular respostas e consultar 22 exemplos JSON de mensagens e ações. |

## Como abrir

O GitHub exibe o código dos arquivos HTML. Para usar os guias, baixe o repositório em **Code → Download ZIP**, extraia os arquivos e abra **index.html** no navegador. Mantenha os dois HTML na mesma pasta para navegar entre eles.

As páginas incluem estilos, scripts e logotipo. Não exigem instalação, servidor, banco de dados ou chave de API. Mantenha o JavaScript habilitado.

## Primeiro exercício

1. No catálogo, procure por **first_name** e copie `{{first_name}}`. Em um fluxo de teste, escreva “Olá, {{first_name}}!” e confira a mensagem com um contato de exemplo.
2. Abra **Chamar API Externa** e vá ao simulador. No cenário 200, altere o valor de `pedido.status` para “chegou à transportadora” e clique em **Simular**.
3. Selecione o cenário 404. A mensagem deve pedir a confirmação do número, sem repetir o status anterior.
4. Na biblioteca, procure por **WhatsApp** e expanda o exemplo para consultar o JSON.

## Antes de integrar um sistema real

O simulador processa dados localmente. Ele não envia requisições nem valida as credenciais da sua integração. Use apenas dados fictícios. Os endereços, IDs e valores do guia são ilustrativos.

Para uma API que já devolve dados, use o mapeamento de resposta. Se você controla o servidor e quer que ele defina mensagens e ações, consulte a seção de conteúdo dinâmico. Teste a integração em homologação. Nunca salve tokens ou dados de clientes nos arquivos deste projeto.

## Hospedagem e manutenção

Para disponibilizar os guias em um site, publique os dois arquivos na mesma pasta de uma hospedagem estática via HTTPS. Use **index.html** como página inicial. Após alterações, verifique os links entre páginas, a busca, os botões de cópia e os cenários do simulador no celular e no computador.
