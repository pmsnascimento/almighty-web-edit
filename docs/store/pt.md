# Almighty Web Edit: ficha da loja

## Resumo

Mudar o texto de qualquer página no navegador, para ver como fica. Nada é guardado: recarregar repõe a página.

## Descrição

Para experimentar um título novo, ver como um nome comprido fica num desenho de página ou corrigir uma gralha antes de uma captura de ecrã, abrir as ferramentas de programador é demorado. O Web Edit transforma a página num editor com um clique: basta clicar no texto e escrever.

Funcionalidades

- Um clique no ícone da barra liga a edição e outro clique desliga-a.
- Atalho de teclado: é sugerido Alt+Shift+E. Se o navegador não o atribuir, é possível escolher um na página de atalhos de extensões.
- Um selo azul ON mostra que a edição está ativa.
- As molduras do mesmo site mudam em conjunto com a página.
- Português europeu e inglês. É possível importar outras línguas a partir de um ficheiro.

A saber

- As alterações existem apenas no navegador e desaparecem ao recarregar.
- Não é possível editar molduras de outro site nem páginas internas do navegador.

Privacidade

- Nada corre numa página antes de um clique no ícone ou do uso do atalho.
- Sem estatísticas de utilização e sem conta.
- As definições, as contagens de utilização e um registo de mensagens fixas ficam no navegador. Endereços e conteúdo das páginas nunca são guardados.
- O único pedido de rede é a procura de uma versão nova. Consulta a API pública de versões do GitHub ao abrir o separador Sobre (pode ser desligada) ou com Procurar agora, sem chaves de acesso nem cookies. Apenas procura: nada é descarregado nem instalado automaticamente. Desliga-se em Sobre > Atualizações > Procura automática.
- Um relatório de problema só sai quando é enviado pelo utilizador. Endereços, caminhos, emails e chaves são removidos do texto e há uma pré-visualização antes. Os ficheiros anexados não são alterados.

## Justificação das permissões

### activeTab

Permite o acesso ao separador atual apenas depois de um clique no ícone ou do uso do atalho. Não há acesso a outros separadores nem a outros sites.

### scripting

Liga ou desliga a edição nesse separador e nas suas molduras do mesmo site.

## Novidades

### Versão 0.9.3

- Dois cliques rápidos no ícone passam a ligar e depois desligar a edição.
- Dados guardados danificados já não impedem as contagens do estado, o registo nem o relatório de problemas.
- A verificação de atualizações desiste ao fim de 10 segundos.
- O relatório de problemas também remove valores escritos como senha ou palavra-chave.

### Versão 0.9.2

- O atalho de teclado passa a ser descrito como sugerido: o navegador pode não o atribuir.
- Os textos em português passam a usar uma forma impessoal.

### Versão 0.9.1

- Novo separador Estado, com o estado atual, contadores e quadros de resumo.
- Campos numéricos melhorados, com botões próprios, roda do rato e setas do teclado.
- Botões do mesmo tamanho, interruptores nas opções de ligar e desligar e cores e dicas atualizadas.
- O separador Sobre passa a ter uma só ligação para as outras aplicações.
