# awg-lists

Сгенерированные списки доменов и подсетей для Forkozz и 3x-ui. Не редактировать
вручную: файлы перезаписываются сборкой awg-sub-editor.

- awg-lists.dat — geosite для Xray (домены), категория forkozz
- awg-geoip.dat — geoip для Xray (CIDR), категория forkozz (появляется, только если выбраны источники с подсетями)
- lists/forkozz.lst — список доменов полного набора Forkozz (его выбранные сервисы/свои домены, без исключений)
- lists/forkozz-proxy.lst — forkozz.lst без доменов, покрытых forkozz-direct (для Forkozz remote_domain_lists, без петли FakeIP → direct)
- lists/forkozz-subnets.lst — список подсетей полного набора Forkozz для Forkozz remote_subnet_lists (появляется, только если есть подсети)
- lists/<slug>.lst — отдельные списки
- lists/forkozz-direct.srs — sing-box rule-set для LxBox (Remote (.srs) → direct)
- manifest.json — состав сборки и SHA256

Raw URL (geosite): https://raw.githubusercontent.com/GamesIS/awg-lists/dist/awg-lists.dat
Raw URL (geoip):  https://raw.githubusercontent.com/GamesIS/awg-lists/dist/awg-geoip.dat
Raw URL (LxBox):  https://raw.githubusercontent.com/GamesIS/awg-lists/dist/lists/forkozz-direct.srs
Токен доменов:  ext:awg-lists.dat:forkozz
Токен подсетей: ext:awg-geoip.dat:forkozz
