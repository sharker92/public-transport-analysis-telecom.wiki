#Welcome to the public-transport-analysis-telecom wiki!

## Follow this instructions to run the demo.

### 1. Install mutlipass
```
brew install --cask multipass
```
### 2. Install Ubuntu
#### Define VM name
```
set client.primary-name=telecom
```
#### Start VM
```
multipass start
```
#### Enter VM
```
multipass shell
```
### 3. Update OS
```
sudo apt update && sudo apt upgrade
```
### 4. Install Python pip
```
sudo apt install python3-pip
```
### 5. Install python packages
```
pip install notebook pymongo pandas folium numba shapely geopy pyproj matplotlib seaborn
```
### 6. Include in PATH installed packages.
```
export PATH="${PATH}:/home/ubuntu/.local/bin"
```
### 7. Install net-tools (ifconfig)
```
sudo apt install net-tools
```
### 8. Create SSH with github
```
ls -al ~/.ssh
ssh-keygen -t ed25519 -C "your@mail.com"
cat ~/.ssh/id_ed25519.pub
```
### 9. [Install MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
#### If returning status=14
```
rm /tmp/mongodb-27017.sock
```
#### Verify instalation
```
sudo systemctl start mongod
sudo systemctl status mongod
sudo systemctl stop mongod
sudo systemctl restart mongod
mongosh
```
### 10. [Install Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
- [Stop using sudo in docker](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
### 11. Run OSRM server
a. Download http://download.geofabrik.de/
i. wget http://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf
b. PLACE=<name_of_the_file> 
c. docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-extract -p /opt/car.lua /data/"${PLACE}".osm.pbf
d. docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-partition /data/"${PLACE}".osrm
e. docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-customize /data/"${PLACE}".osrm
f. docker run -t -i -p 5000:5000 -v "${PWD}:/data" osrm/osrm-backend osrm-routed --algorithm mld /data/"${PLACE}".osrm
12. Install unzip
a. sudo apt install unzip
13. Download gtfs file
a. OpenMobilityData - Public transit feeds from around the world


14. Conectar Jupyter 
a. jupyter notebook --ip 0.0.0.0
b. python3 -m notebook --ip 0.0.0.0

• Cambiar de tamaño la maquina virtual
sudo /Applications/Docker.app/Contents/MacOS/qcow-tool resize --size=$(( 12 * 1024 * 1024 * 1024 )) "/var/root/Library/Application Support/multipassd/vault/instances/maquina-virtual/ubuntu-20.04-server-cloudimg-amd64.img"
• Cambiar Memoria ram y CPUS
o # stop multipassd
o sudo launchctl unload /Library/LaunchDaemons/com.canonical.multipassd.plist
o # edit /var/root/Library/Application\ Support/multipassd/multipassd-vm-instances.json
o # you'll need sudo for that (convert Bytes to GB)
o # start multipassd again
o sudo launchctl load /Library/LaunchDaemons/com.canonical.multipassd.plist

