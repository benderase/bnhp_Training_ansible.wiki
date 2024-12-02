Here’s an Ansible exercise to create or update the `/etc/motd` file with the text **"Ansible managed node header"**.

---

### **Exercise: Create or Update the `/etc/motd` File**
#### Objective  
Ensure the `/etc/motd` file contains the message **"Ansible managed node header"** to display a consistent login banner across all managed nodes.

---

### **Playbook File: `update_motd.yml`**
```yaml
- name: Update /etc/motd with a custom message
  hosts: all
  become: yes
  tasks:
    - name: Create or update /etc/motd file
      copy:
        content: "Ansible managed node header\n"
        dest: /etc/motd
        owner: root
        group: root
        mode: '0644'
```

---

### **Explanation**  
1. **Create or Update `/etc/motd`**:  
   - The `copy` module ensures that the specified content is written to `/etc/motd`.  
   - `content`: Specifies the exact text to be written to the file.  
   - `dest`: Target path (`/etc/motd`).  
   - `owner` & `group`: Ensures the file is owned by the `root` user and group.  
   - `mode`: Sets the permissions to `0644` (readable by all users, writable by the owner).

---

### **Commands to Run**  
```bash
ansible-playbook -i inventory update_motd.yml
```

---

### **Expected Outcome**  
1. The `/etc/motd` file on all managed nodes contains:  
   ```
   Ansible managed node header
   ```
2. When users log into the nodes, this message appears as the system banner (depending on the system configuration).

---
