# ============================================================
# Brewfile（共通）— 全Macに導入。 `make brew` で一括インストール
# ============================================================

# --- tap ---
tap "supabase/tap"               # Supabase CLI 用
tap "domt4/autoupdate"           # brew 自動更新（formula無し。`brew autoupdate start` で有効化）

# --- CLI ---
brew "asdf"                      # 言語バージョン管理（node等）
brew "supabase/tap/supabase"     # Supabase CLI
brew "git"
brew "gh"                        # GitHub CLI
brew "ghq"                       # リポジトリ管理
brew "fzf"                       # あいまい検索
brew "ripgrep"                   # 高速grep
brew "fd"                        # 高速find
brew "bat"                       # cat の強化版
brew "eza"                       # ls の強化版
brew "zoxide"                    # 学習する cd（z <部分名> でジャンプ）
brew "direnv"                    # ディレクトリ毎の環境変数を .envrc で自動ロード
brew "jq"                        # JSON操作
brew "tree"
brew "tldr"                      # 簡易man
brew "git-delta"                 # git diff の見やすい表示
brew "lazygit"                   # git の TUI（対話的ステージ/rebase/cherry-pick）
brew "yazi"                      # ターミナルのファイラー（`y` で開き、q で閉じるとそのフォルダへ移動）
brew "poppler"                   # yazi で PDF をプレビューする
brew "sevenzip"                  # yazi で zip などの中身をプレビューする
brew "resvg"                     # yazi で SVG をプレビューする
brew "ast-grep"                  # コードの形で検索・置換する grep（コメントや文字列は引っかからない）
brew "tmux"
brew "vim"                       # `vi` の実体。TERM_EDITOR の予備（nvim が無いとき）。設定は ~/.vim/common.vim を Neovim と共有
brew "neovim"                    # エディタ（共通設定は ~/.vim/common.vim を Vim と共有）
brew "tree-sitter-cli"           # nvim-treesitter がパーサーのビルドに使う
brew "starship"                  # プロンプト
brew "zsh-autosuggestions"
brew "zsh-completions"
brew "zsh-syntax-highlighting"
brew "act"                       # GitHub Actions ローカル実行
brew "ffmpeg"                    # 動画変換（画面収録 .mov → .mp4 圧縮など）
brew "git-town"                  # gitブランチ運用補助
# mysql はホスト直インストールを廃止し、各プロジェクトで Docker のコンテナとして起動する
brew "uv"                        # Python パッケージ/バージョン管理
brew "stow"                      # dotfiles シンボリックリンク管理
brew "gitleaks"                  # 秘密検出（pre-commitで使用）
brew "shellcheck"                # シェルスクリプトの静的解析（CIでも使用）

# --- 言語サーバ（Claude Code の *-lsp プラグインが PATH から起動する）---
# プラグイン側はバイナリを入れてくれないため、ここで必ず入れること。
brew "typescript-language-server" # typescript-lsp プラグインが使う
brew "pyright"                   # pyright-lsp プラグインが使う（pyright-langserver を提供）
brew "basedpyright"              # Neovim の Python LSP（pyright + Pylance 相当の機能）
brew "vscode-langservers-extracted" # Neovim の eslint / JSON LSP（vscode-eslint-language-server など）
brew "yaml-language-server"      # Neovim の YAML LSP

# --- GUI（cask）---
cask "iterm2"
cask "cmux"                      # AIエージェント並行作業向けターミナル（Ghosttyベース）
cask "zed"
cask "visual-studio-code"        # GUIエディタ（zed と併用。関数の $GUI_EDITOR 既定）
cask "docker-desktop"            # 旧トークン docker からリネーム
cask "dbeaver-community"
cask "postman"
cask "chatgpt"
cask "claude"
cask "slack"
cask "notion"                    # 仕様書・タスク・日報（Claude Code からは MCP で読む）
cask "figma"
cask "drawio"
cask "deepl"
cask "raycast"
cask "appcleaner"
cask "imageoptim"

# --- Mac App Store（mas 経由。App Store にサインインしておくこと）---
# ※ brew の cask "flow" は getflow.com のタスク管理ソフトで別物。ポモドーロの Flow は App Store 専用
brew "mas"                       # Mac App Store CLI
mas "Flow", id: 1423210932       # ポモドーロタイマー（Yugen GmbH）

# --- フォント（starshipのアイコン表示に必要）---
cask "font-hack-nerd-font"
cask "font-jetbrains-mono-nerd-font"
