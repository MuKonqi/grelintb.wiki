## Kurulum
- Uyarı: Genellikle önceden yüklenmiş olarak gelmelerine rağmen aşağıdakileri yükleyin: wget, sudo
- Fedora Linux tabanlı dağıtımlar için aşağıdakileri terminale yazın: ``wget https://github.com/mukonqi/grelintb/releases/latest/download/grelintb.rpm ; sudo dnf install grelintb.rpm -y ; rm grelintb.rpm``
- Debian GNU/Linux, Solus ve Arch Linux tabanlı dağıtımlar için aşağıdakileri terminale yazın: 
``wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/install-grelintb.sh ; chmod +x install-grelintb.sh ; sudo ./install-grelintb.sh ; rm install-grelintb.sh``
### Bağımlılıklar
- Debian GNU/Linux (apt) veya Fedora Linux (dnf) veya Solus (eopkg) veya Arch Linux (pacman) tabanlı bir dağıtım
- Minimum 960x540 ekran çözünürlüğü
- Bazı özellikler için systemd
- curl (genellikle yüklü olarak gelir, ayrıca paket adı: `curl`)
- xdg-utils (genellikle yüklü olarak gelir, ayrıca paket adı: `xdg-utils`)
- pkexec (genellikle yüklü olarak gelir, ayrıca paket adı: `pkexec`)
- Bir pkexec ajanı (genellikle DE'lerle birlikte yüklü olarak gelir, değilse lütfen bir ajan yükleyin)
- Bazı özellikler için lolcat (package name: `lolcat`)
- Bazı özellikler için neofetch (package name: `neofetch`)
- python3 (paket adı: genellikle `python3`)
- pip (paket adı: genellikle `pip`)
- CustomTkinter (pip yükledikten sonra şu komutu çalıştırın: `pip install customtkinter`)
- Tkinter (paket adı: `python3-tk` (Debian GNU/Linux tabanlı) veya `python3-tkinter` (Fedora Linux ve Solus tabanlı) veya `tk` (Arch Linux tabanlı))