# Brewfile — the shared formula set for all my Macs.
# Apply:   brew bundle --file ~/Documents/mac-setup/Brewfile
# Verify:  brew bundle check --file ~/Documents/mac-setup/Brewfile
# Only top-level formulae are listed; dependencies come along automatically.

# ── core / pinned ──────────────────────────────────────────────
brew "python@3.14"   # pinned shell python (HOMEBREW_PYTHON in .zshrc), venv ~/venvs/v
brew "libtorrent-rasterbar"   # Python bindings for `torrent` (built for Homebrew's default python3)
brew "gsl"           # ROOT dependency
brew "pkgconf"
brew "cmake"
brew "make"
brew "ninja"

# ── physics stack ──────────────────────────────────────────────
# Geant4, remage, BxDecay0 and their deps come from pixi (conda-forge) — see pixi/.
brew "root"          # CERN ROOT (PyROOT, bacon2Data)
brew "opencascade"   # pyg4ometry CAD import: its pyoce extensions in ~/venvs/v link this
brew "pixi"          # pixi/remage (remage 1.1, HDF5/LH5) + pixi/geant4 (Geant4 11.4 Qt, ROOT, compilers)

# ── python / jupyter ───────────────────────────────────────────
brew "pipx"          # standalone CLI tools only (black); NOT jupyter
brew "pandoc"        # nbconvert export (was implicit via jupyterlab)
brew "node"          # jupyter extension builds (was implicit via jupyterlab)

# ── shell & editors ────────────────────────────────────────────
brew "zsh"
brew "zsh-autosuggestions"
brew "zsh-completions"
brew "zsh-syntax-highlighting"
brew "neovim"
brew "tmux"

# ── git ────────────────────────────────────────────────────────
brew "git"
brew "git-lfs"

# ── cli tools ──────────────────────────────────────────────────
brew "bat"
brew "htop"
brew "jq"
brew "tree"
brew "wget"
brew "gnupg"

# ── embedded (ESP32 etc.) ──────────────────────────────────────
brew "dfu-util"
brew "esptool"

# ── LaTeX (VS Code replaces Overleaf) ──────────────────────────
brew "tex-fmt"       # LaTeX formatter (latex-workshop)

# ── media ──────────────────────────────────────────────────────
brew "ffmpeg"
brew "handbrake"     # HandBrakeCLI — burns subtitles in (car videos)

# ── misc ───────────────────────────────────────────────────────
brew "jpeg-xl"
brew "mariadb-connector-c"
brew "cmatrix"
brew "qrencode"      # QR codes from the command line
brew "xeyes"

# ── casks ──────────────────────────────────────────────────────
cask "xquartz"       # X11 server (xeyes, X11 forwarding)
brew "icu4c@78"      # mactex-no-gui needs it; listed so brew autoremove keeps it
cask "mactex-no-gui" # TeX Live; path_helper puts /Library/TeX/texbin on PATH

# ── VS Code extensions ─────────────────────────────────────────
# VS Code itself: download from code.visualstudio.com, not Homebrew (README step 3)
vscode "adpyke.codesnap"
vscode "albertopdrf.root-file-viewer"
vscode "alefragnani.project-manager"
vscode "anthropic.claude-code"
vscode "bierner.markdown-mermaid"
vscode "christian-kohler.path-intellisense"
vscode "codezombiech.gitignore"
vscode "donjayamanne.python-extension-pack"
vscode "eamodio.gitlens"
vscode "esbenp.prettier-vscode"
vscode "formulahendry.code-runner"
vscode "h5web.vscode-h5web"
vscode "james-yu.latex-workshop"
vscode "jason2866.esp-decoder"
vscode "marus25.cortex-debug"
vscode "mcu-debug.debug-tracker-vscode"
vscode "mcu-debug.memory-view"
vscode "mcu-debug.peripheral-viewer"
vscode "mcu-debug.rtos-views"
vscode "mechatroner.rainbow-csv"
vscode "mhutchie.git-graph"
vscode "ms-python.debugpy"
vscode "ms-python.isort"
vscode "ms-python.python"
vscode "ms-python.vscode-pylance"
vscode "ms-python.vscode-python-envs"
vscode "ms-toolsai.jupyter"
vscode "ms-toolsai.jupyter-keymap"
vscode "ms-toolsai.jupyter-renderers"
vscode "ms-toolsai.vscode-jupyter-cell-tags"
vscode "ms-toolsai.vscode-jupyter-slideshow"
vscode "ms-vscode-remote.remote-ssh"
vscode "ms-vscode-remote.remote-ssh-edit"
vscode "ms-vscode.cmake-tools"
vscode "ms-vscode.cpp-devtools"
vscode "ms-vscode.cpptools"
vscode "ms-vscode.cpptools-extension-pack"
vscode "ms-vscode.cpptools-themes"
vscode "ms-vscode.makefile-tools"
vscode "ms-vscode.remote-explorer"
vscode "ms-vsliveshare.vsliveshare"
vscode "phisch.phocus-vscode"
vscode "pkief.material-icon-theme"
vscode "pkief.material-product-icons"
vscode "platformio.platformio-ide"
vscode "tejasvi.rainbow-brackets-2"
vscode "tomoki1207.pdf"
vscode "wholroyd.jinja"
vscode "ziyasal.vscode-open-in-github"
