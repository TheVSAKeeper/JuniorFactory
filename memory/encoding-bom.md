---
name: encoding-bom
description: "JuniorFactory repo files must stay UTF-8 with BOM (CRLF), do not strip BOM"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 464e82fc-165f-4c1d-9543-43701c5a99d3
---

В репозитории JuniorFactory текстовые файлы (README и пр.) хранятся как UTF-8 **с BOM**, переводы строк CRLF. Не переопределять кодировку на utf-8 без BOM при коммите.

**Why:** При оформлении курса я предложил убрать BOM ради единообразия, но пользователь явно выбрал "с bom" и отклонил нормализацию в utf-8 без BOM.

**How to apply:** В скилле [[commit-ru]] `normalize-staged.ps1` запускать со стандартными настройками (без `-Charset utf-8`); дефолт utf-8-bom + crlf и есть нужный. `.editorconfig` в репо нет, дефолт скрипта совпадает с желаемым.
