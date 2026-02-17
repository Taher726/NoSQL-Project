# Hadoop + HBase + Kafka Cluster

Vagrant + Ansible setup that spins up a 7-node cluster with Hadoop/HDFS, HBase, Zookeeper, Kafka, and a monitoring stack (Prometheus + Grafana). Everything is provisioned automatically — just `vagrant up` and wait.

## Architecture

7 VMs on a private `192.168.10.0/24` network:

**Hadoop / HBase nodes:**

| VM | IP | What it runs |
|----|-----|-------------|
| namenode | 192.168.10.10 | HDFS NameNode, YARN ResourceManager, HBase Master |
| datanode1 | 192.168.10.11 | HDFS DataNode, YARN NodeManager, HBase RegionServer |
| datanode2 | 192.168.10.12 | HDFS DataNode, YARN NodeManager, HBase RegionServer |

**Zookeeper / Kafka nodes:**

| VM | IP | What it runs |
|----|-----|-------------|
| zk-kafka-1 | 192.168.10.20 | Zookeeper (id=1), Kafka broker |
| zk-kafka-2 | 192.168.10.21 | Zookeeper (id=2), Kafka broker |
| zk-kafka-3 | 192.168.10.22 | Zookeeper (id=3), Kafka broker |

**Processor node:**

| VM | IP | What it runs |
|----|-----|-------------|
| processor | 192.168.10.30 | Prometheus, Grafana, NLP processor |

The data flow looks roughly like this:

```
Kafka --> NLP Processor --> HBase (storage)
          (port 8000)  \
                        --> Prometheus (port 9090) --> Grafana (port 3000)
```

## Prerequisites

- [Vagrant](https://www.vagrantup.com/downloads) (>= 2.2)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (>= 6.0)
- ~16 GB RAM free (namenode gets 4 GB, the rest get 2 GB each)
- ~50 GB disk space

## Software versions

| Component | Version |
|-----------|---------|
| Ubuntu | 18.04 (Bionic) |
| Java | OpenJDK 8 |
| Hadoop | 3.3.6 |
| HBase | 2.2.7 |
| Zookeeper | 3.8.4 |
| Kafka | 3.3.2 |
| Prometheus | 2.47.0 |
| Grafana | latest (from apt repo) |

## Getting started

```bash
git clone <repo-url>
cd hadoop_cluster
vagrant up
```

First run takes a while (15-30 min) since it downloads the base box and all the tarballs. Ansible runs automatically at the end of provisioning for each group of nodes.

Once it's done, these UIs should be accessible from your host:

| URL | What |
|-----|------|
| http://localhost:9870 | HDFS NameNode |
| http://localhost:8088 | YARN ResourceManager |
| http://localhost:16010 | HBase Master |
| http://localhost:9090 | Prometheus |
| http://localhost:3000 | Grafana (admin/admin) |

## Project structure

```
├── Vagrantfile
└── ansible/
    ├── ansible.cfg
    ├── inventory/
    │   └── hosts.ini
    ├── playbooks/
    │   ├── hadoop.yml
    │   ├── hbase.yml
    │   ├── zookeeper.yml
    │   ├── kafka.yml
    │   └── processor.yml
    └── roles/
        ├── hadoop/            # HDFS + YARN setup
        ├── hbase/             # HBase master + regionservers
        ├── zookeeper/         # 3-node ZK ensemble
        ├── kafka/             # Kafka brokers (one per ZK node)
        ├── prometheus/        # Prometheus server
        └── processor/         # Grafana + datasource config
```

Each role has `tasks/`, `templates/`, `vars/`, and `handlers/` (where applicable).

## Usage

### SSH into nodes

```bash
vagrant ssh namenode
vagrant ssh datanode1
vagrant ssh zk-kafka-1
vagrant ssh processor
```

### Hadoop / HDFS

```bash
vagrant ssh namenode
sudo su - hadoop
start-dfs.sh
start-yarn.sh
hdfs dfsadmin -report
```

### HBase

```bash
vagrant ssh namenode
sudo su - hadoop
$HBASE_HOME/bin/start-hbase.sh
$HBASE_HOME/bin/hbase shell
```

Some HBase shell basics:

```ruby
create 'my_table', 'cf1'
put 'my_table', 'row1', 'cf1:name', 'test'
scan 'my_table'
get 'my_table', 'row1'
disable 'my_table'
drop 'my_table'
```

### Zookeeper

```bash
vagrant ssh zk-kafka-1
echo ruok | nc localhost 2181     # should print "imok"
echo stat | nc localhost 2181
```

### Kafka

Kafka brokers listen on port 9092. The Zookeeper quorum used is `zk-kafka-1:2181,zk-kafka-2:2181,zk-kafka-3:2181`. Default topic config: 3 partitions, replication factor 2.

```bash
vagrant ssh zk-kafka-1
# list topics
/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list

# create a topic
/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic test --partitions 3 --replication-factor 2
```

## Configuration

Most things can be tweaked in the `vars/main.yml` of each role:

- **Hadoop**: `ansible/roles/hadoop/vars/main.yml` — version, replication factor, paths
- **HBase**: `ansible/roles/hbase/vars/main.yml` — version, ports, regionserver list
- **Zookeeper**: `ansible/roles/zookeeper/vars/main.yml` — version, ports, node list
- **Kafka**: `ansible/roles/kafka/vars/main.yml` — version, partitions, replication
- **Prometheus**: `ansible/roles/prometheus/vars/main.yml` — version, scrape targets/interval
- **Grafana**: `ansible/roles/processor/vars/main.yml` — port, admin credentials

VM resources (memory, CPUs) are set at the top of the `Vagrantfile`.

## Port forwarding

These ports are forwarded from the host to their respective guest VMs:

| Host port | Guest VM | Service |
|-----------|----------|---------|
| 9870 | namenode | HDFS Web UI |
| 8088 | namenode | YARN Web UI |
| 16010 | namenode | HBase Master Web UI |
| 9090 | processor | Prometheus |
| 3000 | processor | Grafana |
| 8000 | processor | NLP processor metrics |

## Cluster management

```bash
vagrant status          # check VM states
vagrant halt            # stop all VMs
vagrant up              # start all VMs
vagrant destroy -f      # tear everything down
vagrant provision namenode   # re-run ansible on a specific node
```

## Troubleshooting

**VMs won't start** — make sure VirtualBox is installed and hardware virtualization (VT-x/AMD-V) is enabled in your BIOS. Also check you have enough RAM.

**Provisioning fails** — run `vagrant provision` to retry. SSH key copying can be flaky if VMs come up in unexpected order; a second `vagrant provision` usually fixes it.

**Services not running** — SSH in and check:
```bash
jps                              # list Java processes
cat /opt/hadoop/logs/*.log       # Hadoop logs
cat /var/log/hbase/*.log         # HBase logs
cat /var/log/zookeeper/*.log     # Zookeeper logs
```

**HBase can't reach Zookeeper** — verify the ZK nodes are up and port 2181 is reachable from the hadoop nodes (`nc -zv zk-kafka-1 2181`).
