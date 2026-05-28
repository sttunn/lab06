# lab06

![CI](https://github.com/sttunn/lab06/actions/workflows/main.yml/badge.svg)

Лабораторная работа №6 — упаковка ПО через **CPack**.

## Содержимое

Основная часть лабы:
- библиотека `print` + примеры `example1`, `example2`;
- версионирование `PRINT_VERSION_*`;
- `CPackConfig.cmake` для генерации пакетов (TGZ, DEB, RPM).

**Домашка** (см. ниже):
- приложение `solver` из [lab03](https://github.com/tp-labs/lab03) (квадратное уравнение) на базе библиотек `formatter`, `formatter_ex`, `solver_lib`;
- CI собирает многоформатные пакеты на каждый тег и публикует их в GitHub Releases.

## Сборка

```sh
cmake -S. -B_build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build
cd _build && cpack -G "TGZ;ZIP"
```

## Релизы

Каждый тег `v*` → GitHub Actions собирает TGZ/ZIP/DEB/RPM на Linux и DMG на macOS, создаёт GitHub Release и прикрепляет все артефакты. См. вкладку [Releases](https://github.com/sttunn/lab06/releases).
