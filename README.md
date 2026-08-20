## Installation

### System update

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get autoremove
```

### Grafana

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
sudo service grafana-server start
```

Edit the `/etc/grafana/grafana.ini` configuration file: in the **Server** section, uncomment `protocol = http` and set `http_port=<grafana_port>`.

Required plugins installation:

```bash
sudo grafana-cli plugins install grafana-clock-panel
sudo grafana-cli plugins install grafana-worldmap-panel
sudo grafana-cli plugins install fatcloud-windrose-panel
```

Copy the images to be used in Grafana in the dedicated folder:

```bash
sudo cp ./grafana/images/x.png /usr/share/grafana/public/img/
```
