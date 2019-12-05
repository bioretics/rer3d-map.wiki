# RER3D-MAP installation

**rer3d-map** runs on Linux and Windows systems.

Following instruction are for CentOS 7 64bit systems and mast be runned as root (or superuser).

If you want install a release <= 1.9.4 please follow [this instructions](https://github.com/bioretics/rer3d-map/wiki/Installation-releases--until-1.9.4).

## Requirements

Hardware system requirements:
 * 4 CPU
 * 8 GB RAM
 * 100 GB fast storage (ie SSD)


Terrain model data path is **/data/tilesets/terrain/** (this path can be a link to the real location of data); catalog configuration path is **/data/3d_config/** (this path can be a link to the real location of files).
 

Software system requirements:
 * C and C++ compliler
 * Git
 * CMake
 * NodeJS 8.16.2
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

If updating from rer3d-map 1.9.4, please remove old NodeJS versions:
```
npm remove -g rer3d-map
npm remove -g gulp
npm remove -g pm2
yum remove nodejs
rm -rf /etc/yum.repos.d/nodesource-el*
```
To install NodeJS 8.16.2:
```
curl --silent --location https://rpm.nodesource.com/setup_8.x | bash -
yum clean all
yum install -y nodejs-8.16.2
```

To install Gulp:
```
npm install -g gulp
```

To install PM2:
```
npm install -g pm2
pm2 startup centos
su -c "chmod +x /etc/init.d/pm2-init.sh; chkconfig --add pm2-init.sh"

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
yum clean all
yum install -y gdal
```


Some ports must be opened to expose **rer3d-map** web service:
```
firewall-cmd --permanent --add-port=3001/tcp
firewall-cmd --permanent --add-port=8090/tcp
```

***

## Installing

If **updating**:

backup your files (ie. devserverconfig.json or wwwroot/config.json if you modified them);

```
pm2 delete rer3d-map
npm remove -g rer3d-map
```

Install **rer3d-map**:
```
npm install -g rer3d-map
cd $(npm root -g)/rer3d-map
npm install
npm start
pm2 save
```

Eventually, you can modify custom files (ie devserverconfig.json or wwwroot/config.json).


## Monitoring
To monitor **rer3d-map** webservice try:
 * `pm2 list`
 * `pm2 monit`
 * `pm2 log`
 * `pm2 show rer3d-map`
