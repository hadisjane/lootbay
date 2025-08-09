<div align="center">

# 🛍️ LootBay

### Современная E-commerce платформа

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

</div>

## 🌟 Возможности

- **Аутентификация пользователей** 🔐
  - Безопасная аутентификация на основе JWT
  - Ролевой доступ (Пользователь/Админ)
  - Управление профилем

- **Каталог товаров** 📦
  - Просмотр товаров с фильтрацией
  - Детали товаров и категории
  - Поиск по каталогу

- **Процесс покупки** 🛒
  - Добавление/удаление товаров в корзину
  - Безопасное оформление заказа
  - История и отслеживание заказов

- **Платежная система** 💳
  - Виртуальный кошелек для баланса
  - Безопасные транзакции
  - Управление заказами

## 🚀 Структура проекта

```
LootBay/
├── lootbay-client/     # Фронтенд (Next.js + React + TypeScript)
└── lootbay-api/       # Бэкенд (NestJS + Prisma + PostgreSQL)
```

## 🔗 Быстрые ссылки

<div align="center">

[![Frontend](https://img.shields.io/badge/📱_Фронтенд-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hadisjane/lootbay-client)
[![Backend](https://img.shields.io/badge/⚙️_Бэкенд-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hadisjane/lootbay-api)

</div>

## 🛠️ Технологический стек

### Фронтенд
- **Фреймворк**: Next.js 14
- **Язык**: TypeScript
- **UI Библиотека**: Ant Design
- **Управление состоянием**: React Context API
- **HTTP-клиент**: Axios

### Бэкенд
- **Фреймворк**: NestJS
- **Язык**: TypeScript
- **База данных**: PostgreSQL
- **ORM**: Prisma
- **Аутентификация**: JWT + Passport.js
- **API**: RESTful

## 📦 Требования

- Node.js 18+
- npm или yarn
- PostgreSQL 13+
- Git

## 🚀 Начало работы

### Настройка фронтенда
```bash
cd lootbay-client
npm install
npm run dev
```

### Настройка бэкенда
```bash
cd lootbay-api
npm install
npx prisma migrate dev
npm run db:seed
npm run start:dev
```

## 📝 Лицензия

Этот проект лицензирован по лицензии MIT - смотрите файл [LICENSE](LICENSE) для деталей.

## 🤝 Участие в разработке

Вклады в проект приветствуются! Если у вас есть предложения по улучшению, пожалуйста, создайте форк репозитория и отправьте pull request.

1. Сделайте форк проекта
2. Создайте ветку для вашей функции (`git checkout -b feature/НоваяФункция`)
3. Зафиксируйте изменения (`git commit -m 'Добавлена новая функция'`)
4. Отправьте изменения в репозиторий (`git push origin feature/НоваяФункция`)
5. Откройте Pull Request

---

<div align="center">
  Автор: hadisjane
</div>
