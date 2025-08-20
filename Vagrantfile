# -*- mode: ruby -*-
# vi: set ft=ruby :

# Cụm: 1 master + 2 worker, mạng private 192.168.56.0/24 (Host-Only)
# Yêu cầu: VirtualBox + Vagrant
# Box: Ubuntu 22.04 LTS
BOX_NAME = "ubuntu/jammy64"
POD_CIDR = "10.244.0.0/16"

NODES = {
  "k8s-master"  => { ip: "192.168.56.10", cpu: 2, ram: 3072, role: "master"  },
  "k8s-worker1" => { ip: "192.168.56.11", cpu: 2, ram: 2048, role: "worker"  },
  "k8s-worker2" => { ip: "192.168.56.12", cpu: 2, ram: 2048, role: "worker"  },
  "code"        => { ip: "192.168.56.13", cpu: 4, ram: 4096, role: "code"  }
}

COMMON_BOOTSTRAP = <<-SHELL
set -euxo pipefail

# 0) hostname theo tên máy Vagrant
sudo hostnamectl set-hostname $(hostname)

# 1) cập nhật & gói cần thiết
sudo apt-get update -y
sudo apt-get install -y apt-transport-https ca-certificates curl gpg lsb-release

# 2) tắt swap (k8s yêu cầu)
sudo swapoff -a
sudo sed -i '/\\sswap\\s/ s/^/#/' /etc/fstab

# 3) kernel modules + sysctl cho k8s
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# 4) containerd
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
sudo bash -c "containerd config default > /etc/containerd/config.toml"
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl enable --now containerd

# 5) repo & cài kubeadm/kubelet/kubectl (v1.30 stable)
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update -y
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
SHELL

MASTER_BOOTSTRAP = <<-SHELL
set -euxo pipefail

# 1) init control-plane (quảng bá đúng IP host-only)
sudo kubeadm init \
  --pod-network-cidr=#{POD_CIDR} \
  --kubernetes-version stable-1.30 \
  --apiserver-advertise-address=192.168.56.10 \
  --control-plane-endpoint=192.168.56.10:6443

# 2) cấu hình kubectl cho user vagrant
mkdir -p /home/vagrant/.kube
sudo cp /etc/kubernetes/admin.conf /home/vagrant/.kube/config
sudo cp /etc/kubernetes/admin.conf /vagrant/config_k8s_master
sudo chown vagrant:vagrant /home/vagrant/.kube/config

# 3) cài CNI (Flannel)
# sudo -u vagrant kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
sudo -u vagrant kubectl apply -f /vagrant/kube-flannel.yml

# 4) tạo lệnh join cho worker, để trong thư mục đồng bộ /vagrant
sudo kubeadm token create --print-join-command > /vagrant/join.sh
sudo chmod +x /vagrant/join.sh
SHELL

WORKER_BOOTSTRAP = <<-SHELL
set -euxo pipefail

# đợi master tạo /vagrant/join.sh (timeout ~5 phút)
for i in $(seq 1 60); do
  if [ -f /vagrant/join.sh ]; then
    echo "Found /vagrant/join.sh"
    break
  fi
  echo "Waiting for /vagrant/join.sh ..."
  sleep 5
done

# join cluster
sudo bash /vagrant/join.sh
SHELL

CODE_BOOTSTRAP = <<-SHELL
sudo apt install -y python3.10-venv git
mkdir -p /home/vagrant/.kube
sudo cp /vagrant/config_k8s_master /home/vagrant/.kube/config
SHELL

Vagrant.configure("2") do |config|
  config.vm.box = BOX_NAME
  config.vm.synced_folder ".", "/vagrant", disabled: false  # dùng để chia sẻ join.sh

  NODES.each do |name, opts|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: opts[:ip]

      # if opts[:role] == "master"
      #   node.vm.network "forwarded_port", guest: 6443, host: 16443, auto_correct: true
      # end

      node.vm.provider "virtualbox" do |vb|
        vb.name   = name
        vb.cpus   = opts[:cpu]
        vb.memory = opts[:ram]
        vb.customize ["modifyvm", :id, "--ioapic", "on"]
      end

      # (A) Ánh xạ hosts để phân giải tên ổn định giữa các máy
      node.vm.provision "shell", inline: <<-SHELL
set -euxo pipefail
sudo bash -c 'cat >/etc/hosts <<EOF
127.0.0.1 localhost
#{NODES["k8s-master"][:ip]}  k8s-master
#{NODES["k8s-worker1"][:ip]} k8s-worker1
#{NODES["k8s-worker2"][:ip]} k8s-worker2
#{NODES["code"][:ip]} code
EOF'
SHELL

      # (B) Tắt UFW nếu có (tránh chặn 6443)
      node.vm.provision "shell", inline: "sudo ufw disable || true"

      # (C) Cài đặt chung
      node.vm.provision "shell", inline: COMMON_BOOTSTRAP

      # (D) Cố định node-ip cho kubelet theo IP host-only của từng máy
      node.vm.provision "shell", inline: <<-SHELL
set -euxo pipefail
echo "KUBELET_EXTRA_ARGS=--node-ip=#{opts[:ip]}" | sudo tee /etc/default/kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet
SHELL

      # (E) Khởi tạo master / join worker
      if opts[:role] == "master"
        node.vm.provision "shell", inline: <<-SHELL
      set -euxo pipefail
      if [ ! -f /etc/kubernetes/admin.conf ]; then
        #{MASTER_BOOTSTRAP}
      else
        echo "control-plane already initialized, skipping kubeadm init."
      fi
      SHELL
      elsif opts[:role] == "worker"
        node.vm.provision "shell", inline: <<-SHELL
      set -euxo pipefail
      if [ ! -f /etc/kubernetes/kubelet.conf ]; then
        #{WORKER_BOOTSTRAP}
      else
        echo "node already joined, skipping join."
      fi
      SHELL
      elsif opts[:role] == "code"
        node.vm.provision "shell", inline: <<-SHELL
      set -euxo pipefail
      # idempotent cho máy 'code'
      if [ ! -f /home/vagrant/.kube/config ]; then
        #{CODE_BOOTSTRAP}
      else
        echo "kubeconfig already present, skipping."
      fi
      SHELL
      end
    end
  end
end
