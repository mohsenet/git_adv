### Check that is the 22 port block

check
```bash
git clone git@github.com:mohsenet/attention_is_all_you_need.git
ssh -T git@github.com
ssh -T -p 443 git@ssh.github.com
```

If 22 port blocked, use with 443
```bash
git clone ssh://git@ssh.github.com:443/mohsenet/attention_is_all_you_need.git
```
