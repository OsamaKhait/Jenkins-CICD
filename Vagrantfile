# -*- mode: ruby -*-
Vagrant.configure("2") do |config|

  # VM1 - Jenkins Master
  config.vm.define "jenkins-master" do |master|
    master.vm.box = "ubuntu/jammy64"
    master.vm.hostname = "jenkins-master"
    master.vm.network "private_network", ip: "192.168.56.10"
    master.vm.network "forwarded_port", guest: 8080, host: 8080
    master.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 2
      vb.name = "jenkins-master"
    end
  end

  # VM2 - Jenkins Agent
  config.vm.define "jenkins-agent" do |agent|
    agent.vm.box = "ubuntu/jammy64"
    agent.vm.hostname = "jenkins-agent"
    agent.vm.network "private_network", ip: "192.168.56.11"
    agent.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 2
      vb.name = "jenkins-agent"
    end
  end

  # Configuration SSH commune
  config.ssh.insert_key = false

  # Provisionning Python pour Ansible
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y python3 python3-apt
  SHELL
end
