# 🚀 Пошаговая инструкция для деплоя на GitHub Pages

## Шаг 1: Создайте репозиторий на GitHub

1. Откройте браузер и перейдите на [GitHub](https://github.com)
2. Войдите в свой аккаунт (Eraly-ml)
3. Нажмите зеленую кнопку **"New"** или **"+"** → **"New repository"**
4. Заполните форму:
   - **Repository name**: `ust-kamenogorsk-air-solution` (или любое другое имя)
   - **Description**: "Engineering solution for air pollution in Ust-Kamenogorsk, Kazakhstan"
   - **Public** ✅ (обязательно для бесплатного GitHub Pages)
   - **НЕ** добавляйте README, .gitignore или license (у нас уже есть)
5. Нажмите **"Create repository"**

## Шаг 2: Подключите локальный репозиторий к GitHub

Скопируйте URL вашего нового репозитория. Он будет выглядеть так:
```
https://github.com/Eraly-ml/ust-kamenogorsk-air-solution.git
```

Затем выполните команды в терминале:

```bash
# Перейдите в папку проекта
cd /home/eraly/Downloads/NESH/air-pollution-solution

# Переименуйте ветку в main (если нужно)
git branch -M main

# Добавьте удаленный репозиторий
git remote add origin https://github.com/Eraly-ml/ust-kamenogorsk-air-solution.git

# Отправьте код на GitHub
git push -u origin main
```

**Если попросит ввести логин и пароль:**
- Username: `Eraly-ml`
- Password: используйте **Personal Access Token** (не обычный пароль!)

### Как создать Personal Access Token (если нужно):
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token (classic)
3. Выберите срок действия и права: `repo` (полный доступ к репозиториям)
4. Скопируйте токен и используйте вместо пароля

## Шаг 3: Включите GitHub Pages

1. Перейдите в ваш репозиторий на GitHub
2. Нажмите **Settings** (вверху справа)
3. В левом меню выберите **Pages**
4. В разделе **"Source"**:
   - **Branch**: выберите `main`
   - **Folder**: выберите `/ (root)`
5. Нажмите **Save**

## Шаг 4: Дождитесь развертывания

- GitHub автоматически начнет развертывание
- Процесс займет 1-3 минуты
- Вы увидите зеленое сообщение: 
  ```
  Your site is live at https://eraly-ml.github.io/ust-kamenogorsk-air-solution/
  ```

## Шаг 5: Откройте ваш сайт!

Ваш сайт будет доступен по адресу:
```
https://eraly-ml.github.io/ust-kamenogorsk-air-solution/
```

---

## 📝 Обновление сайта в будущем

Если захотите внести изменения:

```bash
# 1. Внесите изменения в файлы
# 2. Добавьте изменения в Git
git add .

# 3. Создайте коммит
git commit -m "Описание изменений"

# 4. Отправьте на GitHub
git push
```

GitHub Pages автоматически обновит сайт через 1-2 минуты.

---

## ✅ Готово!

**Что у вас есть:**
- ✅ Локальный Git репозиторий с 5 коммитами
- ✅ Все файлы готовы к публикации
- ✅ Профессиональный дизайн без эмодзи
- ✅ Полная документация с источниками

**Следующие шаги:**
1. Создайте репозиторий на GitHub (Шаг 1)
2. Выполните команды из Шага 2
3. Включите GitHub Pages (Шаг 3)
4. Поделитесь ссылкой!

---

## 🆘 Помощь при проблемах

### Проблема: "Permission denied"
**Решение:** Используйте Personal Access Token вместо пароля

### Проблема: "Repository not found"
**Решение:** Проверьте, что репозиторий создан и URL правильный

### Проблема: "Site not building"
**Решение:** 
- Проверьте, что выбрана ветка `main` в настройках Pages
- Убедитесь, что `index.html` находится в корне репозитория

---

**Удачи с деплоем! 🚀**
