<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-18181b?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-27272a?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=NetPulse&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="NetPulse">

# NetPulse

Следите за временем кадра, нагрузкой на ПК и задержкой сети в окне или оверлее.

<a href="https://github.com/AvaToch/NetPulse/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-18181b?style=for-the-badge&labelColor=09090b" alt="Скачать"></a> <a href="https://github.com/AvaToch/NetPulse/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Архитектура

Сборщик Python передаёт показатели в панель WebView2 и отдельный оверлей. PresentMon даёт статистику кадров, LibreHardwareMonitor читает датчики.

## Системные требования и ограничения

Windows 11 x64 и WebView2. Датчики зависят от драйверов и прав. Эксклюзивный полный экран может скрывать оверлей. VPN иногда отвечает локально.

## Быстрый старт и руководство пользователя

1. Скачайте из одного релиза [NetPulse.exe](https://github.com/AvaToch/NetPulse/releases/latest/download/NetPulse.exe) и [SHA256SUMS.txt](https://github.com/AvaToch/NetPulse/releases/latest/download/SHA256SUMS.txt). В PowerShell сравните хеш с записью для этого файла. При расхождении остановитесь.

   ```powershell
   Get-FileHash .\NetPulse.exe -Algorithm SHA256
   ```

2. Сохраните портативный EXE в отдельную папку и запустите. Начните с базового режима. Для времени кадра выберите расширенный, для своего набора метрик - ручной.

3. В разделе сети выберите сервер или введите адрес и при необходимости порт. ICMP показывает задержку и долю запросов без ответа за последние 30 попыток или меньше. Ошибки DNS исключены.

4. При отсутствии эхо-ответа Host Reachability проверяет TCP на указанном порту (по умолчанию 443). Успех TCP сохраняет пропуск ICMP в статистике. Закрытый порт сам по себе не доказывает недоступность узла. F10 переключает оверлей.

5. Для возврата к исходным параметрам используйте сброс настроек. Для удаления выйдите через трей и удалите EXE. Сохранить прежние параметры можно, переименовав `%APPDATA%\NetPulse\settings.json` при закрытой программе.

## Обратная связь и сообщения об ошибках

Укажите версию программы, сборку Windows, шаги воспроизведения, ожидаемый и фактический результат. Уберите ключи, личные пути и данные из снимков и логов.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/NetPulse/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
