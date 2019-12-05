# Installazione RER3D-MAP rilasci <= 1.9.4

RER3D-MAP può girare su Linux o Windows.

Le seguenti istruzioni sono specifiche per Linux CentOS 7 64 bit e devono essere eseguite come root (o superuser).

## Requisiti

Requisiti hardware:
 * 4 CPU
 * 8 GB RAM
 * 100 GB di storage veloce (es SSD)

Il path del modello del terreno è **/data/tilesets/terrain/** (tale path può essere anche solo un link ai dati veri e propri); il path dei file di configurazione del catalogo è **/data/3d_config/** (tale path può essere anche solo un link ai file di configurazione).

Requisiti software:
 * Compilatore C/C++
 * Git
 * CMake
 * NodeJS
 * Gulp
 * PM2
 * Docker
 * GDAL (opzionale, permette la conversione di dati vettoriali)

Per installare i compilatori C/C++:
```
yum install -y gcc gcc-c++
```

Per installare Git:
```
yum install -y git
```

Per installare CMake:
```
yum install -y cmake
```

Per installare NodeJS:
```
curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
yum install -y nodejs-6.10.0-1nodesource.el7.centos.x86_64
```

Per installare Gulp:
```
npm install -g gulp
```

Per installare PM2:
```
npm install -g pm2
```

Per installare Docker:
```
tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
yum update
yum install -y docker-engine
systemctl enable docker
service docker start
docker pull geodata/cesium-terrain-server
docker run --restart=always -p 8090:8000 -v /data/tilesets/terrain:/data/tilesets/terrain geodata/cesium-terrain-server &
```

Per installare GDAL:
```
yum install -y epel-release
yum install -y gdal
```


Aprire le seguneti porte per esporre i webservice:
```
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=3001/tcp
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-port=8090/tcp
firewall-cmd --permanent --add-port=8091/tcp
firewall-cmd --permanent –-add-port=9000/tcp
```

***

## Installazione

In caso in **aggiornamento**:

fare un backup dei vostri file (es. devserverconfig.json o wwwroot/config.json se li avete modificati);


```
pm2 stop rer3d-map
npm -g remove rer3d-map
```

Installare RER3D-MAP:
```
npm -g install rer3d-map@1.9.4
cd $(npm root -g)/rer3d-map
npm install
```

Riportare eventuali personalizzazioni (es. da devserverconfig.json e wwwroot/config.json) nei nuovi file.

Impostare l'autostart di RER3D-MAP (_**da eseguire solo alla prima installazione, non agli aggiornamenti**_):
```
cd $(npm root -g)/rer3d-map
pm2 startup centos
su -c "chmod +x /etc/init.d/pm2-init.sh; chkconfig --add pm2-init.sh"
pm2 start ./node_modules/terriajs-server/lib/app.js --name rer3d-map -- --config-file devserverconfig.json
pm2 save
```

## Monitoraggio
Funzioni utili al monitoraggio:
 * `pm2 list`
 * `pm2 monit`
 * `pm2 log`
 * `pm2 show rer3d-map`
