# Задание 2 

1) Пример REST API запроса: `GET /api/v1/partner-stores`
2) Пример ответа в формате JSON
```json
{
  "stores": [
    {
      "id": "ffb9b25e-f6bf-4b54-bedf-81d660c13cbb", // Я бы использовал uuid4 для айдишников
      "name": "METRO",
      "logo_url": "https://petrushka.ru/logos/metro.png",
      "delivery": {
        "type": "time_slot", // Тип доставки так как у ВкусВилл есть быстрая доставка
        "label": "Ближайшая доставка сегодня 21:00–23:00",
        "from": "21:00",
        "to": "23:00"
      },
      "redirect_url": "https://metro.partner-site.com",
      "is_available": true
    },
    {
      "id": "1680a2aa-6ef8-4a65-94a5-5adc804b8c78",
      "name": "Ашан",
      "logo_url": "https://petrushka.ru/logos/auchan.png",
      "delivery": {
        "type": "time_slot",
        "label": "Ближайшая доставка сегодня 18:00–20:00",
        "from": "18:00",
        "to": "20:00"
      },
      "redirect_url": "https://auchan.partner-site.com",
      "is_available": true
    },
    {
      "id": "d6ed8224-85ee-4278-af65-953c858a85ef",
      "name": "ВкусВилл",
      "logo_url": "https://petrushka.ru/logos/vkusvill.png",
      "delivery": {
        "type": "express",
        "label": "Быстрая доставка от 20 до 60 минут",
        "min_minutes": 20,
        "max_minutes": 60
      },
      "redirect_url": "https://vkusvill.partner-site.com",
      "is_available": true
    },
    {
      "id": "63a759a6-e1d7-4340-ab0f-7727b6c6e6d4",
      "name": "Виктория",
      "logo_url": "https://petrushka.ru/logos/victoria.png",
      "delivery": {
        "type": "time_slot",
        "label": "Ближайшая доставка сегодня 17:00–19:00",
        "from": "17:00",
        "to": "19:00"
      },
      "redirect_url": "https://victoria.partner-site.com",
      "is_available": true
    }
  ]
}
```