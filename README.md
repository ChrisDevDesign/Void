<p align="center">
  <img src="icon-void.png" alt="Void" width="96" height="96" />
</p>

<h1 align="center">Void</h1>

<p align="center">
  Repositório oficial de distribuição dos instaladores do <strong>Void</strong> para Windows e Linux.
</p>

<p align="center">
  <a href="https://github.com/ChrisDevDesign/Void/releases/latest">
    <strong>Baixar a versão mais recente (Windows e Linux)</strong>
  </a>
</p>

---

## Downloads

Acesse a página da última versão publicada para baixar o instalador do seu sistema:

- **Última versão:** https://github.com/ChrisDevDesign/Void/releases/latest
- **Todas as versões:** https://github.com/ChrisDevDesign/Void/releases

| Sistema | Arquivo | Formato |
| --- | --- | --- |
| Windows (x64) | `Void-<versão>-Beta-Setup.exe` | Instalador `.exe` |
| Linux (x64) | `Void-<versão>-Beta-Setup.AppImage` | `AppImage` |
| Verificação | `SHA256SUMS.txt` | Checksums SHA-256 |

---

## Como instalar

### Windows
1. Baixe o arquivo `Void-<versão>-Beta-Setup.exe` na [última release](https://github.com/ChrisDevDesign/Void/releases/latest).
2. Execute o instalador.
3. Caso o Windows SmartScreen exiba um aviso por ser um instalador sem certificado pago, clique em **Mais informações** → **Executar assim mesmo**.
4. Após instalado, o aplicativo verifica e aplica atualizações automaticamente.

### Linux (AppImage)
1. Baixe o arquivo `Void-<versão>-Beta-Setup.AppImage` na [última release](https://github.com/ChrisDevDesign/Void/releases/latest).
2. Dê permissão de execução e abra o aplicativo:

```bash
chmod +x Void-*-Beta-Setup.AppImage
./Void-*-Beta-Setup.AppImage
```

> **Dica (Ubuntu / Debian recentes):** se o AppImage acusar falta do FUSE, instale `libfuse2` (ex.: `sudo apt install libfuse2`) ou execute com `--appimage-extract-and-run`.
> Para manter as atualizações automáticas funcionando no Linux, execute sempre diretamente pelo arquivo `.AppImage`.

---

## Verificação de integridade (opcional)

Cada release inclui o arquivo `SHA256SUMS.txt`.

**Windows (PowerShell):**
```powershell
Get-FileHash .\Void-*-Beta-Setup.exe -Algorithm SHA256
```

**Linux:**
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Aviso

Este repositório contém **apenas os instaladores oficiais compilados** do Void. O código-fonte não é distribuído publicamente. Consulte o arquivo [LICENSE](./LICENSE) para mais informações.
