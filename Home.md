# **Weather App Wiki**

## **Introduction**
The Weather App is a simple web application that fetches and displays real-time weather information for any city. It is built with **Flask** (Python), **HTML**, and **CSS** and uses the **OpenWeatherMap API** to retrieve weather data. This application is designed to be lightweight, user-friendly, and easily deployable on platforms like **Azure App Service**.

---

## **Features**
- **Search Weather by City**: Enter a city name to get its current weather.
- **Weather Details**:
  - Current temperature in Celsius.
  - Weather description (e.g., Clear, Rainy, Snowy).
  - Weather icon for visual representation.
- Clean and responsive user interface.

---

## **Technology Stack**
- **Backend**: Python (Flask Framework)
- **Frontend**: HTML, CSS
- **API**: OpenWeatherMap API for weather data
- **Server**: Gunicorn (for production deployment)
- **Hosting**: Microsoft Azure (optional)

---

## **Getting Started**

### **Requirements**
- Python 3.x
- pip (Python package manager)
- OpenWeatherMap API Key

### **Installation**
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/weather-app.git
   ```

2. Navigate to the project directory:
   ```bash
   cd weather-app
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Add your OpenWeatherMap API Key in `app.py`:
   ```python
   API_KEY = "your_openweathermap_api_key"
   ```

5. Run the Flask application:
   ```bash
   python app.py
   ```

6. Open your browser and navigate to:
   ```
   http://127.0.0.1:5000/
   ```

---

## **Deployment**
### **Deploying to Azure**
The Weather App can be deployed on Microsoft Azure using the following steps:
1. Create an Azure App Service and configure the environment.
2. Push the code to Azure using Git or the Azure CLI.
3. Set up the OpenWeatherMap API key as an environment variable in Azure's application settings.
4. Access the app via the Azure URL.

For detailed deployment instructions, refer to the [[Deployment Guide](https://chatgpt.com/c/link-to-deployment-instructions)](link-to-deployment-instructions).

---

## **API Documentation**
The app uses the **OpenWeatherMap API** for weather data. Below is an example API call:
```
https://api.openweathermap.org/data/2.5/weather?q={city name}&appid={API key}&units=metric
```

### API Parameters:
- `q`: City name (e.g., `London`)
- `appid`: Your OpenWeatherMap API key
- `units`: Measurement units (`metric` for Celsius)

---

## **Contributing**
Contributions are welcome! If you'd like to improve the app, please follow these steps:
1. Fork the repository.
2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes and commit them:
   ```bash
   git commit -m "Add your message here"
   ```
4. Push to your branch:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a pull request.

---

## **License**
This project is licensed under the [[MIT License](https://chatgpt.com/c/link-to-license)](link-to-license).

---

This Wiki structure ensures a clear and professional presentation of your project. It provides all necessary information while remaining easy to navigate.