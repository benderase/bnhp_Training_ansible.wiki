### **Exercise 1: Writing and Running Playbooks**  
**Objective**: Learn the basics of YAML and create simple playbooks.  
1. Write a playbook to:
   - Install a package (e.g., `nginx` or `httpd`) on all managed nodes.
   - Start and enable the service.  
2. Run the playbook using the `ansible-playbook` command.  

**Expected Output**: The specified package should be installed and running on all nodes.


#### Objective  
Write a playbook to install `nginx` and ensure the service is started and enabled.  

#### **Playbook File: `install_nginx.yml`**  
```yaml
- name: Install and configure Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
      when: ansible_os_family == "Debian"

    - name: Install Nginx (CentOS)
      yum:
        name: nginx
        state: present
      when: ansible_os_family == "RedHat"

    - name: Ensure Nginx is started and enabled
      service:
        name: nginx
        state: started
        enabled: yes
```

#### **Commands to Run**  
```bash
ansible-playbook -i inventory install_nginx.yml
```
