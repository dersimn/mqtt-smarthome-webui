![title](https://raw.githubusercontent.com/dersimn/mqtt-smarthome-webui/master/docs/title.png)

## Config

Provide a file `data.yaml` with the page structure you want to offer, see [example](https://github.com/dersimn/mqtt-smarthome-webui/blob/master/www/data.yaml) for reference.

This image can proxy-pass the WebSocket connection from your MQTT broker, by setting the ENV variable `WS_PROXY`.  
You have to enable WebSockets on your broker, see [contrib](contrib) folder for sample configuration files for the official Docker image of [eclipse-mosquitto](https://hub.docker.com/_/eclipse-mosquitto).

    docker run -d --restart=always \
        -v $(pwd)/yourconfig.yaml:/www/data.yaml:ro \
        --add-host=host.docker.internal:host-gateway \
        -e "WS_PROXY=host.docker.internal:9001" \
        -p 80:80 \
        dersimn/mqtt-smarthome-webui

### SSL / HTTPS

If you provide an SSL key/cert pair in `/ssl`, the Docker Image will also enable HTTPS:

* `/ssl/nginx.key`
* `/ssl/nginx.crt`

Additionally you can enable client-authentification via SSL certificates, by providing:

* `/ssl/client.crt`

In case you have revoked clients, also prodive a `/ssl/client.crl` file.

A nice tutorial on how to generate your own certificates, is located [here](https://jamielinux.com/docs/openssl-certificate-authority/introduction.html).

    docker run -d --restart=always \
        -v $(pwd)/yourconfig.yaml:/www/data.yaml:ro \
        -v $(pwd)/ssl:/ssl:ro \
        --add-host=host.docker.internal:host-gateway \
        -e "WS_PROXY=host.docker.internal:9001" \
        -p 80:80 \
        -p 443:443 \
        dersimn/mqtt-smarthome-webui

If you want to change the default ports, specify it like this: `-p 8001:80 -p 8443:443 -e "HTTPS_REDIRECT_PORT=8443"`.

HTTPS and client-auth are optional for clients connecting from a local IP, according to these IP ranges:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

If you don't want this behaviour, set `-e WHITELIST_LOCAL_IP=false` to force SSL and client-auth for everyone. You can also add own IP ranges to the whitelist with `-e WHITELIST_IP="10.1.1.0/24 192.168.1.0/24"`.

### Detailed access log

If you provide the file `/nginx.log`, nginx will enable a more detailed access log in the "logfmt" format. This file can be a regular file or a FIFO, to further process the logged data with e.g. [Telegraf](https://docs.influxdata.com/telegraf/v1/data_formats/input/logfmt/).

## Development

    npm i
    npx grunt

You probably also need a MQTT Broker:

    docker run -d --restart=always --name=mqtt -p 1883:1883 -p 9001:9001 -v "$(pwd)/contrib/mosquitto.testing.conf":/mosquitto/config/mosquitto.conf:ro eclipse-mosquitto

With this project, you *can* have your cake and eat it too: start a Docker container with the following command to simulate the later production environment. To change files immediately without rebuilding the Docker image every time a change is made, the `/www` folder can simply be mounted into the container:

    docker build -t webui .
    docker run --rm -v "$(pwd)/www":/www:ro                       -p 80:80            -e WS_PROXY=host.docker.internal:9001 webui
    docker run --rm -v "$(pwd)/www":/www:ro -v $(pwd)/ssl:/ssl:ro -p 80:80 -p 443:443 -e WS_PROXY=host.docker.internal:9001 webui

For a more lively test environment, you can also run [mqtt-scripts](https://hub.docker.com/repository/docker/dersimn/mqtt-scripts) with some simulation scripts:

    docker run -d --restart=always --name=logic -e "TZ=Europe/Berlin" -v "$(pwd)/contrib/simulation-scripts":/scripts:ro dersimn/mqtt-scripts:1 --url mqtt://host.docker.internal --dir /scripts

### Build

    docker buildx create --name mybuilder
    docker buildx use mybuilder
    docker buildx build \
        --platform linux/amd64,linux/arm/v7 \
        -t dersimn/mqtt-smarthome-webui \
        -t dersimn/mqtt-smarthome-webui:1 \
        -t dersimn/mqtt-smarthome-webui:1.x \
        -t dersimn/mqtt-smarthome-webui:1.x.0 \
        --push .

## Credits

This project follows [Oliver "owagner" Wagner](https://github.com/owagner)'s architectural proposal for an [mqtt-smarthome](https://github.com/mqtt-smarthome/mqtt-smarthome). Set of [basic icons](https://dribbble.com/shots/2084609-Smart-House-Icon-Set-Free) freely provided by [Roman "Minsk" Malashov](https://dribbble.com/Miart).