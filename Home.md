Welcome to the django-training wiki!


curl -sSL https://get.docker.com/ | sh

curl -L https://github.com/docker/compose/releases/download/1.4.0/docker-compose-`uname -s\`-\`uname -m\` > /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose

apt-get install build-essential  # we need make

# In deployment directory

cp docker/71-apt-cacher-ng.template docker/71-apt-cacher-ng

make deploy


http://www.lutraconsulting.co.uk/blog/2014/10/17/getting-started-writing-qgis-python-plugins/
