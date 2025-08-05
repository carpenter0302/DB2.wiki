### 在C槽找出前10大的檔案
`Get-ChildItem -Path C:\ -Recurse -Force -ErrorAction SilentlyContinue |`<br>
`    Where-Object {-not $_.PSIsContainer} |`<br>
`    Sort-Object Length -Descending |`<br>
`    Select-Object -First 10 `
