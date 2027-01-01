# Day03 백업·복원 자료

이 페이지는 **Day03 백업·복원 자료의 고정 안내 주소**입니다. 출간 후에도 같은 주소에서 최신 검증 자료와 변경 사항을 확인합니다.
확인 기준일: 2027-01-01. 이 페이지는 자동 업데이트 실행기가 아니며, 검증 후 안내하는 릴리스를 갱신합니다.

## 현재 검증된 자료

- 용도: Day03 완료 폴더·DB 백업과 Day04에서 Day03으로 돌아가는 복원
- 버전: `day04-backup-restore-tools-20270101-r2`
- [릴리스와 변경 안내](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/tag/day04-backup-restore-tools-20270101-r2)
- [도구 ZIP](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/download/day04-backup-restore-tools-20270101-r2/day04-backup-restore-tools-20270101-r2.zip)
- [체크섬](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/download/day04-backup-restore-tools-20270101-r2/checksums.sha256) · [사용 안내 README](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/download/day04-backup-restore-tools-20270101-r2/README.md) · [검증 범위 VALIDATION](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/download/day04-backup-restore-tools-20270101-r2/VALIDATION.md)
- ZIP SHA-256: `3f6565829304f9c98e1a890e0577787a10631d65294cdf3a125205b9f3ee37cd`

GitHub의 `Source code (zip)`은 사용하지 않습니다. 위의 **도구 ZIP**을 받습니다.

## AI와 준비하기

1. 기존 대화·결과 기록에서 이미 검사한 자료를 찾습니다. 같은 자료가 있으면 재사용합니다.
2. 자료가 없거나 현재 작업에 필요한 교정이 빠진 경우에만 위 릴리스의 README·VALIDATION과 변경 사항을 확인합니다. 기존 백업 형식·지원 범위에 맞지 않으면 중단합니다.
3. 도구 ZIP과 같은 릴리스의 체크섬을 대조하고 프로젝트·기존 백업 밖의 새 자료 폴더에 해제합니다. 기존 프로젝트나 자료 폴더에 덮어쓰지 않습니다.
4. 자료 폴더의 `check_materials.ps1`에서 `PASS D04-BACKUP-RESTORE-MATERIALS`와 종료 코드 `0`을 확인합니다.
5. 자료 폴더의 `checkpoints/day03_backup_guide.md와 checkpoints/day03_restore_guide.md`를 읽고 **Day03 실행기**의 실제 절대 경로와 파일 존재 여부를 확인합니다. 자료를 옮겼다면 명령에도 새 경로를 사용합니다.

자료 검사 표시는 공통 키트의 `D04`이며, 실제 Day03 백업·복원 판정은 `D03`를 사용합니다.
백업 실행기는 `checkpoints/backup_day03_completion.ps1`, 복원 실행기는 `checkpoints/restore_day03_completion.ps1`입니다.
같은 묶음에 Day04 도구도 있지만 Day03 작업에는 Day03 실행기를 사용합니다.

## 실행과 결과 기록

- 원고의 중단한 단계로 돌아가 원본·DB 식별자·새 백업/보존 위치와 중지할 서비스를 확인하고 승인 후 진행합니다. 비밀번호는 로컬 숨김 입력으로만 넣습니다.
- 실행 중인 도구는 교체하지 않습니다. 버전 이름·경로·표시 개선만으로 완료한 Core·백업을 반복하지 않습니다.
- 실패하면 원본·부분 사본·보고서를 보존하고 자동 재실행하지 않습니다. 설치 SQL 재실행·키 변경·임의 덤프로 우회하지 않습니다.
- 실제 판정·종료 코드·사용한 도구 버전/경로·묶음 ID·오류·미확인을 결과 기록에 남깁니다. 기존 기록과 완료된 백업 묶음 내부는 보존합니다.

자료 검사·백업·복원·앱 확인은 각각 다른 결과입니다. 원격 Supabase·실제 독자 백업/복원·앱·독립 독자 검수는 현재 자료의 검증 범위에 포함되지 않습니다. 상세 근거는 VALIDATION을 확인합니다.

## 이전 버전과 재현

현재 연결한 버전은 [출간 전 검증 기준 버전](https://github.com/totobabycomanch-droid/franchise-erp-downloads/releases/tag/day04-backup-restore-tools-20270101-r2)으로 보존합니다. 새 자료를 안내하더라도 이 릴리스와 첨부물은 교체하지 않습니다.
기존 백업 복구에는 기록에 남긴 도구 버전과 호환성을 먼저 확인합니다. 이름에 `latest`가 있다는 이유만으로 임의의 릴리스를 사용하지 않습니다.

[다른 Day 자료와 갱신 원칙](README.md)
