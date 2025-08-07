## Backup
1. 備份 <br>
`docker exec -t gitlab gitlab-backup create`

2. 確認檔案 <br>
`docker exec -it gitlab bash` <br>
`ls  /var/opt/gitlab/backups`

## Restore
### 1. 到外層確認以下路徑是否存在，沒有的話建立起來 <br>
`cd  /srv/gitlab/data/backups/`<br>
### 2. 進到 container(gitlab) 裡，暫停 DB 相關連線服務，確認只關掉上述服務 <br>
`docker exec -it gitlab bash` <br>
`gitlab-ctl stop puma` <br>
`gitlab-ctl stop sidekiq` <br>
`gitlab-ctl status` <br>
### 3. 還原 <br> 
`gitlab-backup restore BACKUP=1704810663_2024_01_09_16.5.1` <br>
### 4. 重新載入設定檔並確認 gitlab <br>
`gitlab-ctl restart` <br>
`gitlab-rake gitlab:check SANITIZE=true` <br>
`gitlab-rake gitlab:artifacts:check` <br>
`gitlab-rake gitlab:lfs:check` <br>
`gitlab-rake gitlab:uploads:check` <br>
### 5. 重啟 gitlab 服務 <br>
`docker restart gitlab`

