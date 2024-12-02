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
