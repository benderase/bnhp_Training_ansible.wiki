### **Exercise 6: Debugging and Troubleshooting**  
#### Objective  
Learn to debug Ansible tasks and use facts for dynamic inventory management.  


#### **Playbook File: `debug_playbook.yml`**  
```yaml
- name: Debugging and troubleshooting tasks
  hosts: all
  become: yes
  tasks:
    - name: Show OS and version
      debug:
        msg: "This host is running {{ ansible_distribution }} {{ ansible_distribution_version }}"

    - name: Fail if a condition is not met
      fail:
        msg: "This playbook supports only Debian-based systems!"
      when: ansible_os_family != "Debian"
```

#### **Commands to Run**  
```bash
ansible-playbook -i inventory debug_playbook.yml
```
