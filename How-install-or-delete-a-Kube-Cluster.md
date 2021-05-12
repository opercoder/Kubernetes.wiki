# Install
**1) Run ansible's playbook on kube hosts.**
``` bash
ansible-playbook kubernetes_install.yml
```
**kubernetes_install.yml**
``` bash
- hosts: kube
  become: true
  strategy: free
  tasks:
    - name: Обновляем apt cache
      shell: 'apt-get clean && apt-get update'
    - name: Установка Kubernetes
      ansible.builtin.shell: |
        apt-get install -y apt-transport-https ca-certificates curl
        curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
        echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
        apt-get update
        apt-get install -y kubelet kubeadm kubectl
        apt-mark hold kubelet kubeadm kubectl
        mkdir /etc/docker
        exit 0
    - name: Change Docker daemon.json
      ansible.builtin.copy:
        src: /etc/ansible/daemon.json
        dest: /etc/docker/daemon.json
        follow: yes
    - name: Перезапускаем Docker
      shell: 'systemctl enable docker && systemctl daemon-reload && systemctl restart docker'
    - name: Отключаем swap на Ubuntu 18.04
      shell: 'if [ -f "/swap.img" ] ; then swapoff -v /swap.img; fi && sed -i /swap/d /etc/fstab && if [ -f "/swap.img" ] ; then rm /swap.img; fi'
    - name: Install packages
      apt: 
        pkg:
          - vim
          - htop
          - docker.io
```
**daemon.json**
``` bash
{ 
  "exec-opts": ["native.cgroupdriver=systemd"],  
  "log-driver": "json-file",  
  "log-opts": {  
    "max-size": "100m"  
  },  
  "storage-driver": "overlay2"  
}  
```

**2) Run Cluster**\
[HowTo](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)  
On a control-plane node:
`kubeadm init --control-plane-endpoint=cluster-endpoint`  
If you run the command without control-plane-endpoint, highly available cluster will not be supported by kubeadm.  
On other worker node:
`kubeadm join arguments-returned-from-init`


***

# Delete
``` bash
ansible-playbook kubernetes_delete.yml
```
**kubernetes_delete.yml**

    - hosts: kube 
      become: true
      strategy: free
      tasks:
        - name: Удаление Kubernetes
          ansible.builtin.shell: |
            echo -y | kubeadm reset
            apt-get purge -y --allow-change-held-packages kubelet kubeadm kubectl kube*
            apt-get -y autoremove
            rm -rf /home/user/.kube
