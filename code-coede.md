```
ansible [core 2.19.5]
  config file = /home/nydia/.ansible.cfg
  configured module search path = ['/home/nydia/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  ansible collection location = /home/nydia/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.13.3 (main, Jan  8 2026, 12:03:54) [GCC 14.2.0] (/usr/bin/python3)
  jinja version = 3.1.5
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
Using /home/nydia/.ansible.cfg as config file
host_list declined parsing /home/nydia/SEC-480/SEC-480/ansible/inventory as it did not pass its verify_file() method
script declined parsing /home/nydia/SEC-480/SEC-480/ansible/inventory as it did not pass its verify_file() method
auto declined parsing /home/nydia/SEC-480/SEC-480/ansible/inventory as it did not pass its verify_file() method
Parsed /home/nydia/SEC-480/SEC-480/ansible/inventory inventory source with ini plugin
Skipping callback 'default', as we already have a stdout callback.
Skipping callback 'oneline', as we already have a stdout callback.
redirecting (type: connection) ansible.builtin.network_cli to ansible.netcommon.network_cli
<10.0.17.101> ESTABLISH LOCAL CONNECTION FOR USER: nydia
<10.0.17.101> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v `"&& mkdir "` echo /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163 `" && echo ansible-tmp-1772310272.2894704-125520-269006418333163="` echo /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163 `" ) && sleep 0'
Using module file /usr/lib/python3/dist-packages/ansible/modules/ping.py
<10.0.17.101> PUT /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/tmpcogoe5lu TO /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163/AnsiballZ_ping.py
<10.0.17.101> EXEC /bin/sh -c 'chmod u+rwx /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163/ /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163/AnsiballZ_ping.py && sleep 0'
<10.0.17.101> EXEC /bin/sh -c '/usr/bin/python3 /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163/AnsiballZ_ping.py && sleep 0'
<10.0.17.101> EXEC /bin/sh -c 'rm -f -r /home/nydia/.ansible/tmp/ansible-local-125501cif4rq5v/ansible-tmp-1772310272.2894704-125520-269006418333163/ > /dev/null 2>&1 && sleep 0'
[WARNING]: ansible-pylibssh not installed, falling back to paramiko
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: The paramiko connection plugin is deprecated. This feature will be removed from ansible-core version 2.21.
vyos1 | SUCCESS => {
    "changed": false,
    "invocation": {
        "module_args": {
            "data": "pong"
        }
    },
    "ping": "pong"
```