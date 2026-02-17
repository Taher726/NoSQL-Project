HADOOP_NODES = [
  { name: "namenode", ip: "192.168.10.10", memory: 4096, cpus: 2 },
  { name: "datanode1", ip: "192.168.10.11", memory: 2048, cpus: 1 },
  { name: "datanode2", ip: "192.168.10.12", memory: 2048, cpus: 1 },
]

ZK_KAFKA_NODES = [
  { name: "zk-kafka-1", ip: "192.168.10.20", memory: 2048, cpus: 2 },
  { name: "zk-kafka-2", ip: "192.168.10.21", memory: 2048, cpus: 1 },
  { name: "zk-kafka-3", ip: "192.168.10.22", memory: 2048, cpus: 1 },
]

PROCESSOR_NODE = [
  { name: "processor", ip: "192.168.10.30", memory: 2048, cpus: 2 }
]

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"

  # Common provisioning for all nodes
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y python3 python3-pip
  SHELL

  HADOOP_NODES.each do |node|
    config.vm.define node[:name] do |n|
      n.vm.hostname = node[:name]
      n.vm.network "private_network", ip: node[:ip]

      if node[:name] == "namenode"
        n.vm.network "forwarded_port", guest: 9870, host: 9870
        n.vm.network "forwarded_port", guest: 8088, host: 8088
        n.vm.network "forwarded_port", guest: 16010, host: 16010 #HBase master UI
      end

      n.vm.provider "virtualbox" do |vb|
        vb.memory = node[:memory]
        vb.cpus = node[:cpus]
        vb.name = node[:name]
      end

      n.vm.provision "shell", inline: <<-SHELL
        mkdir -p /home/vagrant/keys
        cp /vagrant/.vagrant/machines/namenode/virtualbox/private_key /home/vagrant/keys/namenode_key 2>/dev/null || true
        cp /vagrant/.vagrant/machines/datanode1/virtualbox/private_key /home/vagrant/keys/datanode1_key 2>/dev/null || true
        cp /vagrant/.vagrant/machines/datanode2/virtualbox/private_key /home/vagrant/keys/datanode2_key 2>/dev/null || true
        chmod 600 /home/vagrant/keys/* 2>/dev/null || true
        chown vagrant:vagrant /home/vagrant/keys/* 2>/dev/null || true
      SHELL


      # Run Ansible only if the last node is up
      if node[:name] == "datanode2"
        n.vm.provision "ansible_local" do |ansible|
          ansible.playbook = "ansible/playbooks/hadoop.yml"
          ansible.inventory_path = "ansible/inventory/hosts.ini"
          ansible.config_file = "ansible/ansible.cfg"
          ansible.limit = "all"
          ansible.verbose = "v"
          ansible.compatibility_mode = "2.0"
        end

        # Run HBase Ansible after Hadoop
        n.vm.provision "ansible_local" do |ansible|
          ansible.playbook = "ansible/playbooks/hbase.yml"
          ansible.inventory_path = "ansible/inventory/hosts.ini"
          ansible.config_file = "ansible/ansible.cfg"
          ansible.limit = "all"
          ansible.verbose = "v"
          ansible.compatibility_mode = "2.0"
        end
      end
    end
  end

  ZK_KAFKA_NODES.each do |node|
    config.vm.define node[:name] do |n|
      n.vm.hostname = node[:name]
      n.vm.network "private_network", ip: node[:ip]

      n.vm.provider "virtualbox" do |vb|
        vb.memory = node[:memory]
        vb.cpus = node[:cpus]
        vb.name = node[:name]
      end

      # Copy SSH keys for Ansible connectivity
      n.vm.provision "shell", inline: <<-SHELL
        mkdir -p /home/vagrant/keys
        cp /vagrant/.vagrant/machines/zk-kafka-1/virtualbox/private_key /home/vagrant/keys/zk-kafka-1_key 2>/dev/null || true
        cp /vagrant/.vagrant/machines/zk-kafka-2/virtualbox/private_key /home/vagrant/keys/zk-kafka-2_key 2>/dev/null || true
        cp /vagrant/.vagrant/machines/zk-kafka-3/virtualbox/private_key /home/vagrant/keys/zk-kafka-3_key 2>/dev/null || true
        chmod 600 /home/vagrant/keys/* 2>/dev/null || true
        chown vagrant:vagrant /home/vagrant/keys/* 2>/dev/null || true
      SHELL

      if node[:name] == "zk-kafka-3"
        n.vm.provision "ansible_local" do |ansible|
          ansible.playbook = "ansible/playbooks/zookeeper.yml"
          ansible.inventory_path = "ansible/inventory/hosts.ini"
          ansible.config_file = "ansible/ansible.cfg"
          ansible.limit = "all"
          ansible.verbose = "v"
          ansible.compatibility_mode = "2.0"
        end

        # Run Kafka Ansible after Zookeeper
        n.vm.provision "ansible_local" do |ansible|
          ansible.playbook = "ansible/playbooks/kafka.yml"
          ansible.inventory_path = "ansible/inventory/hosts.ini"
          ansible.config_file = "ansible/ansible.cfg"
          ansible.limit = "all"
          ansible.verbose = "v"
          ansible.compatibility_mode = "2.0"
        end
      end
    end
  end

  PROCESSOR_NODE.each do |node|
    config.vm.define node[:name] do |n|
      n.vm.hostname = node[:name]
      n.vm.network "private_network", ip: node[:ip]

      #Port forwarding
      n.vm.network "forwarded_port", guest: 3000, host: 3000 #For Grafana dashboard
      n.vm.network "forwarded_port", guest: 9090, host: 9090 #For Prometheus
      n.vm.network "forwarded_port", guest: 8000, host: 8000 #NLP metrics

      n.vm.provider "virtualbox" do |vb|
        vb.memory = node[:memory]
        vb.cpus = node[:cpus]
        vb.name = node[:name]
      end

      # Copy SSH keys for Ansible connectivity
      n.vm.provision "shell", inline: <<-SHELL
        mkdir -p /home/vagrant/keys
        cp /vagrant/.vagrant/machines/processor/virtualbox/private_key /home/vagrant/keys/processor_key 2>/dev/null || true
        chmod 600 /home/vagrant/keys/* 2>/dev/null || true
        chown vagrant:vagrant /home/vagrant/keys/* 2>/dev/null || true
      SHELL

      n.vm.provision "ansible_local" do |ansible|
        ansible.playbook = "ansible/playbooks/processor.yml"
        ansible.inventory_path = "ansible/inventory/hosts.ini"
        ansible.config_file = "ansible/ansible.cfg"
        ansible.limit = "all"
        ansible.verbose = "v"
        ansible.compatibility_mode = "2.0"
      end
    end
  end
end