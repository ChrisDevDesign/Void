<p align="center">
  <img src="icon-void.png" alt="Void" width="96" height="96" />
</p>

<h1 align="center">Void</h1>

<p align="center">
  Um aplicativo independente de comunicação com canais, voz e tela compartilhada — simples no dia a dia, estruturado para equipes.
</p>

<p align="center">
  <a href="https://github.com/ChrisDevDesign/Void/releases/latest">
    <strong>⬇ Baixar a versão mais recente</strong>
  </a>
</p>

<p align="center">
  <a href="https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.exe"><strong>Windows (.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.AppImage"><strong>Linux (.AppImage)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ChrisDevDesign/Void/releases">Todas as versões</a>
</p>

---

O **Void** nasceu de uma vontade simples: criar um aplicativo próprio para conversar e entrar em chamadas de voz do dia a dia, leve e com uma experiência desenhada do zero. Com o tempo, o projeto ganhou canais, temas visuais e recursos que abriram uma pergunta maior — *por que a mesma facilidade de navegar por canais e entrar em call não poderia funcionar também no trabalho?*

Hoje, o Void evoluiu para unir essa navegação familiar e direta com uma estrutura mais profissional, pensada para empresas, projetos e equipes que querem encontrar as pessoas e conversas certas sem burocracia.

- **Aplicativo independente:** feito do zero para Windows e Linux — não é mod e não altera nenhum outro programa instalado.
- **Comunicação completa:** servidores, canais de texto e voz, mensagens diretas e compartilhamento de tela em até 60 FPS com áudio.
- **Pensado para equipes:** participantes organizados por área de atuação, perfis profissionais e controle de permissões.
- **Visual cuidado:** temas exclusivos e leitura pensada para conforto durante horas de uso.
- **Atualizações automáticas:** depois de instalar, o próprio aplicativo avisa e aplica novas versões.

## Downloads (v0.6.5 Beta)

| Sistema | Download direto | Formato |
| --- | --- | --- |
| **Windows (x64)** | [Void-0.6.5-Beta-Setup.exe](https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.exe) | Instalador `.exe` |
| **Linux (x64)** | [Void-0.6.5-Beta-Setup.AppImage](https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.AppImage) | `AppImage` |
| **Verificação** | [SHA256SUMS.txt](https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/SHA256SUMS.txt) | Checksums SHA-256 |

## Começar a usar em 4 passos

1. **Baixe o instalador** do seu sistema nos links acima (**Windows** ou **Linux**).
2. **Instale e abra o Void** (veja abaixo as instruções rápidas de cada sistema).
3. **Crie sua conta ou faça login** para acessar seus espaços.
4. **Entre nos canais, converse por voz ou compartilhe sua tela** — pronto!

## Sumário

- [Windows](#windows)
- [Linux](#linux)
- [Atualizações](#atualizações)
- [Verificação de integridade](#verificação-de-integridade-opcional)

---

## Windows

1. Baixe o instalador [Void-0.6.5-Beta-Setup.exe](https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.exe) (ou acesse a [última release](https://github.com/ChrisDevDesign/Void/releases/latest)).
2. Execute o arquivo baixado.
3. Como o instalador ainda está em beta sem certificado comercial, o Windows SmartScreen pode exibir um aviso — clique em **Mais informações** → **Executar assim mesmo**.
4. A instalação é rápida e o Void abre automaticamente ao finalizar.

## Linux

Compatível com distribuições Linux de 64 bits (x64) via `AppImage`:

1. Baixe o arquivo [Void-0.6.5-Beta-Setup.AppImage](https://github.com/ChrisDevDesign/Void/releases/download/v0.6.5/Void-0.6.5-Beta-Setup.AppImage).
2. Dê permissão de execução e abra o aplicativo:

```bash
chmod +x Void-0.6.5-Beta-Setup.AppImage
./Void-0.6.5-Beta-Setup.AppImage
```

> **Dica (Ubuntu / Debian recentes):** se o sistema informar ausência do FUSE ao abrir o AppImage, instale o `libfuse2` (ou `libfuse2t64` no Ubuntu 24.04+) ou rode com `./Void-0.6.5-Beta-Setup.AppImage --appimage-extract-and-run`.

## Atualizações

- **Windows:** o próprio aplicativo verifica e instala atualizações automaticamente.
- **Linux:** mantenha o arquivo `.AppImage` e abra o Void diretamente por ele para continuar recebendo atualizações automáticas.

## Verificação de integridade (opcional)

Cada release acompanha o arquivo `SHA256SUMS.txt` caso queira conferir os instaladores antes de executar:

**Windows (PowerShell):**
```powershell
Get-FileHash .\Void-*-Beta-Setup.exe -Algorithm SHA256
```

**Linux:**
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

> Quer saber mais sobre a história e o design do projeto? Confira o case em [christianbj.com/void](https://christianbj.com/void).
>
> Este repositório distribui **apenas os instaladores oficiais compilados** do Void. O código-fonte é privado — consulte [LICENSE](./LICENSE).
