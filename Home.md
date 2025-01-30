Welcome to the test wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather Dashboard</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .weather-info { margin-top: 20px; }
        .error { color: red; }
    </style>
</head>
<body>
    <h1>Weather Dashboard</h1>
    <input type="text" id="city" placeholder="Enter city name">
    <button onclick="getWeather()">Get Weather</button>
    <div class="weather-info" id="weather-info"></div>

    <script>
        // Define the getWeather function here
        function getWeather() {
            const city = document.getElementById('city').value;
            const weatherInfoDiv = document.getElementById('weather-info');
            
            if (city === '') {
                weatherInfoDiv.innerHTML = '<p class="error">Please enter a city name.</p>';
                return;
            }

            fetch(`http://127.0.0.1:5000/weather?city=${city}`)
                .then(response => response.json())
                .then(data => {
                    if (data.error) {
                        weatherInfoDiv.innerHTML = `<p class="error">${data.error}</p>`;
                    } else {
                        weatherInfoDiv.innerHTML = `
                            <h3>Weather in ${data.city}</h3>
                            <p>Temperature: ${data.temperature}°C</p>
                            <p>Condition: ${data.weather}</p>
                            <p>Humidity: ${data.humidity}%</p>
                        `;
                    }
                })
                .catch(err => {
                    weatherInfoDiv.innerHTML = '<p class="error">Error fetching data.</p>';
                });
        }
    </script>
</body>
</html>
