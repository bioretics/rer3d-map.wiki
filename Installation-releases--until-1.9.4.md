# RER3D-MAP installation for releases <= 1.9.4

RER3D-MAP runs on Linux and Windows systems.

Following instruction are for CentOS 7 64bit systems and mast be runned as root (or superuser).


## Requirements

Hardware system requirements are:
 * 4 CPU
 * 8 GB RAM
 * 100 GB fast storage (ie SSD)


Terrain model data path is **/data/tilesets/terrain/** (this path can be a link to the real location of data); catalog configuration path is **/data/3d_config/** (this path can be a link to the real location of files).
 

Software system requirements are:
 * C and C++ compliler
 * Git
 * CMake
 * NodeJS
 * Gulp
 * PM2
 * Docker
 * GDAL (optional, allows vector data conversion)

To install C/C++ compilers:
```
yum install -y gcc gcc-c++
```

To install Git:
```
yum install -y git
```

To install CMake:
```
yum install -y cmake
```

To install NodeJS:
```
curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
yum install -y nodejs-6.10.0-1nodesource.el7.centos.x86_64
```

To install Gulp:
```
npm install -g gulp
```

To install PM2:
```
npm install -g pm2
```

To install Docker:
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

To install GDAL:
```
yum install -y epel-release
yum install -y gdal
```


Some ports must be opened to expose RER3D-MAP web service:
```
firewall-cmd --permanent --add-port=3001/tcp
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-port=8090/tcp
firewall-cmd --permanent --add-port=8091/tcp
firewall-cmd --permanent –-add-port=9000/tcp
```

***

## Installing

If **updating**:

backup your files (ie. devserverconfig.json or wwwroot/config.json if you modified them);

```
pm2 stop rer3d-map
npm -g remove rer3d-map
```

Install RER3D-MAP:
```
npm -g install rer3d-map@1.9.4
cd $(npm root -g)/rer3d-map
npm install
```

Eventually, you modify custom files (ie devserverconfig.json or wwwroot/config.json).

Set RER3D-MAP autostart (_**run only at first installation, not in case of update**_):
```
cd $(npm root -g)/rer3d-map
pm2 startup centos
su -c "chmod +x /etc/init.d/pm2-init.sh; chkconfig --add pm2-init.sh"
pm2 start ./node_modules/terriajs-server/lib/app.js --name rer3d-map -- --config-file devserverconfig.json
pm2 save
```

## Monitoring
To monitor RER3D-MAP webservice try:
 * `pm2 list`
 * `pm2 monit`
 * `pm2 log`
 * `pm2 show rer3d-map`
