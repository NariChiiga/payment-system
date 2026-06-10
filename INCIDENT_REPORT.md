# Incident Report: Payment Commission Bug

## Bug Discovery
- Found using: [git bisect start; git bisect bad; git bisect good ; node test-payment.js && git bisect good || git bisect bad]
- Problematic commit: [e078792]
- Author: [NariChiiga]

## Root Cause
The bug was introduced in the "Optimize commission calculation" commit where:
1. Commission calculation was changed to return rate instead of amount
2. [Неправильно была объявлена функция commission]

## Fix Applied
- Reverted commit: [5f3a30e]
- Fix commit: [f1a2b3c]
- Verification: [был запущен тестовый скрипт]

## Stash Usage
- Stashed work: [WIP изменения к файлу src/commission.js]
- Stash command used: [git stash push -m "WIP: Progressive commission feature"]
- Recovery successful: Yes

## Reflog Recovery
- Lost commit: [Work done on commission]
- Recovery command: [git reflog]
- Restored SHA: [828bc6a]

## Lessons Learned
[Научился работать с stash. Нельзя комитить секреты, их обязательно надо добавлять в .gitignore]
