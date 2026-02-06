# 🔒 Руководство по безопасности сайта

## ⚠️ КРИТИЧЕСКИ ВАЖНО

### 1. Настройка Telegram бота

**НЕ ПУБЛИКУЙТЕ ТОКЕНЫ В ОТКРЫТОМ ДОСТУПЕ!**

В файле `index.html` найдите строки:
```javascript
const TELEGRAM_BOT_TOKEN = 'YOUR_BOT_TOKEN_HERE';
const TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID_HERE';
```

Замените на ваши реальные данные:
```javascript
const TELEGRAM_BOT_TOKEN = 'ваш_токен_от_BotFather';
const TELEGRAM_CHAT_ID = 'ваш_chat_id';
```

### 2. Для продакшена (рекомендуется)

Для публичного сайта используйте серверную часть:

#### Вариант A: Node.js сервер
```javascript
// server.js
const express = require('express');
const app = express();

app.post('/api/booking', async (req, res) => {
  const { name, phone, date, time, duration, guests, message } = req.body;
  
  // Валидация и отправка в Telegram
  const response = await fetch(`https://api.telegram.org/bot${process.env.TELEGRAM_BOT_TOKEN}/sendMessage`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      chat_id: process.env.TELEGRAM_CHAT_ID,
      text: `Новая заявка от ${name}...`
    })
  });
  
  res.json({ success: true });
});
```

#### Вариант B: PHP сервер
```php
<?php
// booking.php
$bot_token = $_ENV['TELEGRAM_BOT_TOKEN'];
$chat_id = $_ENV['TELEGRAM_CHAT_ID'];

$data = [
    'chat_id' => $chat_id,
    'text' => "Новая заявка от " . $_POST['name']
];

$response = file_get_contents("https://api.telegram.org/bot{$bot_token}/sendMessage?" . http_build_query($data));
?>
```

## 🛡️ Реализованные меры безопасности

### ✅ Защита от спама
- Лимит: 5 отправок в час на пользователя
- Кулдаун: 30 секунд между отправками
- Автоматический сброс счетчиков

### ✅ Валидация данных
- Проверка имени (только буквы, 2-50 символов)
- Валидация телефона (российские номера)
- Проверка даты (не в прошлом)
- Ограничение длины сообщений (1000 символов)

### ✅ Санитизация данных
- Удаление HTML тегов
- Блокировка JavaScript ссылок
- Удаление event handlers
- Экранирование Markdown символов

### ✅ Безопасные заголовки
- Content Security Policy (CSP)
- X-Content-Type-Options
- X-Frame-Options
- X-XSS-Protection
- Referrer Policy

### ✅ Защита от XSS
- Санитизация всех пользовательских данных
- Экранирование специальных символов
- CSP заголовки

## 🚀 Дополнительные рекомендации

### 1. HTTPS
Обязательно используйте HTTPS в продакшене:
```bash
# Let's Encrypt (бесплатно)
certbot --nginx -d yourdomain.com
```

### 2. Firewall
Настройте файрвол:
```bash
# UFW (Ubuntu)
ufw allow 22    # SSH
ufw allow 80    # HTTP
ufw allow 443   # HTTPS
ufw enable
```

### 3. Резервное копирование
```bash
# Автоматический бэкап
0 2 * * * tar -czf /backup/site-$(date +\%Y\%m\%d).tar.gz /var/www/html/
```

### 4. Мониторинг
- Настройте логирование ошибок
- Используйте сервисы мониторинга (UptimeRobot, Pingdom)
- Настройте уведомления о сбоях

### 5. Обновления
- Регулярно обновляйте сервер
- Следите за уязвимостями в зависимостях
- Используйте автоматические обновления безопасности

## 🔍 Проверка безопасности

### Онлайн инструменты:
- [Security Headers](https://securityheaders.com/)
- [Mozilla Observatory](https://observatory.mozilla.org/)
- [SSL Labs](https://www.ssllabs.com/ssltest/)

### Локальная проверка:
```bash
# Проверка заголовков
curl -I https://yourdomain.com

# Проверка SSL
openssl s_client -connect yourdomain.com:443
```

## 📞 Контакты для поддержки

При обнаружении уязвимостей:
1. НЕ публикуйте информацию публично
2. Свяжитесь с администратором
3. Предоставьте детали проблемы

---

**Помните: Безопасность - это процесс, а не разовое действие!**

