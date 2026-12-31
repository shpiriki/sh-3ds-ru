# Сборка SH-3DS RU

[← Установка и совместимость](../../README.md) · [Инструкция автора порта](../../README.upstream.md#building-from-source)

Сборка проверена на Linux x86-64 с devkitARM GCC 16.1.0. Образ диска нужен только для запуска игры. Не кладите его в репозиторий.

## 1. Приложение для Homebrew Launcher

Установите Git, GNU Make, Python 3, `patch` и [инструменты devkitPro](https://devkitpro.org/wiki/Getting_Started) для 3DS: devkitARM, libctru, citro3d, `picasso`, `3dsxtool` и `smdhtool`. Клонируйте форк через Git: для сборки нужен подмодуль PsyCross в версии, указанной в репозитории.

Выполните из корня клона. При необходимости замените `/opt/devkitpro` на каталог вашей установки.

```bash
git submodule update --init pc_port/PsyCross
export DEVKITPRO=/opt/devkitpro
export DEVKITARM="$DEVKITPRO/devkitARM"
export CTRULIB="$DEVKITPRO/libctru"
export PATH="$DEVKITPRO/tools/bin:$DEVKITARM/bin:$PATH"
cd 3ds_port
make -f Makefile.game -j8 SH_3DS_DEPLOY=0
```

Результат — `silenthill_game.3dsx` со встроенной иконкой. Сохраните `silenthill_game.elf`, если хотите собрать CIA. Идентификатор сборки можно посмотреть в `build/build_identity.h`.

## 2. Пакет для HOME Menu

Дополнительно нужны `makerom` и `bannertool`. [Инструкция автора по сборке инструментов](../../README.upstream.md#cia-packaging) содержит команды для Linux. Для RU.1 использовались следующие версии:

| Инструмент | Коммит |
| --- | --- |
| [Project_CTR / makerom](https://github.com/3DSGuy/Project_CTR/tree/d52c2b0e788c2d085763d7c5dcc4b2edd9ffb7d8) | `d52c2b0` |
| [bannertool](https://github.com/diasurgical/bannertool/tree/16d8c5a0ce02a5e06e64ab42275132fca57c04a2) | `16d8c5a` |

Добавьте оба инструмента в `PATH` и выполните в `3ds_port`:

```bash
python3 cia/package.py --elf silenthill_game.elf --output build/cia
```

Можно передать полные пути через `--makerom` и `--bannertool`. Скрипт использует [оформление HOME Menu из SH-3DS](../../3ds_port/packaging/README.md) и автоматически запускает `cia/verify.py`. Оставьте проверки `assert` включёнными (не используйте `python3 -O` или `PYTHONOPTIMIZE`).

Готовый пакет: `build/cia/SH-3DS-RU-v0.9.5.2-ru.1.cia`. При успешной проверке скрипт выводит `PASS` и SHA-256. Проверка содержимого CIA не заменяет запуск на консоли.

## 3. Проверка русской версии

1. [Подготовьте BIN/CUE](../../README.md#установка) в папке игры на SD или виртуальной SD Azahar. Для проверки используйте отдельную копию сохранений.
2. Запустите `.3dsx`. Проверьте, что после заставки появились пункты «СТАРТ» и «ОПЦИИ», а выбранная строка выделена круглыми скобками.
3. Нажмите **B**, выберите сложность и подтвердите. После вступления Гарри должен оказаться на заснеженной улице.
4. Если появится `FAIL`, запишите идентификатор сборки и код ошибки из `3ds/silenthill/stage4_status.txt`. При обычном запуске отчёт может оставаться на `NATIVE_BOOT` до следующего диагностического события.
