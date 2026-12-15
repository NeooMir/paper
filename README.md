# paper

«Поле» (Pole 1.4.0) — материалы исследовательской работы

Репозиторий с текстом научно-исследовательской работы для XIX районной конференции обучающихся «Старт в науку» (МОУ «СОШ № 9 г. Надыма», 2026) по проекту **Pole 1.4.0** — кроссплатформенной среде учебного программирования на Rust с собственной виртуальной машиной языка КуМир.

## Содержимое

- `report.md` — исходный текст работы в Markdown с YAML-настройками и LaTeX-вставками (титульный лист, аннотации, оглавление, введение, главы 1–2, заключение, список источников).
- `report.pdf` — скомпилированный PDF-отчёт (генерируется локально).
- `data/screenshots/` — скриншоты интерфейса и работы среды (`welcome.png`, `editor-robot.png`, `blocks.png`, `execution.png`, `settings.png`, `docs.png`).

## Сборка PDF

Требуются `pandoc`, `xelatex` и установленные шрифты `Liberation Serif` / `Liberation Mono`:

```bash
pandoc report.md -o report.pdf --pdf-engine=xelatex
```

## Ссылки по проекту

- Репозиторий Pole: https://github.com/NeooMir/Pole
- Python SDK (PyPole): https://github.com/NeooMir/PyPole
