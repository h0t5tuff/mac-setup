# mac-setup

Shell, Homebrew, Python, pixi physics stack, SSH, git and Claude Code for the home and work MacBooks.
Python packages and pixi are pinned to exact versions; Homebrew installs whatever is current.

## What's where

`~/Documents` and iCloud Drive sync, so this repo, `AI` and the projects (`$LEGENDHOME`) reach both Macs.
Everything else below is installed on each Mac; edits to the symlinked files are live on both.

| what | lives in | defined by |
| --- | --- | --- |
| zsh, SSH hosts, git | `~/.zshrc`, `~/.ssh/config`, `~/.gitconfig` (symlinks) | `.zshrc`, `config`, `gitconfig` |
| health check | `~/.local/bin/sanity` | `sanity` |
| Homebrew formulae, apps, VS Code extensions | `/opt/homebrew`, `/Applications` | `Brewfile` |
| VS Code | `/Applications` | download from code.visualstudio.com, never Homebrew |
| Python venv | `~/venvs/v` | `venvs/v.txt` |
| remage, Geant4 | `~/Library/Caches/rattler` | `pixi/remage/`, `pixi/geant4/` |
| `remage`, `remage-cpp`, `g4`, `g4build` | `~/.local/bin` → `bin/` | `bin/` |
| `torrent` | `torrent.py` (not on GitHub) | `.zshrc` |
| Claude instructions + memory | `~/Documents/AI` | step 9 |

## Use it

| command | does |
| --- | --- |
| `sanity` | checks everything; `↑↓` pick, `⏎` open, `f` fix (asks first), `r` rerun, `q` quit |
| `werb` | Homebrew update, upgrade, autoremove, cleanup, doctor |
| `~/venvs/v/bin/jupyter lab` | JupyterLab, kernel **Python 3.14 (v)** |
| `source ~/venvs/v/bin/activate` | activate the venv (`deactivate` to leave) |
| `r file.root` | ROOT file in a TBrowser |
| `torrent "magnet:…"` | download to `~/Downloads`; `--sequential`, `--proxy socks5://host:port`, `--no-dht` |
| `dds` / `dss` | listing, oldest first; `dss` adds sizes |

### Physics

```sh
remage -t 8 -m -g geom.gdml -o out.lh5 -- run.mac   # remage 1.1.0, Geant4 11.3.2; -m merges threads
remage-cpp --version-rich                           # engine build details
g4build                                             # build . into build-pixi/ (Geant4 11.4.3, ROOT 6.40)
g4build . build-pixi -DOPTION=ON                    # extra cmake options
g4 ./build-pixi/<app> run.mac                       # run inside the env
g4 root -l out.root                                 # any command inside the env
```

- `remage` exits with 2 after warnings; scripts add `--ignore-warnings`.
- Shell inside the env: `pixi shell --manifest-path ~/Documents/mac-setup/pixi/geant4/pixi.toml`.
- Metadata: `$LEGEND_METADATA` and `$LEGEND1000_METADATA` point into `$LEGENDHOME/legend-exp`.
- Geant4 examples aren't packaged: clone tag `v11.4.3` of github.com/Geant4/geant4 when needed.

### Python

- `python3`, `~/venvs/v` and pipx use Homebrew `python@3.14`.
- `import ROOT` works only in `/opt/homebrew/bin/python3` (Homebrew's default) or `g4 python`.
- pipx is only for CLI tools (`black`); never `pip install` into Homebrew's Python.
- LEGEND imports: `pygeomhpges`, `pygeomoptics`, `pygeomtools`, `pygeoml1000`.

### SSH

| host | is | key |
| --- | --- | --- |
| `github.com` | GitHub, h0t5tuff | `id_ed25519_github` |
| `daq` | 64.106.63.220 as `Tensor` | `id_ed25519_daq` |
| `nersc` | Perlmutter as `tens0r` | `nersc` + `nersc-cert.pub` (24 h) |
| `cern` | lxplus as `melmikaw` (2FA) | `id_ed25519_cern` |
| `pi02w` | Pi Zero 2 W, same Wi-Fi | `id_ed25519_pi02w` |

- Logins are reused for 12 h.
- NERSC pass: `sshproxy -u tens0r` (password + OTP; installer from the NERSC MFA docs).

| command | copies |
| --- | --- |
| `scpbm file` | file → DAQ `BaconMonitor/` |
| `scpdaq /path/file.root` | DAQ file → here (asks for sudo there) |
| `scpdaqposts` | DAQ `post-*.root` → here |
| `scpdqcpdfs <period> <run>` | NERSC monitor PDFs → iCloud `0νββ/LEGENDshifts/` |
| `scppng <dir>` | NERSC `…/Tensor/<dir>` PNGs → iCloud `Downloads/<dir>` |

### NERSC

- Same `remage`, `g4`, `g4build` in `~/.local/bin`, from pixi workspaces in `~/pixi/`.
- `root`, `python3`: workspace `/global/common/software/m2676/users/tens0r/pixi/root`.
- Change a package: edit that workspace's `pixi.toml`, then `pixi install` there.
- Big batch jobs: Shifter image `legendexp/remage:v1.1.0`. No venv there.
- LEGEND repos: `/global/cfs/cdirs/m2676/users/Tensor/legend-exp` (DAQ: `~/legend-exp`); private ones are copied from the Mac.

## Set up a new Mac

Needs Apple Silicon, macOS 14+, ~35 GB, admin password, and the SSH keys from the old Mac.

**1. Tools and Homebrew**

```sh
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**2. Repo and links.** Wait for iCloud to download `~/Documents/mac-setup` (or `git clone` it, then copy `torrent.py`).

```sh
REPO=~/Documents/mac-setup
mkdir -p ~/.ssh ~/.local/bin && chmod 700 ~/.ssh
for f in ~/.zshrc ~/.ssh/config ~/.gitconfig; do [ -f $f ] && [ ! -L $f ] && mv $f $f.backup; done
ln -sfn "$REPO/.zshrc" ~/.zshrc
ln -sfn "$REPO/config" ~/.ssh/config
ln -sfn "$REPO/gitconfig" ~/.gitconfig
ln -sfn "$REPO/sanity" ~/.local/bin/sanity
for b in remage remage-cpp g4 g4build; do ln -sfn "$REPO/bin/$b" ~/.local/bin/$b; done
```

In Finder, set `~/Documents/mac-setup` and `~/Documents/AI` to **Keep Downloaded**.

**3. VS Code, then Homebrew.** Download VS Code, open it, run **Shell Command: Install 'code' command in PATH**.

```sh
brew bundle --file "$REPO/Brewfile"
```

**4. Open a new Terminal window** and do the rest there.

```sh
REPO=~/Documents/mac-setup
pipx install black
```

**5. Python venv**

```sh
/opt/homebrew/opt/python@3.14/bin/python3.14 -m venv ~/venvs/v
~/venvs/v/bin/pip install -r "$REPO/venvs/v.txt"
~/venvs/v/bin/pip install --no-deps -e "$LEGENDHOME/legend-exp/legend-pygeom-l1000"   # no iCloud: after step 8
~/venvs/v/bin/python -m ipykernel install --user --name v --display-name "Python 3.14 (v)"
~/venvs/v/bin/playwright install chromium
```

Then rebuild pyg4ometry (see [Notes](#notes)).

**6. pixi**

```sh
(cd "$REPO/pixi/remage" && pixi install --locked)
(cd "$REPO/pixi/geant4" && pixi install --locked)
```

**7. SSH keys**

```sh
mv ~/Downloads/id_ed25519_* ~/.ssh/ && chmod 600 ~/.ssh/id_ed25519_*
ssh -T git@github.com
```

NERSC uses `sshproxy` instead of a copied key; a new CERN key goes in the CERN account portal.

**8. Projects.** Only without iCloud; the private repos need the GitHub key.

```sh
mkdir -p "$BACONHOME" "$LEGENDHOME/legend-exp"
cd "$LEGENDHOME" && git clone https://github.com/h0t5tuff/LEGEND1000-Simulation.git
cd "$BACONHOME"
git clone -b runTwo https://github.com/h0t5tuff/inspired-bacon2Data.git
git clone git@github.com:aleder/BACONCalibrationSimulation.git
cd "$LEGENDHOME/legend-exp"
git clone --recurse-submodules git@github.com:legend-exp/legend-metadata.git Legend-metadata
git clone git@github.com:legend-exp/LEGEND-1000-Requirements-and-Interfaces.git
git clone https://github.com/legend-exp/legend1000-metadata.git
git clone https://github.com/legend-exp/legend-pygeom-l1000.git
git clone https://github.com/legend-exp/legend-pygeom-l200.git
git clone https://github.com/legend-exp/legend-simflow.git
git clone https://github.com/legend-exp/optmapper.git
git clone -b fix/rt-top-lid https://github.com/h0t5tuff/inspired-legend-pygeom-l1000.git
```

Build BACoN code:

```sh
cd "$BACONHOME/inspired-bacon2Data"
cp "$(g4 bash -c 'echo $CONDA_PREFIX/etc/Makefile.arch')" bobj/Makefile.arch   # Homebrew ROOT lacks it
make -C bobj clean && make -C bobj
make -C compiled clean; make -k -C compiled                                    # -k: skips btbSim
cd "$BACONHOME/BACONCalibrationSimulation" && g4build
```

`btbSim` needs `modelAllFitSim.hh` from `bacon2Data/compiled` on NERSC.

**9. Claude Code.** Install the desktop app, then:

```sh
mkdir -p ~/.claude
printf '{\n  "autoMemoryDirectory": "~/Documents/AI/memory"\n}\n' > ~/.claude/settings.json   # or add the line
echo '@~/Documents/AI/CLAUDE.md' > ~/.claude/CLAUDE.md
```

**10. Check:** `sanity` should be all 🟢, except missing SSH keys or an expired NERSC pass.

## Keep it reproducible

| after changing | record with |
| --- | --- |
| Homebrew formula, app, VS Code extension | a `Brewfile` line (`brew bundle cleanup --file Brewfile` lists extras) |
| venv packages | add pinned lines to `venvs/v.txt` |
| pixi package | edit `pixi/<name>/pixi.toml`, then `pixi install` there |

After `werb`:

- ROOT upgraded: rebuild inspired-bacon2Data (step 8) on both Macs together.
- OpenCASCADE upgraded: rebuild pyg4ometry.
- New Homebrew default Python: PyROOT and `torrent` follow; the venv stays on 3.14.

## Notes

**pyg4ometry** 1.4.6 wheels need OpenCASCADE 7.9; Homebrew has 8. Rebuild after any venv reinstall (or `f` in `sanity`):

```sh
D=$(mktemp -d)
curl -sL https://github.com/CGAL/cgal/releases/download/v6.2.1/CGAL-6.2.1-library.tar.xz | tar -xJ -C "$D"
CXXFLAGS=-std=c++17 CMAKE_PREFIX_PATH="$D/CGAL-6.2.1:/opt/homebrew/opt/opencascade:/opt/homebrew" ~/venvs/v/bin/pip wheel --no-cache-dir --no-deps --no-binary pyg4ometry -w "$D" pyg4ometry==1.4.6
~/venvs/v/bin/pip install --force-reinstall --no-deps --no-index --find-links "$D" pyg4ometry==1.4.6
~/venvs/v/bin/python -c "import pyg4ometry.pyoce, pygeoml1000; print('ok')"
```

**pixi**

- Envs live outside iCloud (`detached-environments` in each `.pixi/config.toml`).
- remage needs Geant4 11.3.2 build 7: pin `geant4 = { version = "==11.3.2", build-number = "7" }` before relocking.
- `pixi/geant4` pins the Qt build and lists `expat`, which Geant4's CMake config needs.
- `bin/` wrappers clear Homebrew ROOT's `PYTHONPATH`/`ROOTSYS`; `.zshrc` skips its PATH reset in `pixi shell`.

**Homebrew**

- `icu4c@78` is listed because MacTeX needs it and `autoremove` would delete it.

**iCloud**

- `X 2` copies in repos are iCloud conflicts: delete them.
- Venvs, pixi envs and Homebrew stay out of iCloud on purpose.

**By hand on each Mac:** SSH keys, VS Code settings, full Xcode (if needed), claude-science.

**Intel:** change the `/opt/homebrew` paths in `.zshrc` and steps 1, 5, 8; `amd64()` sets up no Python or ROOT.
