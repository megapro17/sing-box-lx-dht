# IMPLEMENTATION_REPORT: 212 — DHT_SNIFFER

## Что сделано

Добавлен UDP-сниффер `dht` для Mainline DHT KRPC (BEP 5) в `common/sniff/dht_lx.go`:

- разбирается только верхний уровень bencode-словаря, без аллокаций и регулярок, с проверкой
  каждого length-prefix по границам пакета и лимитом глубины 16;
- обязательны непустой `t`, `y` ровно `q`/`r`/`e`; для `q` — непустой метод `q` и словарь `a`
  с 20-байтным `id`; для `r` — словарь `r` с 20-байтным `id`; для `e` — список `e`;
- порядок ключей произвольный, неизвестные ключи пропускаются; хвостовые байты, обрезка,
  дубли ключей, некорректные длины и не-dict дают `os.ErrInvalid`.

Протокол и порядок зарегистрированы в маркированных блоках `lx:begin sniff-lx`:
`constant/protocol.go`, `route/rule/rule_action.go`, `route/route.go`. В дефолтном UDP-списке
`sniff.DHT` стоит после `sniff.SIP` и перед `sniff.UTP`; апстримные снифферы, включая
`common/sniff/bittorrent.go`, не менялись.

## Файлы

**Новые:**

- `common/sniff/dht_lx.go` — сниффер и bencode-парсер.
- `common/sniff/dht_lx_test.go` — позитивы (ping, find_node, get_peers, announce_peer, ответы с
  token/values/nodes, error, произвольный порядок ключей), негативы (bencode трекера, случайный
  `d`, обрезка каждого префикса, плохие длины, хвосты, не-dict, глубина), случайные пакеты,
  проверка нулевых аллокаций.
- `SPECS/TASKS/212-DHT_SNIFFER/{SPEC,PLAN,TASKS}.md`, их `.ru.md` и этот отчёт.

**Правки апстримных файлов (только маркированные вставки):**

- `constant/protocol.go` — `ProtocolDHT` внутри `lx:begin sniff-lx`.
- `route/rule/rule_action.go` — `case C.ProtocolDHT` внутри `lx:begin sniff-lx`.
- `route/route.go` — `sniff.DHT` в `defaultPacketSniffers` внутри `lx:begin sniff-lx`.
- `docs/configuration/route/sniff.md`, `docs/configuration/route/sniff.zh.md` — строка `dht`.

**Документация и Spec Kit:**

- `SPECS/FEATURES/016-SNIFF/FEATURE{,.ru}.md` — таблица, отличие от апстрима, гарантия P5,
  задача 212, заметка сопровождения.
- `SPECS/FEATURES/README{,.ru}.md`, `SPECS/README{,.ru}.md` — индекс и роадмап.
- `docs-lx/lx-sniff{,.ru}.md`, `docs-lx/lx-config{,.ru}.md`, `README{,.ru}.md`,
  `docs-lx/lx-changelog.md` (раздел `v1.15.0-lx.1-rc.15`).
- `common/sniff/lx_sniffers_test.go`, `route/sniff_order_lx_test.go` — перекрёстные тесты
  дефолтного порядка с DHT и контрольными векторами WireGuard/uTP/UDPTracker/DNS.

## Проверки

| Проверка | Результат |
|---|---|
| `go test ./common/sniff/ ./route/... -count=1` | зелёный (`common/sniff`, `route`, `route/rule`) |
| `go test -race ./common/sniff/ -run 'TestSniffDHT|TestSniffNotDHT|TestDefaultPacketOrderLX'` | зелёный |
| `go vet ./common/sniff/ ./route/...` | чисто, exit 0 |
| `go vet ./...` | два прежних замечания `unsafe.Pointer` вне затронутых файлов: `daemon/managed_service.go:75`, `experimental/libbox/debug.go:13` |
| `gofmt -l <изменённые файлы>` | пусто |
| `make -f Makefile.lx lx-build` | успешно, собран `sing-box` (`1.15.0-lx.1`) |
| `./sing-box check -c /tmp/dht-check.json` (с `sniffer: ["dht"]` и `protocol: "dht"`) | exit 0 |
| `make -f Makefile.lx lx-check` | все примеры `lx-test/config/*.json` прошли |
| `make -f Makefile.lx lx-docs-check` | `0 finding(s) in 907 file(s)` |

Примечание: `go build ./...` без тегов падает на линковке `experimental/libbox/oomprofile`
(`invalid reference to runtime/pprof.parseProcSelfMaps`) — это вне затронутых пакетов; каноническая
сборка `lx-build` с `-checklinkname=0` успешна.

## Живой прогон (бинарь `sing-box`, `direct` inbound, UDP)

Конфиг: `direct` inbound `127.0.0.1:39001` (UDP) с `override_address: 127.0.0.1`,
`override_port: 39000` (локальный UDP echo), `log.level: debug`, правило
`{"inbound":["dht-in"],"action":"sniff","timeout":"1s"}` (дефолтный список снифферов) и
`{"protocol":"dht","outbound":"dht-out"}`, `final: "other-out"`. Каждый сценарий отправлен с
нового UDP-сокета (отдельный поток).

Получено в логе:

```
router: sniffed packet protocol: dht
router: match[1] protocol=dht => route(dht-out)
```

для трёх векторов: KRPC ping, ответ `r` с `id`/`token`/`values` и ошибка `e` — по 3 строки
`sniffed packet protocol: dht` и 3 попадания в `protocol=dht`; все 6 датаграмм дошли до echo.

Не-DHT UDP:

```
router: sniffed packet protocol: dns
router: sniffed packet protocol: quic, domain: www.google.com, client: chromium
```

DNS и QUIC ушли в `other-out`, метки `dht` нет. Bencode-ответ трекера
`d8:intervali1800e5:peers6:abcdef12:tracker id1:xe` остался без имени и ушёл в `other-out`.

**Witness (P5 FEATURE 016):** живой прогон выше + юнит/перекрёстные тесты
`TestSniffDHT`, `TestSniffNotDHT`, `TestDefaultPacketOrderLX`, `TestDefaultPacketSniffersLX`.
**Mutation:** убрать проверку `t`/`y`/20-байтного `id` или принимать хвост — тогда bencode-ответ
трекера или произвольный словарь начнёт матчиться как `dht`.

## Ограничения

- UDP-сниффер видит только первую датаграмму потока: поток, начатый не-KRPC пакетом (ответ
  трекера, обрезок, случайный `d`), остаётся без имени.
- Это не router-run и не релиз: задача в статусе `I`; проверено юнитами, сборкой и прогоном через
  `direct` inbound на loopback.
- `id` в `a`/`r` обязателен (валидный KRPC его содержит); имя метода `q` намеренно без белого
  списка.
