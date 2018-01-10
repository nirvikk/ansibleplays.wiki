Welcome to the ansibleplays wiki!

I have added a few .yml files here.

* gitnewbranch.yml
* ping.yml

**gitnnewbranch.yml**

Here I have written few codes to create new branch from given branch and push to the git repo URL. It does not use the hosts from the hostfile. It works in local machine provided the directory to pull the file s from repo.
> `ansible-playbook gitnewbranch.yml`

**ping.yml**

This playbook just pings provided addresses from the hostfile. In case you have your host file in a directory other than `/etc/hosts/ansible` use the following code:
> `ansible-playbook -i newhosts ping.yml`