# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  
  # ---------- Máquina controladora ----------
  config.vm.define "control-node" do |control|
    control.vm.box = "bento/ubuntu-22.04"
    control.vm.hostname = "control-node"
    control.vm.network "private_network", ip: "192.168.100.10"
    
    control.vm.provider "virtualbox" do |vb|
      vb.name = "control-node"
      vb.cpus = 2
      vb.memory = 2048
    end

    # Compartimos la carpeta del proyecto con la VM para acceder a terraform/ y ansible/
    control.vm.synced_folder ".", "/vagrant", type: "virtualbox"
  end

  # ---------- Máquina objetivo (web-node) ----------
  config.vm.define "web-node" do |web|
    web.vm.box = "bento/ubuntu-22.04"
    web.vm.hostname = "web-node"
    web.vm.network "private_network", ip: "192.168.100.11"

    web.vm.provider "virtualbox" do |vb|
      vb.name = "web-node"
      vb.cpus = 1
      vb.memory = 1024
    end
  end

end