Welcome to the 'son-install' wiki page.

This repo allows, among other features, the deployment of SONATA Service Platform (SP) in an automated way. 

The current release match the equivalent pre-5.0 'tng-devops' repository at 'https://github.com/sonata-nfv/tng-devops/roles/sp/tasks'

Due to builtin security features, all the micro-services passwords are encrypted with [Ansible Vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html)

1. Quick guide to deploy to the **localhost**

`$ ansible-playbook utils/deploy/sp.yml -e target=localhost -v --ask-vault-pass`

Look at the [asciinema](https://asciinema.org/docs/usage) record to watch a [deployment example of the SONATA SP](https://asciinema.org/connect/99fd5463-5b0b-40a5-b9ed-c78fe184c790).

2. Quick guide to deploy to an **Openstack** VIM

`$ ansible-playbook son-cmud.yml -e "ops=create plat=sp pop=alb proj=tango distro=xenial ver=latest" -v`

3. Quick guide to deploy to an **Kubernetes** VIM 

Hope it will be available for the next SONATA Rel. 5.0 announced for 2Q 2019

4. Full CMUD tool 

The CMUD structure is defined and allows you to Create, Manage, Upgrade and Destroy a full set of VNF/VAF as long as they exist as a Role. One interesting feature aims to implement Zero Touch Rollup Upgrade. However it was postponed for further study. 
