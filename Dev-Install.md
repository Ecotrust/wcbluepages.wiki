Decide if you want to use Ubuntu 20.04 (Focal) or 22.04 (Jammy).
For now we'll use Focal since Jammy does not allow rsa auth by default, but we'd need to configure vagrant to support something else.

```
vagrant up
vagrant ssh
```

If NOT using Focal (20.04) you'll need to change which line of installing postgres/postGIS is commented out in ./deploy/linux_deps.sh

```
cd /usr/local/apps/wcbluepages/deploy/
sudo ./linux_deps.sh
./linux_pyenv.sh
source /usr/local/apps/wcbluepages/env/bin/activate
```

* create DB