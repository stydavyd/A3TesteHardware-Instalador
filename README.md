# A3 Teste de Hardware — instalador

Programa da **A3 Informática** (Mercado Público de Mangabeira, João Pessoa/PB) que testa o hardware do computador e gera o laudo técnico em PDF.

## Baixar

**[⬇ Baixar a versão mais nova](https://github.com/stydavyd/A3TesteHardware-Instalador/raw/main/A3TesteHardware.zip)**

1. Extraia o `A3TesteHardware.zip` numa pasta (ou no pendrive).
2. Abra o `A3TesteHardware.exe` (ele pede para rodar como administrador).

Os programas de teste (CPU-Z, GPU-Z, Prime95, FurMark etc.) são baixados pelo próprio programa, na página **Programas**.

## Atualização automática

A partir da versão 2.18 não é preciso baixar de novo: ao abrir, o programa lê o `versao.txt` deste repositório, mostra as novidades e se atualiza sozinho. Para procurar na hora, clique em **Versão** embaixo do menu. As configurações (`ferramentas.ini`) e os laudos continuam como estão.

Versão publicada agora e novidades: [versao.txt](versao.txt). Versões anteriores ficam no histórico deste repositório.

## Componentes de terceiros incluídos

- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0) e suas bibliotecas (HidSharp, DiskInfoToolkit, RAMSPDToolkit, System.*), na pasta `sensores`
- [PawnIO](https://pawnio.eu/) (instalador do driver usado pelos sensores)
- [memtest_vulkan](https://github.com/GpuZelenograd/memtest_vulkan) (zlib)

O código-fonte do A3 Teste de Hardware não é público.
