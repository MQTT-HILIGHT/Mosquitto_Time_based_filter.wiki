Set Up Program

Please make shell script

<pre>
sudo apt-get install git
git clone https://github.com/MQTT-HILIGHT/Mosquitto_Time_based_filter.git
udo apt-get install uuid uuid-dev uuid-runtime uuid uuidcdef libwebsockets-dev openssl build-essential libc-ares-dev libssl-dev libcurl4-openssl-dev libmysqlclient-dev
cd Mosquitto_Time_based_filter/
make all WITH_SRV=no REAL_WITH_MEMORY_TRACKING=no WITH_WEBSOCKETS=yes
cd src/
./mosquitto
</pre>