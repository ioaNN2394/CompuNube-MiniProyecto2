Vagrant.configure("2") do |config|
  config.vm.define "control-node" do |ctl|
    ctl.vm.box = "bento/ubuntu-22.04"
    ctl.vm.hostname = "control-node"
    ctl.vm.network :private_network, ip: "192.168.56.10"

 
    ctl.vm.synced_folder "./terraform", "/home/vagrant/iac",
                         owner: "vagrant", group: "vagrant"
    ctl.vm.synced_folder "./ansible", "/home/vagrant/ansible",
                         owner: "vagrant", group: "vagrant"

    ctl.vm.provision "shell", inline: <<'SHELL'
set -euxo pipefail

# Paquetes base + Ansible
sudo apt-get update -y
sudo apt-get install -y ansible curl gnupg software-properties-common unzip rsync

# Terraform (repo oficial)
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null
sudo apt-get update -y && sudo apt-get install -y terraform

# Azure CLI (si usarás azurerm)
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Clave SSH para Terraform/Ansible
sudo -u vagrant mkdir -p /home/vagrant/.ssh
if [ ! -f /home/vagrant/.ssh/id_rsa ]; then
  sudo -u vagrant ssh-keygen -t rsa -b 4096 -N "" -f /home/vagrant/.ssh/id_rsa
fi
chmod 700 /home/vagrant/.ssh
chmod 600 /home/vagrant/.ssh/id_rsa
chmod 644 /home/vagrant/.ssh/id_rsa.pub

# Asegura permisos (por si el provider monta como root)
sudo chown -R vagrant:vagrant /home/vagrant/iac /home/vagrant/ansible || true

echo ">>> Listo. Tus archivos están en:"
echo "    - Terraform: /home/vagrant/iac"
echo "    - Ansible:   /home/vagrant/ansible"
echo "    Sugerido:"
echo "    terraform -chdir=/home/vagrant/iac init && terraform -chdir=/home/vagrant/iac apply -auto-approve"
echo "    ansible-playbook -i /home/vagrant/ansible/inventory.yml /home/vagrant/ansible/playbook.yml"
SHELL
  end
end
