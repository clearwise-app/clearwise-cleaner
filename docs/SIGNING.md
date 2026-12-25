# Подпись и нотаризация Clearwise Cleaner

Для локальной сборки достаточно запустить `scripts/build_app.sh`. По умолчанию оба скрипта используют подпись ad-hoc. Они не выбирают личный сертификат из Связки ключей автоматически. После пересборки с такой подписью macOS может снова попросить полный доступ к диску.

Для распространения приложения с проверкой Gatekeeper подготовьте сертификат Developer ID Application и профиль для нотаризации. В подписи Developer ID будут видны имя издателя и идентификатор команды.

## 1. Сертификат издателя

В Xcode откройте **Settings → Accounts → Manage Certificates**. Создайте или выберите **Developer ID Application**. Проверьте доступные сертификаты на своём Mac.

```bash
security find-identity -v -p codesigning
```

Сохраните полное имя нужного сертификата в локальной переменной `SIGN_IDENTITY`. Используйте имя, начинающееся с `Developer ID Application:`. Сертификат Apple Development предназначен для разработки и может содержать личную почту.

## 2. Профиль нотаризации

Подготовьте пароль приложения в [настройках учётной записи Apple](https://account.apple.com/). Введите адрес и идентификатор команды в локальные переменные `APPLE_ID` и `TEAM_ID`. Пароль введите по запросу утилиты, чтобы он не попал в историю команд.

```bash
xcrun notarytool store-credentials clearwise-notary \
    --apple-id "${APPLE_ID:?}" --team-id "${TEAM_ID:?}"
```

Учётные данные хранятся в Связке ключей. Если профиль уже создан под другим именем, передайте его через переменную окружения `NOTARY_PROFILE`. Храните резервные копии сертификатов и локальные настройки за пределами проекта.

## 3. Проверка и выпуск

Укажите номер версии в переменной `VERSION`. Сначала проверьте доступ к сервису Apple, затем запустите сборку.

```bash
xcrun notarytool history --keychain-profile "${NOTARY_PROFILE:-clearwise-notary}"
SIGN_IDENTITY="${SIGN_IDENTITY:?}" VERSION="${VERSION:?}" scripts/package_release.sh
```

Скрипт собирает универсальное приложение для Apple silicon и Intel, подписывает вложенный `clearwise-mcp`, приложение и образ DMG. После проверки Apple он прикрепляет квитанцию к образу, проверяет Gatekeeper и записывает контрольную сумму SHA-256. С `NOTARIZE=0` можно проверить подпись без отправки образа в Apple.

В релиз добавьте только образ `build/Clearwise-Cleaner-<версия>.dmg` и файл `.sha256`. Служебные отчёты остаются в `build/`. Перед публикацией сообщений об ошибках удалите личные пути, сведения об учётной записи и идентификаторы запросов.

Идентификатор приложения — `app.clearwise.cleaner`. Его смена или переход на другую подпись может потребовать повторной выдачи разрешений в macOS.

## Документация Apple

- [Developer ID](https://developer.apple.com/developer-id/)
- [Нотаризация приложений macOS](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
- [Настройка процесса нотаризации](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow)
