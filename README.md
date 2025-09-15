# dotfiles

個人的な設定を全てまとめる
今後PCを購入した際に同じように設定を行えるように説明を記載する

## Alacritty
~/.config/alacritty/ 配下に設定を記載する

## KarabinerElemens
1. karabinerElements をインストール [https://karabiner-elements.pqrs.org](URL)
2. mv ~/.config/karabiner ~/.config/karabiner_org && ln -s ~/.config/karabiner ~/dotfiles/karabiner
3. 設定を再リロード

- メモ
    - karabinerElementsの設定ファイルは ~/.config/karabiner/配下にまとまっている。


## tmux

1. tmux をインストール [参考URL](https://wiki.archlinux.jp/index.php/Tmux)
2. ln -s ~/.tmux.conf ~/dotfiles/.tmux.conf

~/.tmux.confの設定をここに記載する
