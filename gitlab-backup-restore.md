## Backup
1. 備份
docker exec -t gitlab gitlab-backup create

2. 確認檔案
docker exec -it gitlab bash <br>
ls  /var/opt/gitlab/backups

## Restore
