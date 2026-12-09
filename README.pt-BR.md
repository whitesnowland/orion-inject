# orion-inject

[English](./README.md) | [Português (PT-BR)](./README.pt-BR.md)

Uma ferramenta CLI leve para macOS que injeta um domínio ou URL diretamente na primeira guia em branco do [Orion Browser](https://kagi.com/orion/).

## Como Funciona

O `orion-inject` usa `osascript` (AppleScript) no macOS para inspecionar as guias da janela ativa do Orion em ordem (da esquerda para a direita):

1. Se nenhuma janela do Orion estiver aberta, ele cria uma nova janela com a URL informada (a menos que `--strict` esteja ativo).
2. Ele percorre as guias da janela ativa e injeta a URL na **primeira guia em branco** encontrada (`missing value`, URL vazia, `about:blank` ou páginas internas `orion://`).
3. Se nenhuma guia em branco for encontrada, ele abre uma nova guia no final da janela ativa com a URL informada (a menos que `--strict` esteja ativo).
4. Se o argumento não tiver protocolo (`http://` ou `https://`), `https://` é adicionado automaticamente.

## Requisitos

- **macOS**
- **Orion Browser** instalado
- **zsh** (shell padrão do macOS)
- **Permissão de Automação**: Na primeira execução, o macOS solicitará permissão para o terminal controlar o Orion (*Ajustes do Sistema > Privacidade e Segurança > Automação*).

## Instalação

1. Clone este repositório:

   ```bash
   git clone https://github.com/whitesnowland/orion-inject.git
   cd orion-inject
   ```

2. Copie o script para `~/.local/bin` e dê permissão de execução:

   ```bash
   mkdir -p ~/.local/bin
   cp orion-inject ~/.local/bin/orion-inject
   chmod +x ~/.local/bin/orion-inject
   ```

3. Garanta que `~/.local/bin` esteja no seu `PATH` (adicione ao `~/.zshrc`, se necessário):

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

## Uso

```text
Usage: orion-inject [OPTIONS] <domain-or-url>

Options:
  --strict    Fail with an error if no blank tab is found (do not open a new tab)
  -h, --help  Show this help message and exit
```

### Exemplos

Injetar um domínio na primeira guia em branco (adiciona `https://` automaticamente):

```bash
orion-inject example.com
```

Injetar uma URL completa:

```bash
orion-inject https://example.com/docs
```

Modo estrito (só injeta se já existir uma guia em branco; caso contrário, retorna erro):

```bash
orion-inject --strict example.com
```
