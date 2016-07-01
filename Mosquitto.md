# Openshift Build #

## libwebsockets ##

Download [libwebsockets](https://libwebsockets.org/), unzip into ~/diy/src and follow [these](https://github.com/warmcat/libwebsockets/blob/master/README.build.md) instructions

The openshift installation is based on version 2.0-stable

## mosquitto ##

Download [mosquitto](https://mosquitto.org/download/) and unzip into ~/diy/src.
mosquitto 1.4.9 is installed on openshift DIY cartridge.   

## DIY setup ##

- Use an openshift DIY cartridge to get the websocket support which exposes external port 8000 and that is routed to internal port 8080 on an virtual IP address specified by OPENSHIFT_DIY_IP.

- Compile mosquitto with all the following features turned off in config.mk just to avoid installing lot of packages to openshift: WITH_TLS, WITH_TLS_PSK, WITH_THREADING, WITH_BRIDGE, WITH_SRV, WITH_UUID, WITH_DOCS, WITH_SOCKS.

- Modify the Makefile of mosquitto to comment out the command to install from DOCSDIR. This seems to be a minor bug in mosquitto because if the WITH_DOCS is turned off it should not try to install from DOCSDIR.

- Turn on WITH_WEBSOCKETS in config.mk.

- Modify Makefile adding -I and -L flags pointing to libwebsockets header files and shared library.

- Run make to build mosquitto.

- Lets assume you want to install mosquitto to ../mosrun directory. Create the directory. Run make prefix=  DESTDIR=$(pwd)/../mosrun install.

- cd ../mosrun/sbin and cp /usr/lib/libwebsockets.so.8.

- set LD_LIBRARY_PATH env variable:
    > rhc env set LD_LIBRARY_PATH=//var/lib/openshift/5773e24089f5cf954500008d/diy/mosrun/sbin -a filo

- Grab all the files from https://github.com/jpmens/simple-mqtt-websocket-example. Put them into your mosrun/sbin/simpleweb directory.

- Modify mosrun/sbin/simpleweb/config.js to use your openshift DIY domain name, and port 8000. This is where the javascript connects to your DIY server from a browser.

- Create a mosquitto configuration file mosrun/sbin/mosquitto.conf which contains four lines: 

    > listener 8080 <OPENSHIFT_DIY_IP>

    > protocol websockets

    > http_dir simpleweb

    > connection_messages true


- Modify openshift ~/app-root/runtime/repo/.openshift/action_hooks start script:
    > nohup sh -c 'cd $OPENSHIFT_DIY_DIR/mosrun/sbin; ./mosquitto -v -c mosquitto.conf' |& /usr/bin/logshifter -tag diy &

- Modify the action_hooks/stop script

- Browse to your filo-botas.rhcloud.com:8000/index.html. You shall see the mqtt websockets test page copied from jpmen's github repo.

This recipe is based on [this post](http://stackoverflow.com/questions/37383603/how-to-run-mosquitto-mqtt-broker-on-openshift-online)


### stop script ###

    # The logic to stop your application should be put in this script.
    if [ -z "$(ps -ef | grep mosquitto | grep -v grep)" ]
    then
      client_result "Application is already stopped"
    else
      kill `ps -ef | grep mosquitto | grep -v grep | awk '{ print $2 }'` > /dev/null 2>&1
