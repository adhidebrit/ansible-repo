My Ansible hands-on collection

use these cmd to check ansible

sudo dnf install -y ansible-core git
sudo systemctl disable --now httpd
ansible-galaxy collection install git+https://github.com/adhidebrit/ansible-repo.git,ansible-hands-on --force
ansible-playbook adhideb.handson.site
curl http://localhost