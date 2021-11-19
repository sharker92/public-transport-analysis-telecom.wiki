Welcome to the public-transport-analysis-telecom wiki!


1.	Instalar mutlipass
a.	brew install --cask multipass
2.	Instalar Ubuntu
a.	set client.primary-name=telecom
b.	multipass start
c.	multipass shell
3.	Actualizar Sistema operativo
a.	sudo apt update
b.	sudo apt upgrade
4.	Instalar Python 
a.	sudo apt install python3-pip
5.	Instalar paquetes de python
a.	pip install notebook
b.	pip install pymongo
c.	pip install pandas
d.	pip install folium
e.	pip install numba
f.	pip install shapely
g.	pip install geopy
h.	pip install pyproj
i.	
6.	Incluir en el PATH instalación de los paquetes.
a.	export PATH="${PATH}:/home/ubuntu/.local/bin"
7.	instalar net-tools (ifconfig)
a.	sudo apt install net-tools
8.	Crear SSH github
a.	ls -al ~/.ssh
b.	ssh-keygen -t ed25519 -C "sharker92@hotmail.com"
c.	cat ~/.ssh/id_ed25519.pub
9.	Install MongoDB
a.	Install MongoDB Community Edition on Ubuntu — MongoDB Manual
i.	 rm /tmp/mongodb-27017.sock
ii.	sudo systemctl start mongod
iii.	sudo systemctl status mongod
iv.	sudo systemctl stop mongod
v.	sudo systemctl restart mongod
vi.	mongosh
10.	Install Docker
a.	Install Docker Engine on Ubuntu | Docker Documentation
b.	Post-installation steps for Linux | Docker Documentation
11.	Run OSRM server
a.	Download http://download.geofabrik.de/
i.	wget http://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf
b.	PLACE=<name_of_the_file> 
c.	docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-extract -p /opt/car.lua /data/"${PLACE}".osm.pbf
d.	docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-partition /data/"${PLACE}".osrm
e.	docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-customize /data/"${PLACE}".osrm
f.	docker run -t -i -p 5000:5000 -v "${PWD}:/data" osrm/osrm-backend osrm-routed --algorithm mld /data/"${PLACE}".osrm
12.	Install unzip
a.	sudo apt install unzip
13.	Download gtfs file
a.	OpenMobilityData - Public transit feeds from around the world
b.	


14.	Conectar Jupyter 
a.	jupyter notebook --ip 0.0.0.0
b.	python3 -m notebook --ip 0.0.0.0

•	Cambiar de tamaño la maquina virtual
sudo /Applications/Docker.app/Contents/MacOS/qcow-tool resize --size=$(( 12 * 1024 * 1024 * 1024 )) "/var/root/Library/Application Support/multipassd/vault/instances/maquina-virtual/ubuntu-20.04-server-cloudimg-amd64.img"
•	Cambiar Memoria ram y CPUS
o	# stop multipassd
o	sudo launchctl unload /Library/LaunchDaemons/com.canonical.multipassd.plist
o	# edit /var/root/Library/Application\ Support/multipassd/multipassd-vm-instances.json
o	# you'll need sudo for that (convert Bytes to GB)
o	# start multipassd again
o	sudo launchctl load /Library/LaunchDaemons/com.canonical.multipassd.plist

