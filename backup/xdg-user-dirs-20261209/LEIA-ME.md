# Backup: pastas do usuário (xdg-user-dirs) — 09 dez 2026

Cópia dos arquivos como estavam antes da mudança para o jeito padrão do
xdg-user-dirs (nomes em inglês no user-dirs.defaults, traduzidos para o
idioma do usuário no primeiro login). Esta pasta não entra no pacote.

| Arquivo | O que fazia | O que mudou |
|---|---|---|
| etc/xdg/user-dirs.defaults | nomes das pastas fixos em português | voltou aos nomes em inglês do xdg-user-dirs; em pt_BR as pastas saem com os mesmos nomes de antes |
| etc/skel/.config/gtk-3.0/bookmarks | favoritos do gerenciador de arquivos, em português, com \_\_HOME\_\_ | removido: o xdg-user-dirs-gtk-update cria os favoritos no idioma do usuário |
| etc/profile.d/voidbr-base-config-change-gtk-bookmarks.sh | trocava \_\_HOME\_\_ pelo home real nos favoritos | removido junto com o bookmarks |
| etc/skel/Área de trabalho/void-install.desktop | atalho do instalador na área de trabalho do live | removido: o voidbr-live-desktop (autostart) põe o atalho na pasta Desktop do idioma, só no live |
| usr/bin/startxfce-void | criava "Área de trabalho" e copiava o atalho no live | passou a chamar o voidbr-live-desktop |
| usr/share/applications/void-install.desktop | nome só em português | ganhou nome nas 10 línguas |
