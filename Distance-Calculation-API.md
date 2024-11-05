
# ## Distance Calculation API Overview

This project includes an API service that calculates the distance between a user’s location and the pickup location of an item (e.g., a dress) using the Google Maps Distance Matrix API. This functionality is implemented in two main modules:

1. **Service Module** (`locationService.js`)
2. **Route Module** (`logistics.routes.js`)

---

## ### 1. `locationService.js`

**Path:** `src/modules/services/locationService.js`

**Purpose:** This service is responsible for interacting with the Google Maps Distance Matrix API to calculate distances between two geographical locations (origin and destination). 

**Key Features:**
- Uses [Axios](https://github.com/axios/axios) to send HTTP requests.
- Loads the Google Maps API key from environment variables for security.
- Includes error handling and logs for better debugging.
- Converts distance from meters to kilometers.

**Code Snippet:** 

```javascript
const axios = require('axios');
require('dotenv').config();

const calculateDistance = async (origin, destination) => {
    try {
        const apiKey = process.env.GOOGLE_MAPS_API_KEY;
        if (!apiKey) throw new Error('Google Maps API key is not defined in .env');

        const response = await axios.get(
            `https://maps.googleapis.com/maps/api/distancematrix/json`,
            {
                params: { origins: origin, destinations: destination, key: apiKey },
                timeout: 5000,
            }
        );

        const { data } = response;
        if (data.rows[0].elements[0].status === "OK") {
            return data.rows[0].elements[0].distance.value / 1000;
        }

        throw new Error('Distance calculation failed');
    } catch (error) {
        console.error('API Error:', error.message);
        return { error: 'Distance calculation failed', details: error.message };
    }
};

module.exports = { calculateDistance };
```

## **Environment Variable:**
- `GOOGLE_MAPS_API_KEY` - The API key for Google Maps.

### ### 2. `logistics.routes.js`

**Path:** `src/modules/routes/logistics.routes.js`

**Purpose:** This Express route calculates the distance between the user's location and a specific dress pickup point.

**Endpoint:** `/distance/:dressId`

- **Method:** GET
- **Parameters:**
  - `dressId` (URL parameter) - ID of the dress.
  - `userLatitude` and `userLongitude` (Query parameters) - Coordinates of the user’s location.
  
- **Response:**
  - Returns the distance in kilometers and a message if the item is within a proximity limit.

**Code Snippet:**

```javascript
router.get('/distance/:dressId', async (req, res) => {
    const { dressId } = req.params;
    const { userLatitude, userLongitude } = req.query;

    // Validation checks
    if (!userLatitude || !userLongitude || isNaN(userLatitude) || isNaN(userLongitude)) {
        return res.status(400).json({ message: 'Valid user coordinates are required' });
    }
    if (isNaN(dressId)) {
        return res.status(400).json({ message: 'Invalid dress ID' });
    }

    try {
        const dress = await Dress.findByPk(dressId);
        if (!dress || !dress.pickupLatitude || !dress.pickupLongitude) {
            return res.status(404).json({ message: 'Dress location not found' });
        }

        const origin = `${userLatitude},${userLongitude}`;
        const destination = `${dress.pickupLatitude},${dress.pickupLongitude}`;
        const distance = await calculateDistance(origin, destination);

        const proximityLimit = 10;
        const message = distance <= proximityLimit ? 'Item nearby! Ready for pickup or delivery.' : 'Distance calculated successfully.';

        res.json({ distance, message });
    } catch (error) {
        res.status(500).json({ message: 'Server error', error: error.message });
    }
});

module.exports = router;
```

### ### 3. Database Schema (Dress Model)

**Path:** `db/models/dress.model.js`

**Relevant Fields:**
- **pickupLatitude** - Latitude of the dress pickup location.
- **pickupLongitude** - Longitude of the dress pickup location.

These fields are used by the distance calculation service to determine the pickup location of a specific dress.

