# -*- mode: ruby -*-
Vagrant.configure("2") do |config|

  config.vm.box = "debian/bookworm64"
  config.vm.box_check_update = false
  config.vm.synced_folder ".", "/vagrant"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 3072
    vb.cpus = 1
    vb.gui = false
    vb.linked_clone = true
  end

  def create_vm(vm, hostname, ip)
    vm.vm.hostname = hostname
    vm.vm.network "private_network", ip: ip

    vm.vm.provider "virtualbox" do |vb|
      vb.name = hostname
    end

    vm.vm.provision "shell", inline: <<-SHELL
      export DEBIAN_FRONTEND=noninteractive
      apt-get update
      apt-get install -y vim wget unzip sudo

      grep -qxF "alias l='ls -lh --color=auto'" /home/vagrant/.bashrc || echo "alias l='ls -lh --color=auto'" >> /home/vagrant/.bashrc
      grep -qxF "alias l='ls -lh --color=auto'" /root/.bashrc || echo "alias l='ls -lh --color=auto'" >> /root/.bashrc

      echo "root:rootlab" | chpasswd
      echo "vagrant:vagrantlab" | chpasswd

      sed -i 's/^#\\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
      sed -i 's/^#\\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config

      systemctl restart ssh || systemctl restart sshd

      grep -q "192.168.56.10 rdst" /etc/hosts || echo "192.168.56.10 rdst" >> /etc/hosts
      grep -q "192.168.56.20 mysql" /etc/hosts || echo "192.168.56.20 mysql" >> /etc/hosts
    SHELL
  end

  config.vm.define "rdst" do |vm|
    create_vm(vm,"rdst","192.168.56.10")
  end

  config.vm.define "mysql" do |vm|
    create_vm(vm,"mysql","192.168.56.20")
  end
end
