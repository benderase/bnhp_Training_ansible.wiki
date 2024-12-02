Let’s extend the playbook to dynamically include the hostname and other system details in the `/etc/motd` file using Ansible facts and Jinja2 templates.

---

### **Exercise: Dynamic `/etc/motd` with Hostname and System Details**
#### Objective  
Create a `/etc/motd` file that includes dynamic information like the hostname, IP address, and a custom message.

---

### **Template File: `motd.j2`**
Create a Jinja2 template file named `motd.j2`:

```jinja2
****************************************************
* Ansible Managed Node Header                     *
****************************************************
Welcome to {{ ansible_hostname }}!
System Information:
- Hostname: {{ ansible_hostname }}
- IP Address: {{ ansible_default_ipv4.address }}
- Operating System: {{ ansible_distribution }} {{ ansible_distribution_version }}
****************************************************
```

---

### **Playbook File: `dynamic_motd.yml`**
```yaml
- name: Create dynamic /etc/motd
  hosts: all
  become: yes
  tasks:
    - name: Deploy dynamic /etc/motd file
      template:
        src: motd.j2
        dest: /etc/motd
        owner: root
        group: root
        mode: '0644'
```

---

### **Explanation**
1. **Template (`motd.j2`)**:
   - Contains placeholders for dynamic values using Ansible facts (`ansible_hostname`, `ansible_default_ipv4.address`, etc.).
   - Facts are automatically gathered by Ansible during playbook execution.

2. **Playbook**:
   - Uses the `template` module to render the Jinja2 template with system-specific values and deploy it to `/etc/motd`.

3. **Dynamic Information Included**:
   - Hostname: `{{ ansible_hostname }}`.
   - IP Address: `{{ ansible_default_ipv4.address }}`.
   - Operating System: `{{ ansible_distribution }} {{ ansible_distribution_version }}`.

---

### **Commands to Run**
1. Save the `motd.j2` template in the same directory as the playbook or in a subdirectory like `templates/`.  
2. Run the playbook:  
   ```bash
   ansible-playbook -i inventory dynamic_motd.yml
   ```

---

### **Expected Outcome**
1. The `/etc/motd` file on each managed node is updated with content like:

   ```
   ****************************************************
   * Ansible Managed Node Header                     *
   ****************************************************
   Welcome to node-1!
   System Information:
   - Hostname: node-1
   - IP Address: 192.168.1.10
   - Operating System: Ubuntu 20.04
   ****************************************************
   ```

2. The message dynamically reflects the details of each managed node.