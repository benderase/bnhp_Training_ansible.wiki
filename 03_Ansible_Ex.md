### **Exercise 3: Roles and Modular Playbooks**  
**Objective**: Teach the team to organize Ansible projects using roles.  
1. Create a role to set up a web server (e.g., Nginx or Apache).  
2. Include tasks, handlers, and templates in the role.  
3. Run the role in a playbook.  

**Expected Output**: A structured role-based project directory and a deployed, running web server on all nodes.

#### Objective  
Organize the project using roles for better scalability.  

#### **Create the Role Structure**  
```bash
ansible-galaxy init nginx_setup
```

#### **Role Files**  
- `nginx_setup/tasks/main.yml`:  
  ```yaml
  - name: Install Nginx
    include_tasks: install.yml

  - name: Configure Nginx
    include_tasks: configure.yml
  ```
  
- `nginx_setup/tasks/install.yml`:  
  ```yaml
  - name: Install Nginx
    apt:
      name: nginx
      state: present
    when: ansible_os_family == "Debian"

  - name: Install Nginx
    yum:
      name: nginx
      state: present
    when: ansible_os_family == "RedHat"
  ```

- `nginx_setup/tasks/configure.yml`:  
  ```yaml
  - name: Deploy default configuration
    template:
      src: default.conf.j2
      dest: /etc/nginx/conf.d/default.conf
    notify: Restart Nginx
  ```

#### **Main Playbook: `site.yml`**  
```yaml
- name: Set up Nginx using roles
  hosts: all
  become: yes
  roles:
    - nginx_setup
```

#### **Commands to Run**  
```bash
ansible-playbook -i inventory site.yml
```
