# Monitoring PKID
 - Storage monitoring alerts the Jimber team when the free disk space drops. 
 - PKID availability monitoring with CABOT? -- TODO

# Backup process
A cronjob is running that takes automatic daily backups to google cloud storage.

# Restoring process
In case the running PKID is corrupt:
 - Fetch the latest backup from google cloud storage.
 - docker stop pkid
 - docker stop pkid_redis
 - tar xvf pkid_redis_backup.tar
 - sudo mv data/appendonly.aof /var/lib/docker/volumes/pkid-data/_data
 - docker compose up?