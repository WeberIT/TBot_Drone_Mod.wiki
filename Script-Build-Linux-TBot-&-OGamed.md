Nur beim ersten ausführen:
mkdir /publish && mkdir /publish/linux64
------------------------------

cd ~/TBot/TBot/ && \
dotnet publish -c Release -r linux-x64 -o publish/linux64/ -p:PublishSingleFile=true --self-contained false && \
cd ~/TBot/ogame/cmd/ogamed/ && \
env GOOS=linux GOARCH=amd64 go build -o ogamed && \
mv ogamed ~/TBot/TBot/publish/linux64/ && \
chmod +x ~/TBot/TBot/publish/linux64/TBot && \
chmod +x ~/TBot/TBot/publish/linux64/ogamed && \
cd ~/TBot/TBot/publish/linux64/ && \
echo "Befehl ausgeführt"

cd ~/TBot/TBot/ && dotnet publish -c Release -r linux-x64 -o publish/linux64/ -p:PublishSingleFile=true --self-contained false && cd ~/TBot/ogame/cmd/ogamed/ && env GOOS=linux GOARCH=amd64 go build -o ogamed && mv ogamed ~/TBot/TBot/publish/linux64/ && chmod +x ~/TBot/TBot/publish/linux64/TBot && chmod +x ~/TBot/TBot/publish/linux64/ogamed && cd ~/TBot/TBot/publish/linux64/ && echo "Befehl ausgeführt"