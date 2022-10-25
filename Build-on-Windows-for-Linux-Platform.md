Setup Build Umgebung in WSL:

sudo apt update
sudo apt install g++ gdb make ninja-build rsync zip



--------------
GOLang install:

Paket installieren:
sudo apt install -y golang

--------------
DotNET install:

Paketquelle hinzufügen:
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb

Paketquelle in Paketmanager einlesen:
sudo apt update

Paket installieren:
sudo apt install apt-transport-https
sudo apt install -y dotnet-sdk-5.0

Checken ob installation Okay:
dotnet --list-runtimes
dotnet --list-sdks

Paketquellen Sources entfernen:
rm -r packages-microsoft-prod.deb