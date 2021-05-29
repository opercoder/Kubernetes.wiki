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
            apt-get purge -y --allow-change-held-packages kubelet kubeadm kubectl
            apt-get -y autoremove
            rm -rf /home/user/.kube
