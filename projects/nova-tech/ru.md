# NOVA TECH · отчёт для дальнейшего редактирования 📄📊

[English](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/en.md) · [فارسی](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/fa.md) · [日本語](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ja.md) · [Русский](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ru.md)

![NOVA TECH](https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/promotion/ru/cover.png)

Я создавал этот проект **три недели**, чтобы показать дизайн документов и работу со структурой Word. Годовой отчёт на английском языке объединяет редактируемые диаграммы, единую систему стилей, навигацию и отдельный шаблон. **Бардия Ализаде (Кабир) · Farland_game.**

> Компания NOVA TECH, её руководители и все показатели вымышлены. Это учебный портфолио-проект, а не заказ реальной компании и не подтверждение коммерческих результатов.

> Новый квест: пусть оглавление работает не меньше, чем обложка. 📄✨

## Какие навыки показывает проект

| | |
|:--|:--|
| **Дизайн документа** | 24 страницы: 22 книжные и две альбомные. Тёмно-синий, бирюзовый и кремовый; согласованные стили текста и таблиц. |
| **Структура Word** | 10 разделов, стили NT, автоматические оглавление и списки, подписи SEQ, ссылки REF, поля свойств документа и динамические колонтитулы. |
| **Диаграммы и схемы** | 10 нативных диаграмм Word с 10 встроенными книгами Excel, 13 сгруппированных векторных схем и 23 таблицы Word, включая таблицы для вёрстки. |
| **Многоразовый шаблон** | Отдельный DOTX: 40 элементов управления содержимым. Из них 38 связаны с XML для семи типов реквизитов, ещё два предназначены для текста. |
| **Работа с данными** | Модель Excel с восемью листами, проверочными формулами и явным обновлением диаграмм. В предоставленных материалах QA отмечено прохождение 25 проверок. |

## Просмотр и скачивание

- [Полный исходный комплект · ZIP · 6,80 МБ](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_2026_FINAL.zip)

- [Читать исходный отчёт · PDF · 24 страницы](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.pdf)

- [Редактируемый отчёт · DOCX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.docx)

- [Многоразовый шаблон · DOTX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Professional_Report_Template.dotx)

- [Основные данные · XLSX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Master_Data_2026.xlsx)

- [Разбор проектирования · PDF · 3 страницы](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Word_Engineering_Case_Study.pdf)

- [Предоставленный отчёт QA · PDF · 4 страницы](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Final_QA_Report.pdf)

## Страницы отчёта

Это реальные страницы предоставленного PDF, экспортированного из Word. Английский документ сохранён без изменений; переведено только оформление портфолио. Нажмите на превью для увеличения.

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01-thumb.jpg" width="330" alt="Страница 1 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11-thumb.jpg" width="330" alt="Страница 11 / 24"></a></p>

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16-thumb.jpg" width="330" alt="Страница 16 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22-thumb.jpg" width="330" alt="Страница 22 / 24"></a></p>

**[Посмотреть все 24 страницы](gallery.ru.md)**

## Как устроено редактирование

Для задуманного редактирования нужны **настольные Word и Excel для Windows**. Сначала просмотрите PDF, затем откройте копию DOCX и изучите стили, диаграммы и поля. Создайте новый документ из DOTX, чтобы проверить элементы реквизитов; для шаблона нужны установленные шрифты Aptos.

Полный ZIP содержит `DATA_REFRESH_README.txt`, `Refresh_Charts.cmd` и `Sync_Report_Charts.ps1`. После изменения модели Excel инструмент PowerShell проверяет все 25 контрольных ячеек и переносит данные десяти диаграмм в **отдельный DOCX для проверки**. Это явное обновление, а не живая связь с книгой. Обёртка CMD вызывает PowerShell с изменением политики выполнения только для данного процесса. Перед запуском прочитайте скрипт.

Инструмент обновляет **только диаграммы**. Таблицы, карточки KPI и текст нужно согласовать вручную, затем обновить поля, проверить страницы и заново экспортировать PDF. Реквизиты шаблона не заменяют финансовые данные и все даты в тексте.

## Проверка и её границы

При публикации независимо проверены структура OOXML, все 24 страницы отчёта и семь страниц дополнительных PDF, целостность ZIP, предоставленные контрольные суммы, 38 закладок и 44 аннотации внутренних ссылок PDF. Все 20 файлов ZIP побайтово совпадают с предоставленной папкой Final.

Проверки редактирования, сохранения и повторного открытия, доступности и пересчёта Word/Excel описаны в **предоставленных материалах QA**; при публикации их заново не выполняли. Они охватывают изменение диаграммы, применение стилей, повторное использование шаблона и цикл обновления сбалансированных данных. Новый рендер DOCX не состоялся: инструмент требует LibreOffice. Внешний вид проверен по предоставленному PDF из Word 2021.

Другая установка Word, версии для Mac и браузера, сценарии со скринридером и формальная сертификация PDF/UA или WCAG не проверены. Добавление текста может изменить разбиение на страницы. Проект показывает работу с Word при поддержке Excel и PowerShell, а не владение всем пакетом Office.

[Доказательства и целостность файлов](https://github.com/FarlandGame/Office-Portfolio/blob/main/evidence/README.md)

Файлы опубликованы для просмотра и изучения портфолио. Дополнительная лицензия на повторное использование не предоставляется. Указывайте автора оригинала; сторонние программы и шрифты сохраняют собственные условия.

[К работам Office](https://github.com/FarlandGame/Office-Portfolio/blob/main/docs/README.ru.md) · [GitHub](https://github.com/FarlandGame)
