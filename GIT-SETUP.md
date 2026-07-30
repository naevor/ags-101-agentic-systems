# Как поднять оба репозитория

## Репозиторий 1 — студенческий (общий с ученицей)

Содержимое — папка `agents-course-repo/`.

**Создать на GitHub:** зайди на github.com → New repository → имя `agents-course` →
**Private** → Create. Ссылку скопируй.

**Залить (в PowerShell, из папки agents-course-repo):**
```powershell
cd путь\к\agents-course-repo
git init
git add .
git commit -m "Курс: setup, вводная теория, занятие 0.1"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЛОГИН/agents-course.git
git push -u origin main
```

**Дать ей доступ:** Settings репозитория → Collaborators → Add people → её ник на GitHub.

**Ей на её машине — один раз:**
```powershell
git clone https://github.com/ТВОЙ_ЛОГИН/agents-course.git
```
Дальше она открывает папку в VS Code и получает обновления кнопкой **Sync Changes**
в панели Source Control. Командную строку после клона трогать не нужно.

**Ты добавляешь материал так:**
```powershell
git add .
git commit -m "что добавил"
git push
```

---

## Репозиторий 2 — инструкторский (только твой)

Содержимое — папка `instructor-guides/`. Сюда ученице доступ **не давать**.

**Создать:** New repository → `agents-course-instructor` → **Private** → без коллабораторов.

**Залить:**
```powershell
cd путь\к\instructor-guides
git init
git add .
git commit -m "Инструкторские гайды 0.1-1.5"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЛОГИН/agents-course-instructor.git
git push -u origin main
```

Клонируешь его к себе рядом со студенческим — открываешь оба в одном окне VS Code
(File → Add Folder to Workspace), и всё под рукой: слева её материалы, справа твои конспекты.

---

## Если git ругается при push на аутентификацию

GitHub давно не пускает по паролю. Нужен либо **Personal Access Token** (Settings → Developer
settings → Tokens), который вводишь вместо пароля, либо расширение **GitHub Pull Requests**
в VS Code — оно авторизует через браузер в один клик. Второе проще.

---

# Как масштабировать на нескольких студентов

Проблема при росте: на личном приватном репозитории каждый добавленный коллаборатор
получает право **push** — то есть новый студент может случайно сломать общий материал.
И добавлять их придётся по одному руками. Решается организацией.

## Один раз: создать организацию

1. github.com → правый верхний угол → **Your organizations** → **New organization**
   → бесплатный план. Назови как угодно (например по своему бренду).
2. Перенеси в неё репозиторий `agents-course`: Settings репозитория → внизу
   **Transfer ownership** → в организацию.
3. В организации → **Teams** → New team → назови `students`.
4. Дай команде роль **Read** на репозиторий: репозиторий → Settings → Collaborators and teams
   → Add team → `students` → роль **Read**.

Теперь у студентов доступ «только на чтение» — они забирают обновления, но физически
не могут ничего запушить и сломать.

## Каждый новый студент — три шага

1. Ты: организация → Teams → `students` → Add a member → его ник на GitHub.
2. Он: `git clone <ссылка на репозиторий>`.
3. Он: проходит `SETUP.md` (Python, VS Code, свой ключ из AI Studio, папка `my-work`).

Всё. Дальше он сам забирает обновления кнопкой Sync Changes, а его работа копится
в `my-work/` и никогда не конфликтует с твоими обновлениями.

## Личный (инструкторский) репозиторий

`agents-course-instructor` держи ОТДЕЛЬНО и в организацию с доступом студентов не клади
(либо оставь на личном аккаунте, либо в организации без доступа команды `students`).
Гайды с ответами студенты видеть не должны.

## Почему это удобно обоим

- Тебе: добавить студента = один клик в команду. Материал не сломать, конфликтов нет.
- Ему: склонировал, получил ключ, работает. Обновления приходят сами и чисто.
- Один источник правды: правишь курс в одном месте — у всех студентов он обновляется.
