# Web Edit: manual do utilizador

O resumo está no [README](../README.pt.md). Existe também o [manual em inglês](manual.md).

## O que faz e como funciona
Um atalho de teclado ativa o modo de edição da página aberta, incluindo as suas molduras, e permite escrever diretamente no texto. As alterações existem apenas no navegador e perdem-se ao recarregar a página.

**Privacidade.** Só atua na página ativa (permissão `activeTab`) e não guarda nada. Nada é lido nem enviado. O único pedido de rede é a verificação de atualizações, que não envia credenciais nem cookies. Sem análises e sem scripts de conteúdo.

## Funcionalidades

- **Um clique.** Ícone da barra ou atalho do teclado liga a edição; repetir para desligar.
- **Selo `ON`.** Mostra que a edição está ativa.
- **Iframes.** Os iframes da mesma origem mudam juntos com a página.
- **Nada fica guardado.** As alterações ficam no navegador e desaparecem ao recarregar.
- **Limites.** Não cobre iframes de outra origem nem páginas internas do navegador (o navegador bloqueia-as).

## Instalação

1. Descarregar `almighty-web-edit-opera.zip` (Opera) ou `almighty-web-edit-chrome.zip` (Chrome) da [versão mais recente](https://github.com/pmsnascimento/almighty-web-edit/releases/latest) e descompactar para uma pasta permanente.
2. Abrir `opera://extensions` ou `chrome://extensions` e ligar o **Modo de programador**.
3. Escolher a opção de carregar uma extensão descompactada e indicar essa pasta.

## Como usar

1. Abrir a página a alterar.
2. Clicar no ícone do Web Edit ou carregar no atalho. Um selo azul `ON` mostra que a edição está ligada.
3. Clicar no texto e escrever. Os iframes da mesma origem ligam-se com a página.
4. Clicar no ícone ou carregar no atalho outra vez para desligar. Recarregar a página para voltar ao original.

O atalho sugerido é **Alt+Shift+E**. Se não ficar definido (outra extensão pode usá-lo), é possível definir um em `chrome://extensions/shortcuts` (Opera: `opera://extensions/shortcuts`).

![Editar um título numa página de demonstração](screenshots/pt/edit.png)

![O separador Estado](screenshots/pt/status.png)

## Definições

Clicar com o botão direito no ícone e escolher **Opções**. Separadores: Estado, Definições, Monitorização, Sobre. As **Definições** têm o tema e o interruptor da monitorização, e mostram o atalho. **Exportar definições** e **Importar definições** usam um ficheiro JSON.

![O separador Definições](screenshots/pt/settings.png)

## Monitorização

O separador **Monitorização** tem o registo (nível, tamanho do ficheiro, ficheiros a manter, retenção, copiar informação de diagnóstico) e um gráfico de recursos com os períodos ao vivo, 1 h, 24 h e 7 d. O código só é carregado quando o separador é aberto. O interruptor **Monitorização** (também nas Definições) pára a amostragem e a escrita do histórico; o histórico e o registo ficam.

- A memória é a memória JavaScript da janela aberta, não a do processo em segundo plano.
- O disco usado é a estimativa do navegador para os dados guardados. Os navegadores não dão às extensões valores de CPU nem de E/S de disco.
- O histórico grava-se depois de aberto o separador, enquanto a janela estiver aberta.
- Não há pasta de registos nem pasta de configuração.

![O separador Monitorização](screenshots/pt/monitoring.png)

## Idioma e atualizações

![O separador Sobre](screenshots/pt/about.png)

O **Sobre** tem a lista de idiomas, **Exportar inglês**, **Importar idioma** e a verificação de atualizações.

A extensão apenas procura atualizações: nada é descarregado nem instalado automaticamente e não há notificação.

- **Quando:** ao abrir o separador **Sobre** pela primeira vez, com **Procura automática** ligada (predefinição), e com **Procurar agora**. Não há procura em segundo plano.
- **O que é enviado:** um pedido à API pública de versões do GitHub (`api.github.com`), sem credenciais nem cookies. Como em qualquer pedido web, o GitHub vê o endereço IP.
- **Resultado:** a versão mais recente é indicada no separador e o botão **Obter** abre a página de versões no GitHub. Sem versão mais recente, o botão mostra **Atualizado**.
- **Desligar:** **Sobre** > **Atualizações** > **Procura automática**. **Procurar agora** continua a funcionar.
- **Para atualizar:** descarregar o novo zip, substituir os ficheiros na mesma pasta e recarregar a extensão na página de extensões. Manter a mesma pasta conserva as definições e os dados.

## Adicionar um idioma

1. No separador **Sobre**, escolher **Exportar inglês**. É guardado o ficheiro `en.json`.
2. Traduzir os textos, mantendo todas as chaves, sem acrescentar outras. Definir `_code` (por exemplo `fr` ou `x-meu`) e `_name` (o nome mostrado na lista).
3. Escolher **Importar idioma** e indicar o ficheiro (JSON, até 1 MB). O idioma fica selecionado e guardado no armazenamento da extensão. Um código novo acrescenta um idioma. O nome do ficheiro é livre; um ficheiro sem `_code` recebe o nome do código, como `fr.json`.

As traduções podem ser enviadas através de Issues.

## Comunicar um problema

O **Sobre** tem **Comunicar um problema**. A pré-visualização é exatamente o que sai: endereços, caminhos, emails, chaves e dados parecidos são removidos. **Guardar zip** descarrega-o, **Copiar** copia-o e **Abrir pedido** abre um pedido novo com o tipo e a descrição preenchidos; o zip é anexado lá manualmente. Depois de um erro inesperado, o arranque seguinte mostra o formulário uma vez.

Nenhum dado é recolhido nem enviado sem um clique explícito: sem telemetria, sem envios automáticos ou em segundo plano. As exceções são o que for configurado pelo utilizador e a verificação de atualizações, que pode ser desligada.

Os **Registos** levam a última sessão (desde o arranque do navegador), as últimas 24 horas (por defeito) ou os últimos 7 dias, até 2 MB de texto. **Adicionar** anexa capturas de ecrã ou outros ficheiros escolhidos manualmente (no máximo 5 ficheiros e 10 MB no total; nomes inseguros são recusados). Os nomes são limpos, mas o conteúdo **não é censurado**; vai só para o zip.

![O formulário Comunicar um problema](screenshots/pt/report.png)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
