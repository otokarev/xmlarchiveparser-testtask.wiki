**ATTENTION**: It is oneshot installation, if you run this deployment process over existing installation all data will be removed

**Prerequisites**: 

* `virtualbox` installed
* `vagrant` installed
* `ansible` installed (works at least with v2.2.0)


**Notes**: these three nodes will have ips: 192.168.2.2-4, if you want change the ips, modify `Vagrantfile`

Add following lines in `/etc/hosts`
```
192.168.2.2 cassandra2.localhost
192.168.2.3 cassandra3.localhost
192.168.2.4 cassandra4.localhost
192.168.2.5 opscenter5.localhost
```

To launch 3 CentOS server run:
```
vagrant up
```
from project root directory

To install required Cassandra software run:
```
ansible-playbook -i hosts playbooks/cassandra-node.yml
```

To install OpsCenter:
```
ansible-playbook -i hosts playbooks/opscenter-node.yml
```

Go to `opscenter5.localhost:8888` in browser and add an existing cluster, just mention any IP of it, e.g. `192.168.2.2`