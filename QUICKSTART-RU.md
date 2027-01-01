# DetProf 4 · Первый проект на Linux

**Исследовательская версия. Производственный выпуск не одобрен.** Нужны Python 3.11+ и Git. Запускайте только доверенный код. Начните в корне восстановленного шаблона. Команды ниже рассчитаны на один сеанс Bash.

## 1. Куда положить код и где взять программу

```sh
ROOT="$(pwd -P)"
CLI="$ROOT/stand/detprof.py"
PROJECT="$ROOT/projects/example"
python3 -I -B "$CLI" --project "$PROJECT" init --profile python-strict
python3 -I -B "$CLI" --project "$PROJECT" context
```

Замените `example` именем проекта. Папка должна быть новой. Для существующего проекта пропустите `init`. Ожидаемые ответы — `PROJECT_INITIALIZED` и `CONTEXT_VALIDATED`. Второй подтверждает структуру проекта.

| Где | Что хранить |
|---|---|
| `stand/` | Ядро шаблона. При работе доступно только для чтения. |
| `projects/example/src/` | Ваши исходники. В соседних `tests/` и `contracts/` лежат тесты и требования. |
| `projects/example/project.toml`, `MAP.md` | Настройки и карта проекта. Следующие пути указаны от папки проекта. |
| `reports/runs/`, `reports/accepted/`, `reports/relay/` | Результаты проверок, записи приёмки и отдельно разрешённая передача. |
| `.work/` | Временные файлы и кандидаты сборки. |
| `stable/` | Принятая версия. Первое поле `CURRENT.txt` указывает каталог `releases/<id>/`, второе — SHA-256 его манифеста. Копируйте программу из этого каталога. |
| `output/` | Документы, изображения и другие продукты самой программы. |

После заполнения трёх каталогов создайте отдельный Git проекта. Для существующего репозитория достаточно проверить, что изменения сохранены и корень верен.

```sh
git -C "$PROJECT" init -q
git -C "$PROJECT" add -- .gitignore project.toml README.md MAP.md src tests contracts
git -C "$PROJECT" commit -m "Initial project"
git -C "$PROJECT" rev-parse --show-toplevel
git -C "$PROJECT" status --porcelain
```

Корень должен совпасть с `$PROJECT`, последняя команда не должна вывести изменений. Шаблон игнорирует `projects/`. Git проекта по умолчанию игнорирует служебные папки, отчёты, `output/` и `stable/`. Резервируйте их отдельно.

## 2. Проверка и сборка

Для знакомства без разрешений запустите пример. Он сам создаёт одноразовый проект и проверяет локальную приёмку с тестовыми разрешениями.

```sh
python3 -I -B -m unittest discover -s stand/tests -p test_cli_promotion.py -k test_actual_cli_promotion_and_replay -v
```

Для своего проекта подготовьте [план проверки](stand/P2-BASELINE-CLI.md) и [план сборки](stand/P2-BUILD-CLI.md). В первом укажите полный перечень файлов, положительный и отрицательный контроли и обычный тест. Во втором перечислите разрешённые файлы из `src/`, точку входа и ожидаемый вывод. Для сайта выбирайте профиль `web-static` при создании проекта и [план v2 с CDP_FULL](stand/P3.2-B-WEB.md).

В переменных `BASE_PLAN` и `BUILD_PLAN` задайте абсолютные пути к планам вне шаблона. Так же задавайте пути к разрешениям. **Каждый шаг с `--prepare` только формирует предложение.** Владелец отдельно подтверждает предложение и передаёт файл и его SHA-256 по независимому каналу. Без подтверждения остановитесь.

```sh
python3 -I -B "$CLI" --project "$PROJECT" run --baseline --prepare --plan "$BASE_PLAN"
```

Владелец проверяет версию стенда и регистрацию проекта. Получив файл `BASE_OWNER` и хеш `BASE_PIN`, выполните проверку. Для каждого следующего прогона используйте новые идентификаторы.

```sh
python3 -I -B "$CLI" --project "$PROJECT" run --baseline --run-id baseline-one \
  --approval "$BASE_OWNER" --approval-sha256 "$BASE_PIN"
```

Продолжайте при `EVIDENCE_READY`. Сохраните `report.run_id` и `report.manifest_sha256` в `BASE_RUN` и `BASE_MANIFEST`. Запросите регистрацию состава сборки.

```sh
python3 -I -B "$CLI" --project "$PROJECT" build --prepare --plan "$BUILD_PLAN" \
  --approval "$BASE_OWNER" --approval-sha256 "$BASE_PIN" \
  --baseline-run "$BASE_RUN" --baseline-sha256 "$BASE_MANIFEST"
```

После второго решения владельца задайте `BUILD_OWNER` и `BUILD_PIN`.

```sh
python3 -I -B "$CLI" --project "$PROJECT" build \
  --approval "$BASE_OWNER" --approval-sha256 "$BASE_PIN" \
  --baseline-run "$BASE_RUN" --baseline-sha256 "$BASE_MANIFEST" \
  --build-approval "$BUILD_OWNER" --build-approval-sha256 "$BUILD_PIN" \
  --run-id build-run-one --build-id build-one --release-id release-one
```

При `HOLD` (код 20) проверьте `reason`, `reasons`, `predicate_states` и отчёт, если он создан. Не переносите кандидата вручную в `stable/`. Даже при `EVIDENCE_READY` в поле `stage` указан путь к проверенной сборке. Сохраните два поля `report` сборки в `BUILD_RUN` и `BUILD_MANIFEST`.

## 3. Локальная приёмка

```sh
python3 -I -B "$CLI" --project "$PROJECT" promote --prepare \
  --approval "$BASE_OWNER" --approval-sha256 "$BASE_PIN" \
  --baseline-run "$BASE_RUN" --baseline-sha256 "$BASE_MANIFEST" \
  --build-approval "$BUILD_OWNER" --build-approval-sha256 "$BUILD_PIN" \
  --build-run "$BUILD_RUN" --build-sha256 "$BUILD_MANIFEST"
```

[Третье решение владельца](stand/P3.1-PROMOTE.md) ограничено по времени и относится к конкретному переходу. Только после него повторите команду, заменив `--prepare` на `--release-approval "$RELEASE_OWNER" --release-approval-sha256 "$RELEASE_PIN"`. Проверьте `STABLE_PROMOTED` и `stable/CURRENT.txt`. Разрешение на внешнюю публикацию выдаётся отдельно.

## 4. Восстановление и обновления

Задайте в `BUNDLE` абсолютный путь к архиву Git. Сверьте `sha256sum "$BUNDLE"` с независимой квитанцией. При совпадении восстановите комплект в новую папку из родительского каталога. Для H6.1 используйте следующую ветку.

```sh
git clone --branch research/detprof-h61-quickstart "$BUNDLE" detprof-h61
git -C detprof-h61 fsck --full --strict
git -C detprof-h61 rev-parse HEAD 'HEAD^{tree}'
```

Сравните оба значения с квитанцией. Восстановите проект и его данные из отдельных копий. Проверьте `context` и заново согласуйте изменившиеся привязки. Не создавайте пустой журнал вместо утраченного.

Из корня шаблона откройте [карту функций](README.md#h40--актуализатор). `OWN` означает собственную разработку, `PRINCIPLE` — заимствованную идею, `WATCH_ONLY` — наблюдение. `UNKNOWN` требует проверки.

```sh
python3 -I -B stand/actualize.py --map --find Queue.tick
python3 -I -B stand/actualize.py --snapshot "$OBSERVATION" --sha256 "$OBS_PIN"
```

`OBSERVATION` — проверенный внешний снимок, `OBS_PIN` — его независимый SHA-256. `CHECK_REVIEW` (10) предлагает изучить изменения. В отдельной ветке обслуживания проверьте различия, лицензию и тесты. Если менялся Python, подготовьте опись командой `python3 -I -B stand/actualize.py --inventory > ../inventory-candidate.json`. После одобрения обновите только затронутые файлы `stand/actualizer/`, их SHA-256 и ссылки в `registry.json`. Проверьте `--map` до `INDEXED` и согласуйте новую версию. Рабочий стенд не обновляется автоматически.

**Ограничения H6.1.** На Linux в Chromium 158 проверен обязательный `CDP_FULL`. Дополнительный `DUMP_DOM_ONLY` не вернул DOM за 12 секунд. Для него сохраняется `HOLD`. Подменять им обязательную проверку нельзя. Windows в этой проверке не запускалась. Команды `brief`, `restore`, `relay` и `seal approve` через обычный CLI пока недоступны.
