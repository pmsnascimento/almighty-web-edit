English: [README.md](README.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Logótipo do Almighty Web Edit"></p>

# Almighty Web Edit

**Editar o texto de qualquer página aberta no navegador.** Uma pequena extensão para Opera e Chrome coloca a página em modo de edição. As alterações ficam no navegador e perdem-se ao recarregar.

Opera e Chrome · Sem conta · Sem nuvem

## Capturas de ecrã

![Edição de um título numa página de demonstração](docs/screenshots/pt/edit.png)

![O separador Estado](docs/screenshots/pt/status.png)

![O separador Definições](docs/screenshots/pt/settings.png)

## O que resolve

Experimentar um novo título, verificar um nome comprido num layout ou corrigir uma gralha antes de uma captura de ecrã é demorado com as ferramentas de programador. Um clique transforma a página num editor.

## Como funciona

1. O ícone ou **Alt+Shift+E** liga a edição.
2. Um selo azul `ON` mostra que a edição está ativa.
3. Um clique em qualquer texto permite escrever nele.
4. Um segundo clique no ícone ou no atalho desliga a edição.
5. Recarregar a página repõe o original.

## Funcionalidades

- **Um clique.** O ícone da barra ou o atalho liga e desliga a edição.
- **Selo ON.** Estado visível do modo de edição.
- **Molduras.** Os iframes da mesma origem mudam juntamente com a página.
- **Nada guardado.** As alterações desaparecem ao recarregar.
- **Monitorização.** Registo e gráfico de recursos, com opção de desligar.
- **Comunicar problemas.** Dados privados removidos do texto, com pré-visualização antes do envio.

## Privacidade e dados

A extensão atua apenas na página ativa (permissão `activeTab`). O conteúdo da página nunca é guardado nem enviado. Definições, contagens de utilização e registo ficam no navegador. O único pedido de rede é a verificação de atualizações (GitHub), ao abrir o separador Sobre ou com **Procurar agora**, sem credenciais nem cookies. Apenas verifica: nada é descarregado nem instalado. Para desligar: Sobre > **Procura automática**. Sem análises nem scripts de conteúdo.

## Idiomas

A interface está em ficheiros de idioma simples. Qualquer pessoa pode adicionar um idioma em falta sem alterar a aplicação. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Obter

- Descarregar: [versão mais recente](https://github.com/pmsnascimento/almighty-web-edit/releases/latest) (`almighty-web-edit-opera.zip` ou `almighty-web-edit-chrome.zip`).
- Manual: [Português](docs/manual.pt.md) · [English](docs/manual.md)
- Início rápido: descompactar para uma pasta permanente, carregar como extensão descompactada na página de extensões em modo de programador e clicar no ícone.

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

Manifest V3 · JavaScript · Permissões `activeTab` e `scripting` · Sem scripts de conteúdo
