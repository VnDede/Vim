# Instalação e verificação

Debian/Ubuntu:

```sh
sudo apt update
sudo apt install vim
```

Fedora:

```sh
sudo dnf install vim-enhanced
```

Verifique a compilação com `vim --version`. `+python3` indica suporte à interface Python 3; `-python3` indica ausência desse suporte.

Dentro do Vim: `:echo has('python3')` retorna `1` quando disponível e `0` caso contrário.

Fontes: https://www.vim.org/download.php e `:help version`.