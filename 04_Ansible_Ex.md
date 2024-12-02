### **Exercise 4: Advanced Concepts – Conditionals and Loops**  
**Objective**: Use conditionals, loops, and handlers to create dynamic playbooks.  
1. Write a playbook that:
   - Installs different packages on nodes based on their OS (e.g., `nginx` on Ubuntu and `httpd` on CentOS).  
   - Iterates over a list of tasks to configure multiple services.  
   - Triggers a handler to restart a service only if the configuration file changes.  
2. Test the playbook on a mixed-environment inventory.  

**Expected Output**: Services correctly configured and restarted only when necessary.

#### Objective  
Dynamically install different packages and configure multiple services.  

#### **Playbook File: `advanced_playbook.yml`**  
```yaml
- name: Advanced configuration with conditionals and loops
  hosts: all
  become: yes
  vars:
    packages:
      Debian: ["nginx", "curl"]
      RedHat: ["httpd", "wget"]
  tasks:
    - name: Install required packages
      package:
        name: "{{ item }}"
        state: present
      loop: "{{ packages[ansible_os_family] }}"

    - name: Create multiple configuration files
      copy:
        content: "This is {{ item }}"
        dest: "/tmp/{{ item }}.conf"
      loop:
        - service1
        - service2
        - service3
```

#### **Commands to Run**  
```bash
ansible-playbook -i inventory advanced_playbook.yml
```
