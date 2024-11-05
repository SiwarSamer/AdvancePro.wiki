
## Weather-Based Dress Recommendation

### Overview
The Weather-Based Dress Recommendation feature utilizes external weather data to filter dresses based on the current season in a user-specified city. This enables users to see only weather-appropriate dresses, enhancing usability and improving user experience.

### Key Components

- **Weather Service**: Fetches weather data for the specified city from an external weather API.
- **Dress Filtering by Season**: Recommends dresses based on the season determined from the city's current temperature.

---

### Detailed Description

#### 1. Weather Data Fetching (`weatherService.js`)

**File Path**: `src/modules/services/weatherService.js`

This service uses Axios to call the OpenWeather API and retrieve real-time weather data for the specified city. 

**Key Points**:
- **API Key**: The API key is stored securely in the `.env` file under the variable `WEATHER_API_KEY`.
- **Temperature Units**: The API fetches temperature data in Celsius (`units=metric`), simplifying seasonal logic.
  
**Code**:
```javascript
const axios = require('axios');

const getWeatherData = async (city) => {
    const apiKey = process.env.WEATHER_API_KEY;
    const response = await axios.get(`https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`);
    return response.data;
};

module.exports = { getWeatherData };
```

This function is called by the controller to retrieve weather data based on the user-provided city.

---

#### 2. Dress Recommendation Controller (`dressController.js`)

**File Path**: `src/modules/controllers/dressController.js`

The controller function `getDressesByCityAndSeason` processes the request and utilizes the weather data to recommend dresses. Here’s a breakdown of the logic:

- **Extract City Parameter**: The city parameter is required and is extracted from the query.
- **Temperature-Based Season Logic**:
  - **Winter**: Temperature <= 10°C
  - **Spring**: Temperature between 10°C and 20°C
  - **Summer**: Temperature >= 20°C
  - **Fall**: Optionally defined with similar conditions as spring
- **Dress Filtering by Style**: The style filter (`winter`, `summer`, `spring`, `fall`) is set based on the determined season. The function then queries the database for available dresses matching the style for the identified season.

**Code**:
```javascript
const Dress = require('../../../db/models/dress.model');
const { getWeatherData } = require('../services/weatherService');

const getDressesByCityAndSeason = async (req, res) => {
    const { city } = req.query;
    try {
        if (!city) {
            return res.status(400).json({ message: 'City is required' });
        }

        const weatherData = await getWeatherData(city);
        const temp = weatherData?.main?.temp;

        if (temp === undefined) {
            return res.status(500).json({ message: 'Invalid weather data received' });
        }

        const isWinter = temp <= 10;
        const isSummer = temp >= 20;
        const isSpring = temp > 10 && temp < 20;
        const isFall = temp >= 10 && temp < 20;

        const whereClause = { available: true };
        if (isWinter) whereClause.style = 'winter';
        else if (isSummer) whereClause.style = 'summer';
        else if (isSpring) whereClause.style = 'spring';
        else whereClause.style = 'fall';

        const dresses = await Dress.findAll({ where: whereClause });
        res.json({ dresses, isWinter, isSummer, isSpring, isFall });
    } catch (error) {
        res.status(500).json({ message: 'Error fetching dresses', error: error.message });
    }
};

module.exports = { getDressesByCityAndSeason };
```

---

#### 3. Dress Routes (`dressRoutes.js`)

**File Path**: `src/modules/routes/dressRoutes.js`

The `/dresses-by-city` endpoint allows users to get weather-appropriate dresses by specifying the city as a query parameter.

**Code**:
```javascript
const express = require('express');
const { getDressesByCityAndSeason } = require('../controllers/dressController');
const router = express.Router();

router.get('/dresses-by-city', getDressesByCityAndSeason);

module.exports = router;
```

**Usage**: `GET /dresses-by-city?city={city_name}`

---

### Environment Configuration

To enable this feature, add the weather API key in the `.env` file:
```
WEATHER_API_KEY=your_openweather_api_key
```

### Example Workflow

1. **Client Request**: The user accesses `/dresses-by-city` with a city parameter.
2. **Weather Data Retrieval**: The controller fetches the weather data for the specified city.
3. **Season-Based Filtering**: The temperature data determines the season, and a filtered dress list is returned to the user.

---

### Error Handling

- **City Validation**: If the city is missing, a `400` status code and error message are returned.
- **Weather API Errors**: If the weather API fails or returns invalid data, a `500` status code with an error message is returned.

---

This feature provides users with relevant dress options based on their local weather, improving convenience and enhancing user experience.