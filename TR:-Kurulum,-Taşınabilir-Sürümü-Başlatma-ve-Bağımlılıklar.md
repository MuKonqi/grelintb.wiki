### Kurulum
- Sadece terminalde şunu yazın: ```wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/install-grelintb.sh ; chmod +x install-grelintb.sh ; pkexec ./install-grelintb.sh ; rm install-grelintb.sh```
- GrelinTB'nin tadını çıkarın!
### Taşınabilir Sürümü Başlatma
- Debian GNU/Linux tabanlı dağıtımlar için şunu terminale yazın: ```pkexec apt install python3 -y ; wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/grelintb-portable.py ; chmod +x grelintb-portable.py ; ./grelintb-portable.py```
- Fedora Linux tabanlı dağıtımlar için şunu terminale yazın: ```pkexec dnf install python3 -y ; wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/grelintb-portable.py ; chmod +x grelintb-portable.py ; ./grelintb-portable.py```
- Solus dağıtımı için terminale şunu yazın: ```pkexec eopkg install python3 -y ; wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/grelintb-portable.py ; chmod +x grelintb-portable.py ; ./grelintb-portable.py```
- Arch Linux tabanlı dağıtımlar için şunu terminale yazın: ```pkexec pacman -S python --no-confirm ; wget https://raw.githubusercontent.com/MuKonqi/grelintb/main/grelintb-portable.py ; chmod +x grelintb-portable.py ; ./grelintb-portable.py```
- GrelinTB'nin tadını çıkarın!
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