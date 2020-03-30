# Monitoring PKID
Jimber team is notified when
 - Storage monitoring using a python script when the free disk space drops. 
 - PKID availability monitoring with CABOT
   - fetching document and checking content
   - SSL certificates

# Backup process
A cronjob is running that takes automatic daily backups to google cloud storage.

# Restoring process
In case the running PKID is corrupt:
 - Fetch the latest backup from google cloud storage.
 - docker stop pkid
 - docker stop pkid_redis
 - tar xvf pkid_redis_backup.tar
 - redis-check-aof data/appendonly.aof
   - --fix if it is broken
 - sudo mv data/appendonly.aof /var/lib/docker/volumes/pkid-data/_data
 - cd /home/jonas/pkid && docker compose up -d