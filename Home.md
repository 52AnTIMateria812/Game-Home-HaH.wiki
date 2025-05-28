# Game-Home-HaH - Система управления игровыми достижениями

## 1. Тема проекта и функциональность

### 1.1 Описание проекта
Game-Home-HaH - это консольное приложение для управления игровыми достижениями, разработанное на C#. Проект демонстрирует применение объектно-ориентированного программирования и работу с базой данных PostgreSQL.

### 1.2 Основные функции
- Регистрация и авторизация пользователей
- Управление игровыми платформами
- Отслеживание достижений в играх
- Управление списком друзей
- Ведение учета игровых сессий
- Анализ прогресса пользователей

### 1.3 UML-диаграммы
#### Диаграмма классов
```mermaid
classDiagram
    class User {
        +int Id
        +string Username
        +string Email
        +string Password
        +List<GameSession> Sessions
        +List<User> Friends
        +List<Achievement> Achievements
    }
    
    class Game {
        +int Id
        +string Title
        +string Genre
        +int PlatformId
        +List<Achievement> Achievements
    }
    
    class GameSession {
        +int Id
        +int UserId
        +int GameId
        +DateTime StartTime
        +int DurationMinutes
    }
    
    class Achievement {
        +int Id
        +int GameId
        +string Name
        +string Description
    }

    class FriendLink {
        +int UserId
        +int FriendId
    }
    
    User "1" -- "many" GameSession
    User "many" -- "many" User : Друзья
    Game "1" -- "many" GameSession
    Game "1" -- "many" Achievement
    User "many" -- "many" Achievement : Разблокировано

    User -- FriendLink : Состоит в списке
    User -- FriendLink : Является другом
```

#### Диаграмма последовательности (регистрация пользователя)
```mermaid
sequenceDiagram
    participant U as User
    participant C as Console
    participant S as UserService
    participant R as UserRepository
    participant DB as Database

    U->>C: Ввод данных
    C->>S: RegisterUser(userData)
    S->>R: CreateUser(userData)
    R->>DB: INSERT INTO Users
    DB-->>R: UserId
    R-->>S: User
    S-->>C: Success
    C-->>U: Регистрация успешна
```

## 2. Демонстрация работы программы

### 2.1 Главное меню
```
=== Game-Home-HaH ===
1. Регистрация
2. Вход
3. Выход

Выберите действие: _
```

### 2.2 Регистрация нового пользователя
```
=== Регистрация ===
Введите email: user@example.com
Введите пароль: ******
Введите имя пользователя: Player1

Регистрация успешно завершена!
```

### 2.3 Личный кабинет
```
=== Личный кабинет ===
1. Мои игры
2. Достижения
3. Друзья
4. Статистика
5. Выход

Выберите действие: _
```

### 2.4 Управление играми
```
=== Управление играми ===
1. Добавить игру
2. Просмотр игр
3. Назад

Выберите действие: 1

Введите название игры: The Witcher 3
Введите жанр: RPG
Выберите платформу:
1. Steam
2. Epic Games
3. GOG

Выбор: 1

Игра успешно добавлена!
```

## 3. Описание реализации программы

### 3.1 Процесс проектирования базы данных

#### Этапы проектирования
1. **Анализ требований**
   - Определение основных сущностей
   - Выявление связей между сущностями
   - Определение атрибутов

2. **Нормализация**
   - Первая нормальная форма (1NF)
   - Вторая нормальная форма (2NF)
   - Третья нормальная форма (3NF)

3. **Оптимизация**
   - Создание индексов
   - Определение внешних ключей
   - Настройка ограничений

#### Структура БД
```sql
-- Основные таблицы
CREATE TABLE Platform (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE Account (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE "User" (
    id SERIAL PRIMARY KEY,
    account_id INT UNIQUE NOT NULL,
    password VARCHAR(100) NOT NULL,
    FOREIGN KEY (account_id) REFERENCES Account(id)
);

CREATE TABLE EpicAccount (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    user_id INT UNIQUE NOT NULL,
    FOREIGN KEY (user_id) REFERENCES "User"(id)
);

CREATE TABLE Game (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    genre VARCHAR(50),
    platformid INT NOT NULL,
    FOREIGN KEY (platformid) REFERENCES Platform(id)
);

CREATE TABLE GameSession (
    id SERIAL PRIMARY KEY,
    userid INT NOT NULL,
    gameid INT NOT NULL,
    StartTime TIMESTAMP NOT NULL,
    durationMinutes INT NOT NULL,
    FOREIGN KEY (userid) REFERENCES "User"(id),
    FOREIGN KEY (gameid) REFERENCES Game(id)
);

CREATE TABLE Achievement (
    id SERIAL PRIMARY KEY,
    gameid INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    FOREIGN KEY (gameid) REFERENCES Game(id)
);

CREATE TABLE UserAchievement (
    userid INT NOT NULL,
    achievementid INT NOT NULL,
    unlockedAt TIMESTAMP NOT NULL,
    PRIMARY KEY (userid, achievementid),
    FOREIGN KEY (userid) REFERENCES "User"(id),
    FOREIGN KEY (achievementid) REFERENCES Achievement(id)
);

CREATE TABLE FriendLink (
    Userid INT NOT NULL,
    friendid INT NOT NULL,
    PRIMARY KEY (Userid, friendid),
    FOREIGN KEY (Userid) REFERENCES "User"(id),
    FOREIGN KEY (friendid) REFERENCES "User"(id)
);
```

### 3.2 Структура программы

#### Архитектура
```
Game-Home-HaH/
├── stage 3/
│   └── ConsoleApp1/
│       ├── Models/
│       │   ├── User.cs
│       │   ├── Game.cs
│       │   └── GameSession.cs
│       ├── Services/
│       │   ├── UserService.cs
│       │   ├── GameService.cs
│       │   └── GameSessionService.cs
│       └── Repositories/
│           ├── UserRepository.cs
│           ├── GameRepository.cs
│           └── GameSessionRepository.cs
├── stage 4/
│   ├── Models/
│   ├── Repositories/
│   └── Utils/
└── stage 5/
    ├── Services/
    ├── Validators/
    └── Exceptions/
```

#### Соответствие принципам ООП

1. **Инкапсуляция**
   ```csharp
   public class User
   {
       private string _password;
       public string Password
       {
           get => _password;
           private set => _password = HashPassword(value);
       }
   }
   ```

2. **Наследование**
   ```csharp
   public abstract class BaseEntity
   {
       public int Id { get; set; }
   }

   public class User : BaseEntity
   {
       public string Username { get; set; }
   }
   ```

3. **Полиморфизм**
   ```csharp
   public interface IRepository<T>
   {
       Task<T> GetByIdAsync(int id);
       Task<IEnumerable<T>> GetAllAsync();
   }

   public class UserRepository : IRepository<User>
   {
       // Реализация методов
   }
   ```

### 3.3 Технические детали реализации

#### Использование LINQ
```csharp
// Получение статистики игр пользователя
public async Task<GameStats> GetUserGameStats(int userId)
{
    return await _context.GameSessions
        .Where(gs => gs.UserId == userId)
        .GroupBy(gs => gs.Game)
        .Select(g => new GameStats
        {
            GameName = g.Key.Title,
            TotalPlayTime = g.Sum(gs => gs.DurationMinutes),
            AchievementsUnlocked = g.Key.Achievements
                .Count(a => a.UserAchievements
                    .Any(ua => ua.UserId == userId))
        })
        .ToListAsync();
}
```

#### Асинхронные операции
```csharp
public async Task<bool> UnlockAchievement(int userId, int achievementId)
{
    using var transaction = await _context.Database.BeginTransactionAsync();
    try
    {
        var userAchievement = new UserAchievement
        {
            UserId = userId,
            AchievementId = achievementId,
            UnlockedAt = DateTime.UtcNow
        };
        
        await _context.UserAchievements.AddAsync(userAchievement);
        await _context.SaveChangesAsync();
        await transaction.CommitAsync();
        return true;
    }
    catch (Exception)
    {
        await transaction.RollbackAsync();
        return false;
    }
}
```

#### Обработка ошибок
```csharp
public class DatabaseException : Exception
{
    public DatabaseException(string message, Exception inner) 
        : base(message, inner) { }
}

public class UserService
{
    public async Task<User> GetUserById(int id)
    {
        try
        {
            return await _userRepository.GetByIdAsync(id);
        }
        catch (PostgresException ex) when (ex.SqlState == "23505")
        {
            throw new DatabaseException("Дубликат данных", ex);
        }
        catch (NpgsqlException ex)
        {
            throw new DatabaseException("Ошибка подключения к БД", ex);
        }
    }
}
```

## 4. Последние изменения и улучшения

### 4.1 Этап 3
- Разделение на слои (Models, Services, Repositories)
- Удаление прямого взаимодействия с БД из Program.cs
- Добавление новых пунктов меню
- Улучшение обработки ошибок

### 4.2 Этап 4
- Внедрение Dependency Injection
- Использование Entity Framework Core (добавлен контекст БД в Utils)
- Создание моделей, репозиториев и вспомогательных классов для работы с данными
- Асинхронные операции
- Расширенная функциональность: управление пользователями, игровыми сессиями, друзьями

### 4.3 Этап 5
- Валидация данных (FluentValidation)
- Расширенная обработка ошибок (пользовательские исключения)
- Улучшенное управление пользователями (добавлены методы обновления, удаления, получения сессий и друзей)
- Полная реализация сервисов для работы с бизнес-логикой

