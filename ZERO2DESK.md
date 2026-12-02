# zero2desk

Cliente de acesso remoto da **Zero2 Soluções**, baseado no [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.3.

- Já vem ligado ao servidor próprio da Zero2 (`desk.zero2solucoes.com.br`) e à chave pública dele; não usa os servidores públicos do RustDesk.
- Nome, ícones e textos do executável trocados para zero2desk. Por ter outro nome, o programa se trata como "cliente personalizado" e não puxa atualizações do RustDesk oficial.
- Mudanças em relação ao RustDesk: `libs/hbb_common` aponta para [carlos-campelo/zero2desk-hbb_common](https://github.com/carlos-campelo/zero2desk-hbb_common) (nome do app, servidor e chave em `src/config.rs`), ícones em `res/` e `flutter/`, textos em `Cargo.toml` e `flutter/windows/runner/Runner.rc`, título da janela em `flutter/lib/desktop/widgets/tabbar_widget.dart` e o workflow `.github/workflows/zero2desk-windows.yml`.
- O empacotador do instalador (`libs/portable/Cargo.toml`) também leva o nome zero2desk, e o executável interno se chama `zero2desk.exe`.

## Compilar (Windows x64)

GitHub > Actions > **zero2desk Windows** > *Run workflow*. O instalador sai como artefato `zero2desk-<versão>-x86_64.exe`.

## Licença

Como o RustDesk, este código é distribuído sob a **GNU AGPL-3.0** (veja `LICENCE`). RustDesk é marca da Purslane Tech Pte. Ltd.; o zero2desk não é afiliado ao projeto RustDesk.
