## Installation
- Warning: Install the following, although they usually come already installed: wget, sudo
- For Fedora Linux based distributions, type the following into the terminal: ```wget https://github.com/mukonqi/grelintb/releases/latest/download/grelintb.rpm ; sudo dnf install grelintb.rpm -y ; rm grelintb.rpm```
- For Debian GNU/Linux, Solus and Arch Linux based distributions, type the following into the terminal: 
```wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/install-grelintb.sh ; chmod +x install-grelintb.sh ; sudo ./install-grelintb.sh ; rm install-grelintb.sh```
### Dependencies
- A distribution based on Debian GNU/Linux (apt) or Fedora Linux (dnf) or Solus (eopkg) or Arch Linux (pacman)
- Minimum screen resolution of 1200x600 for best efficiency
- systemd for some features
- curl (it usually comes installed, also package name: `curl`)
- xdg-utils (it usually comes installed, also package name: `xdg-utils`)
- pkexec (it usually comes installed, also package name: `pkexec`)
- A pkexec agent (it usually comes installed with DE's, if not please install a agent)
- lolcat for some features (package name: `lolcat`)
- neofetch for some features (package name: `neofetch`)
- python3 (package name: usually `python3`)
- pip (package name: usually `pip`)
- CustomTkinter (after installing pip, run this command: `pip install customtkinter`)
- Tkinter (package name: `python3-tk` (Debian GNU/Linux based) or `python3-tkinter` (Fedora Linux and Solus based) or `tk` (Arch Linux based))