To update an existing 1.9.4 or older **rer3d-map**:

* backup your files (ie. devserverconfig.json or wwwroot/config.json if you modified them);

* remove old rer3d-map
```
pm2 delete rer3d-map
npm remove -g rer3d-map
```

* remove old NodeJS
```
npm remove -g gulp
npm remove -g pm2
yum remove nodejs
rm -rf /etc/yum.repos.d/nodesource-el*
```

* install NodeJS 8.16.2:
```
curl --silent --location https://rpm.nodesource.com/setup_8.x | bash -
yum clean all
yum install -y nodejs-8.16.2
```

* reinstall Gulp and pm2
```
npm install -g gulp
npm install -g pm2
```

* install new rer3d-map
```
npm install -g rer3d-map
cd $(npm root -g)/rer3d-map
npm install
npm start
pm2 save
```

* eventually update custom files (ie devserverconfig.json or wwwroot/config.json).
