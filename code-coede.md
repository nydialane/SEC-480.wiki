```
[WARNING]: ansible-pylibssh not installed, falling back to paramiko
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: The paramiko connection plugin is deprecated. This feature will be removed from ansible-core version 2.21.
[ERROR]: Task failed: Action failed: Failed to authenticate: Bad authentication type; allowed types: ['publickey', 'keyboard-interactive']
Origin: <adhoc 'vyos.vyos.vyos_command' task>

{'action': 'vyos.vyos.vyos_command', 'args': {'commands': "['show version']"}, 'timeout': 0, 'async_val': 0, 'poll': 15}

vyos1 | FAILED! => {
    "changed": false,
    "msg": "Failed to authenticate: Bad authentication type; allowed types: ['publickey', 'keyboard-interactive']"
}
```