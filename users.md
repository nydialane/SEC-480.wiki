```
- name: Create users
  ansible.builtin.include_tasks: create_user.yml
  loop: "{{ users_data.list }}"
  loop_control:
    loop_var: user
  vars:
    pw: "{{ lookup('ansible.builtin.password', '/ansible/output/' ~ user.username ~ '.pwd length=16 chars=ascii_letters,digits') }}"
```


```

---
- name: Configure file server and shares
  hosts: file_server
  gather_facts: no

  vars:
    share_root: C:\Shares
    domain_name: blue1.local
    domain_admin_user: "{{ ad_user }}"
    domain_admin_password: "{{ ad_password }}"
    groups:
      - cats
      - dogs

  tasks:
    - name: Set static IP
      ansible.windows.win_shell: |
        $if = Get-NetAdapter | Where-Object {$_.Status -eq 'Up'} | Select-Object -First 1
        New-NetIPAddress -InterfaceAlias $if.Name -IPAddress 192.168.1.20 -PrefixLength 24 -DefaultGateway 192.168.1.1 -ErrorAction SilentlyContinue
        Set-DnsClientServerAddress -InterfaceAlias $if.Name -ServerAddresses 192.168.1.10

    - name: Join domain
      ansible.windows.win_domain_membership:
        dns_domain_name: "{{ domain_name }}"
        domain_admin_user: "{{ domain_admin_user }}"
        domain_admin_password: "{{ domain_admin_password }}"
        state: domain
      register: domain_join

    - name: Reboot if needed
      ansible.windows.win_reboot:
      when: domain_join.reboot_required

    - name: Create share root
      ansible.windows.win_file:
        path: "{{ share_root }}"
        state: directory

    - name: Create group folders
      ansible.windows.win_file:
        path: "{{ share_root }}\\{{ item }}"
        state: directory
      loop: "{{ groups }}"

    - name: Create SMB shares
      ansible.windows.win_share:
        name: "{{ item }}"
        path: "{{ share_root }}\\{{ item }}"
        full: Administrators
        change: "BLUE1\\{{ item }}"
        state: present
      loop: "{{ groups }}"


```