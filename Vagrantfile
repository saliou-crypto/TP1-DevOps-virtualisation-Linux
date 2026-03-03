Vagrant.configure("2") do |config|

  config.vm.define "srv-web" do |web|
    web.vm.box = "perk/ubuntu-2204-arm64"
    web.vm.hostname = "srv-web"

    web.vm.network "forwarded_port", guest: 22, host: 2222, id: "ssh"
    web.vm.network "forwarded_port", guest: 8080, host: 8888

    web.vm.provider "qemu" do |qe|
      qe.arch = "aarch64"
      qe.machine = "virt,accel=hvf"
      qe.cpu = "host"
      qe.net_device = "virtio-net-pci"
      qe.memory = "2048"
      qe.smp = "2"
      qe.ssh_port = "2222"
    end
  end

end