# awg-lists

Сгенерированные списки доменов и подсетей для Forkozz и 3x-ui. Не редактировать
вручную: файлы перезаписываются сборкой awg-sub-editor.

- awg-lists.dat — geosite для Xray (домены), категория forkozz
- awg-geoip.dat — geoip для Xray (CIDR), категория forkozz (появляется, только если выбраны источники с подсетями)
- lists/forkozz.lst — общий список доменов для Forkozz (все включённые наборы, без исключений)
- lists/forkozz-subnets.lst — общий список подсетей для Forkozz remote_subnet_lists (появляется, только если есть подсети)
- lists/<slug>.lst — отдельные списки
- lists/forkozz-direct.srs — sing-box rule-set для LxBox (Remote (.srs) → direct)
- manifest.json — состав сборки и SHA256

Raw URL (geosite): https://raw.githubusercontent.com/GamesIS/awg-lists/dist/awg-lists.dat
Raw URL (geoip):  https://raw.githubusercontent.com/GamesIS/awg-lists/dist/awg-geoip.dat
Raw URL (LxBox):  https://raw.githubusercontent.com/GamesIS/awg-lists/dist/lists/forkozz-direct.srs
Токен доменов:  ext:awg-lists.dat:forkozz
Токен подсетей: ext:awg-geoip.dat:forkozz
