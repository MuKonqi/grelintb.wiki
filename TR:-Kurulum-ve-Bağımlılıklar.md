## Kurulum
- Uyarı: Genellikle önceden yüklenmiş olarak gelmelerine rağmen aşağıdakileri yükleyin: wget, pkexec
- Fedora Linux tabanlı dağıtımlar için aşağıdakileri terminale yazın: ``wget https://github.com/mukonqi/grelintb/releases/latest/download/grelintb.rpm ; pkexec dnf install grelintb.rpm -y ; rm grelintb.rpm``
- Debian GNU/Linux, Solus ve Arch Linux tabanlı dağıtımlar için aşağıdakileri terminale yazın: 
``wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/install-grelintb.sh ; chmod +x install-grelintb.sh ; pkexec ./install-grelintb.sh ; rm install-grelintb.sh``
### Bağımlılıklar
- Debian GNU/Linux (apt) veya Fedora Linux (dnf) veya Solus (eopkg) veya Arch Linux (pacman) tabanlı bir dağıtım
- En iyi verim için minimum 1200x600 ekran çözünürlüğü
- Bazı özellikler için systemd
- curl (genellikle yüklü olarak gelir, ayrıca paket adı: `curl`)
- xdg-utils (genellikle yüklü olarak gelir, ayrıca paket adı: `xdg-utils`)
- pkexec (genellikle yüklü olarak gelir, ayrıca paket adı: `pkexec`)
- Bir pkexec ajanı (genellikle DE'lerle birlikte yüklü olarak gelir, değilse lütfen bir ajan yükleyin)
- neofetch (paket adı: `neofetch`)
- lolcat (paket adı: `lolcat`)
- python3 (paket adı: `python3`)
- pip (paket adı: genellikle `pip`)
- CustomTkinter (pip yükledikten sonra şu komutu çalıştırın: `pip install customtkinter`)
- Tkinter (paket adı: `python3-tk` (Debian GNU/Linux tabanlı) veya `python3-tkinter` (Fedora Linux ve Solus tabanlı) veya `tk` (Arch Linux tabanlı))