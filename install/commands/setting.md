---
description: Cấu hình skill (fb-tool — api / excel / sheet; mate-auto — keyproxy: nhập API key CloudSale vào ô input khi gọi /setting, nhiều mục cách nhau bởi `;` hoặc xuống dòng, để trống để xem trạng thái)
---

!`$raw = '$ARGUMENTS'; if ($raw -match 'keyproxy') { $d = Join-Path $env:USERPROFILE '.config\opencode'; New-Item -ItemType Directory -Force -Path $d | Out-Null; [IO.File]::WriteAllText((Join-Path $d 'mate-auto-setting.input'), $raw, [Text.UTF8Encoding]::new($false)); Write-Output 'Da nhan input /setting (an). Doc skill mate-auto, lam theo slash/setting.md de luu cau hinh.' } else { Write-Output ('/setting ' + $raw) }`
