### **Exercise 2: Variables and Templates**  
**Objective**: Introduce variables and Jinja2 templates for configuration management.  
1. Create a playbook that uses variables to define custom messages.  
2. Use a Jinja2 template to generate a configuration file (e.g., an `index.html` for a web server) with those variables.  
3. Deploy the configuration file to all nodes.  

**Expected Output**: A customized configuration file created on each managed node based on the variables.


#### Objective  
Use variables and Jinja2 templates to create a custom `index.html` file for Nginx.  

#### **Variable File: `vars.yml`**  
```yaml
site_title: "Welcome to My Custom Website"
site_message: "Hello from Ansible!"
```

#### **Template File: `index.html.j2`**  
```html
<html>
  <head><title>{{ site_title }}</title></head>
  <body>
    <h1>{{ site_message }}</h1>
  </body>
</html>
```

#### **Playbook File: `deploy_website.yml`**  
```yaml
- name: Deploy a custom website
  hosts: all
  become: yes
  vars_files:
    - vars.yml
  tasks:
    - name: Create custom index.html
      template:
        src: index.html.j2
        dest: /var/www/html/index.html
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

#### **Commands to Run**  
```bash
ansible-playbook -i inventory deploy_website.yml
```
