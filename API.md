# 📡 Documentation de l'API

Cette application utilise l'API **OpenWeatherMap**.

---

## 🔹 Endpoint principal

### `GET https://api.openweathermap.org/data/2.5/weather`

---

## 📥 Paramètres

| Nom   | Type   | Obligatoire | Description                          |
|-------|--------|-------------|--------------------------------------|
| q     | string | ✔️          | Ville recherchée                     |
| appid | string | ✔️          | Votre clé API OpenWeatherMap         |
| units | string | ❌          | Format (metric, imperial…)           |

---

## 📝 Exemple de requête

```bash
GET "https://api.openweathermap.org/data/2.5/weather?q=Paris&appid=API_KEY&units=metric"
