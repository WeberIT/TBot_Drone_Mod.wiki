Setup Build Umgebung in WSL:

sudo apt update
sudo apt install g++ gdb make ninja-build rsync zip



--------------
GOLang install:
Aktuelle Version im Webbrowser checken:
https://go.dev/dl/ (gewünschten Link kopieren und im nächsten Befehl nutzen)

cd ~
wget https://go.dev/dl/go1.19.2.linux-amd64.tar.gz
sudo tar -xvf go1.19.2.linux-amd64.tar.gz
sudo mv go /usr/local
rm go1.19.2.linux-amd64.tar.gz

nano .bashrc

export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH

Neue Shell sitzung damit die Variablen geladen werden..
go version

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