# Prometheus and Grafana Monitoring on AWS EC2

Hands-on monitoring project on two Ubuntu EC2 servers: Node Exporter and Blackbox Exporter feed Prometheus, and Grafana shows two dashboards.

## Architecture
![Architecture](architecture.png)

## What I built
1. Created one security group and launched two Ubuntu EC2 servers (30 GB each).
2. **Server 1 (app server):** installed Java 17, Maven and Git, built a Java application with `mvn package`, and ran it with `java -jar` on port 8080.
3. Installed Docker on Server 1 and ran **Node Exporter** on port 9100.
4. **Server 2 (monitoring server):** installed Docker, then ran **Blackbox Exporter** (9115), **Prometheus** (9090) and **Grafana** (3000) as containers.
5. Edited `prometheus.yml` so Prometheus scrapes Node Exporter on Server 1 and uses Blackbox Exporter to probe the app and extra websites.
6. Connected Grafana to Prometheus and imported two dashboards: Node Exporter Full and Blackbox Exporter.

## Servers
| Server | Role | Installed |
|--------|------|-----------|
| EC2 #1 | App server | Java 17, Maven, Git, Docker, Node Exporter |
| EC2 #2 | Monitoring server | Docker, Prometheus, Blackbox Exporter, Grafana |

Instance type: c7i-flex.large, Ubuntu, 30 GB storage.

## Security group (pro_grafana_Sg, default VPC)
| Port | Used for |
|------|----------|
| 22 (SSH) | Server access |
| 80 / 443 | Initial checking and end-user access |
| 3000 | Grafana |
| 9090 | Prometheus |
| 9100 | Node Exporter |
| 9115 | Blackbox Exporter |
| 8080 | Java application |

## Commands used
```bash
# Server 1: build and run the Java app
mvn package
cd target/
java -jar <application-name>.jar

# Server 1: Node Exporter
docker run -d --name=node-exporter --restart=always -p 9100:9100 --pid="host" prom/node-exporter

# Server 2: Blackbox Exporter
docker run -d --name=blackbox-exporter -p 9115:9115 prom/blackbox-exporter

# Server 2: Prometheus (config file mounted read-only)
docker run -d --name prometheus -p 9090:9090 -v /root/prometheus.yml:/etc/prometheus/prometheus.yml:ro prom/prometheus
docker restart prometheus

# Server 2: Grafana
docker run -d --name=grafana -p 3000:3000 -v grafana-data:/var/lib/grafana grafana/grafana

# Checks
docker images
docker ps -a
```

## prometheus.yml
The real file is in `ec2_2/`. It defines a Node Exporter job pointing to Server 1 on port 9100, and a Blackbox job that probes the app URL and extra websites through the Blackbox Exporter on Server 2 (port 9115). IP addresses are replaced with placeholders.

## Grafana setup
1. Open `http://<SERVER-2-PUBLIC-IP>:3000` and log in (default `admin` / `admin`, then change the password).
2. **Connections → Data sources → Add data source → Prometheus**, enter the Prometheus URL, then **Save and test**.
3. **Dashboards → New → Import**, enter the dashboard ID (Node Exporter Full, ID 1860), choose the Prometheus data source, and import.
4. Import the Blackbox Exporter dashboard the same way (ID `<ID you used>`, or upload the JSON from `grafana/dashboards/`).
5. The Blackbox dashboard shows all probed websites.

## Repository structure
| Path | Contents |
|------|----------|
| `ec2_1/` | App server notes and commands |
| `ec2_2/` | Prometheus and Grafana configuration |
| `grafana/dashboards/` | Grafana dashboard JSON files |
| `images/` | Screenshots |





## Credits
The Java application comes from my trainer's repository: <link to the trainer's repository>.
