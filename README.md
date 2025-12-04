# Prometheus-Grafana-Jenkins-Monitoring

4 files
 - promtool
 - prometheus (executable)
 - prometheus.yml : mention server details to monitor
 - prometheus.service


===================================================================
# Prometheus server setup on ec2 instance , which will serve as prometheus server

Steps :

Spin t2.micro ec2 instance

# create user prometheus
 sudo useradd --no-create-home --shell /bin/false prometheus

# create directory prometheus
 sudo mkdir /etc/prometheus
 sudo mkdir /var/lib/prometheus

# change ownership of directory
 sudo chown prometheus:prometheus /var/lib/prometheus

# fetch prometheus tar file for prometheus installation
 cd /tmp/
# download tar
 wget https://github.com/prometheus/prometheus/releases/download/v3.0.0/prometheus-3.0.0.linux-amd64.tar.gz
# unzip tar
 sudo tar -xvf prometheus-3.0.0.linux-amd64.tar.gz

# move the prometheus config files and set the ownership
 cd prometheus-3.0.0.linux-amd64
 sudo mv promtool /etc/prometheus
 sudo mv prometheus.yml /etc/prometheus
 sudo chown -R prometheus:prometheus /etc/prometheus

# move the executables and set the ownership
 sudo mv prometheus /usr/local/bin/
 sudo chown -R prometheus:prometheus /usr/local/bin/prometheus

# In service file make below entry
 sudo vim /etc/systemd/system/prometheus.service

 [Unit]
 Description=Prometheus
 Wants=network-online.target
 After=network-online.target

 [Service]
 User=prometheus
 Group=prometheus
 Type=simple
 ExecStart=/usr/local/bin/prometheus\
  --config.file /etc/prometheus/prometheus.yml\
  --storage.tsdb.path /var/lib/prometheus/\
  --web.console.templates=/etc/prometheus/consoles\
  --web.console.libraries=/etc/prometheus/console_libraries

 [Install]
 WantedBy=multi-user.target


 # Reload systemd
 sudo systemctl daemon-reload

 # Start and enable prometheus service
  sudo systemctl start prometheus
  sudo systemctl enable prometheus
  sudo systemctl status prometheus


# Access prometheus from browser
<server-IP>:9090



========================================
# node exporter setup on client you want to monitor

This will be your Jenkins server

Steps:

# download zip
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz

# unzip tar
sudo tar xvfz node_exporter-*.*-amd64.tar.gz

# move the binary files
sudo mv node_exporter-*.*-amd64/node_exporter /usr/local/bin/

# create node_exporter user to run node_exporter service
sudo useradd -rs /bin/false node_exporter

# create custom node_exporter servcie . Copy below content
sudo vim /etc/systemd/system/node_exporter.service

[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target

# Reload systemd
sudo systemctl daemon-reload

# Start and enable node_exporter service
 sudo systemctl start node_exporter
 sudo systemctl enable node_exporter
 sudo systemctl status node_exporter



 ===============================================
# Update the prometheus.yml file to scrape the Jenkins server

sudo vim /etc/prometheus/prometheus.yml

- job_name: 'Node_Exporter'
  scrape_interval: 5s
  static_configs:
   - targets: [<IP-Jenkins-Machine>:9100]    --- Here it will collect OS/System level metrics

- job_name: 'Jenkins'
  scrape_interval: 5s
  metrics_path: '/prometheus'
  static_configs:
    - targets: [<IP-Jenkins-Machine>:8080]    --- Here it will collect application level metrics


## Install prometheus metrics plugin on jenkins and tool configuration, path where prometheus is installed


# Restart prometheus
sudo systemctl restart prometheus.service


===================================================
# Install grafana on the prometheus server

Steps:

# download zip
wget -q -O -https://packages.grafana.com/gpg.key | sudo apt-key add -

# Add grafana repo to APT source
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"

# refresh apt cache to update package list
sudo apt update
sudo apt install grafana

# start grafana server
sudo systemctl start grafana-server
sudo systemctl status grafana-server
sudo systemctl enable grafana-server

# Access grafana server from browser
<server-IP>:3000

# Add data source as prometheus and create dashboard
