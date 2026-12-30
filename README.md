![AF Toolkit](header.svg)

# AF Agent Instructions

Reusable engineering, design, quality and permission guidelines.

Общие правила для ИИ, шаблон ТЗ, контроль качества и выпуск.

## Download / Скачать

[**Complete pack ZIP**](af-agent-instructions.zip) · 14 source files · [SHA-256](SHA256SUMS)

Give the repository URL to ChatGPT, Codex or Claude, and ask it to open
[AI-START.md](AI-START.md). The archive contains the full folder structure,
documentation, skills, configuration examples and tests where applicable.

Передайте ИИ ссылку на репозиторий: он прочитает [AI-START.md](AI-START.md),
скачает архив при наличии доступа к файлам, проверит его и подготовит
установку совместимых навыков. Возможности конкретного клиента могут отличаться.

## Portable skills inside the archive

- Use the documentation and examples included in the archive.

## Important

This is a portable toolkit, not automatic model training or a promise to launch
unlimited agents. Running third-party software, publishing, sending messages,
using paid models or changing an existing environment requires authorization.
No licensed third-party binaries, proprietary assets, account settings, client files or secrets are included. Original materials are licensed under the [MIT License](LICENSE). Referenced third-party materials remain subject to their own terms.

## Каталог инструментов · Toolkit catalogue

Выберите инструмент по задаче. Для паков навыков начните с AI-START.md, для отдельных утилит — с README и полного архива с примерами.

*Choose a pack by task. Start with AI-START.md for skill packs, or the README and complete archive for standalone utilities.*

### Сделать проект · Build

- [Design](https://github.com/fomichovgg-netizen/af-design-pack) · Собрать интерфейс, подобрать типографику, проверить макет.
- [Coding](https://github.com/fomichovgg-netizen/af-coding-pack) · Описать API, покрыть изменения тестами, подготовить выпуск.
- [3D](https://github.com/fomichovgg-netizen/af-3d-pack) · Провести модель от размеров и UV до материала и света.
- [Game Studio](https://github.com/fomichovgg-netizen/af-game-studio) · Разделить работу над игрой в Unreal Engine или Unity.

### Проверить · Check

- [A11y Diff](https://github.com/fomichovgg-netizen/af-a11y-diff) · Найти новые и исчезнувшие замечания в отчётах Pa11y CI.
- [Skill Pack Check](https://github.com/fomichovgg-netizen/af-skill-pack-check) · Проверить SKILL.md, локальные ссылки и манифест.
- [Token Audit](https://github.com/fomichovgg-netizen/af-token-audit) · Найти несовместимые изменения дизайн-токенов.
- [glTF Delivery](https://github.com/fomichovgg-netizen/af-gltf-delivery) · Проверить текстуры и буферы в экспортированной 3D-модели.

### Настроить рабочее место · Set up

- [Skills](https://github.com/fomichovgg-netizen/af-skills) · Подобрать готовый навык под одну задачу.
- [Agent Instructions](https://github.com/fomichovgg-netizen/af-agent-instructions) · Задать правила работы и критерии приёмки.
- [Workflows](https://github.com/fomichovgg-netizen/af-workflows) · Связать навыки и инструменты в повторяемую последовательность.
- [Local Stack](https://github.com/fomichovgg-netizen/af-local-stack) · Настроить локальные инструменты для ИИ и медиа.

### Автоматизировать · Automate

- [Swarm Orchestrator](https://github.com/fomichovgg-netizen/af-swarm-orchestrator) · Разбить проект на зависимые задачи и ограничить параллельный запуск.
- [Bot Factory](https://github.com/fomichovgg-netizen/af-bot-factory) · Подготовить спецификацию бота для пользователей, которые сами его подключили.

### Версии · Releases

[Design 0.1.0](https://github.com/fomichovgg-netizen/af-design-pack/releases/tag/v0.1.0) · [A11y Diff 0.1.0](https://github.com/fomichovgg-netizen/af-a11y-diff/releases/tag/v0.1.0) · [Game Studio 0.1.0](https://github.com/fomichovgg-netizen/af-game-studio/releases/tag/v0.1.0)

[Swarm Orchestrator 1.0.0](https://github.com/fomichovgg-netizen/af-swarm-orchestrator/releases/tag/v1.0.0) · [Bot Factory 0.1.0](https://github.com/fomichovgg-netizen/af-bot-factory/releases/tag/v0.1.0)
