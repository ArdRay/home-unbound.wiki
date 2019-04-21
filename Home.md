## Home DNS documentation

### Adblocking update script
```
echo 'server:' > ads.conf
curl --silent https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts | grep '^0\.0\.0\.0' | awk '{print "  local-zone: \""$2"\" redirect\n  local-data: \""$2" A 0.0.0.0\""}' >> ads.conf
```