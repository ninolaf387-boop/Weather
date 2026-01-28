# Weather
It is free to use. This app is very accurate in predicting the weather. This app does not endanger your personal information.
const express = require("express");
const axios = require("axios");
const cors = require("cors");

const app = express();
app.use(cors());

const API_KEY = "YOUR_API_KEY_HERE";

// Location (lat, lon) အလိုက် weather ယူ
app.get("/weather-by-location", async (req, res) => {
    const { lat, lon } = req.query;

    try {
        const url = `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&appid=${API_KEY}&units=metric`;
        const response = await axios.get(url);
        res.json(response.data);
    } catch (error) {
        res.status(500).json({ error: "Weather fetch error" });
    }
});

// Country + City အလိုက် weather ယူ
app.get("/weather-by-country", async (req, res) => {
    const { city, country } = req.query;

    try {
        const url = `https://api.openweathermap.org/data/2.5/weather?q=${city},${country}&appid=${API_KEY}&units=metric`;
        const response = await axios.get(url);
        res.json(response.data);
    } catch (error) {
        res.status(500).json({ error: "Weather fetch error" });
    }
});

app.listen(3000, () => console.log("Server running on port 3000"));
