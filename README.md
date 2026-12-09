# Crime Rate Prediction System

## 📌 Project Overview

The **Crime Rate Prediction System** is a Python-based web application developed using Flask and Machine Learning. It predicts crime rates based on the selected city, crime type, and year.

The application provides an estimated crime rate, crime status, and number of predicted cases to help users understand crime patterns across different cities in India.

## 🎯 Project Objectives

- To predict crime rates using Machine Learning.
- To analyze crime patterns in different Indian cities.
- To estimate crime rates based on different crime categories.
- To provide an easy-to-use web interface for crime prediction.
- To display predicted crime status and estimated cases.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Framework:** Flask
- **Machine Learning:** Scikit-learn
- **Frontend:** HTML, CSS, JavaScript
- **Model Storage:** Pickle
- **Development Environment:** Visual Studio Code

## ✨ Features

- City-based crime prediction.
- Multiple crime category selection.
- Year-based crime prediction.
- Estimated crime rate calculation.
- Crime status classification:
  - Very Low Crime Area
  - Low Crime Area
  - High Crime Area
  - Very High Crime Area
- Estimated number of crime cases.
- User-friendly web interface.

## 🏙️ Cities Supported

The application supports the following cities:

1. Ahmedabad
2. Bengaluru
3. Chennai
4. Coimbatore
5. Delhi
6. Ghaziabad
7. Hyderabad
8. Indore
9. Jaipur
10. Kanpur
11. Kochi
12. Kolkata
13. Kozhikode
14. Lucknow
15. Mumbai
16. Nagpur
17. Patna
18. Pune
19. Surat

## 📂 Project Structure

```text
Crime-Rate-Prediction/
│
├── app.py
│
├── Model/
│   └── model.pkl
│
├── templates/
│   ├── dashboard.html
│   └── result.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── .gitignore
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/USERNAME/Crime-Rate-Prediction.git
```

### Step 2: Navigate to Project Folder

```bash
cd Crime-Rate-Prediction
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install Required Libraries

```bash
python -m pip install flask scikit-learn
```

### Step 6: Run the Application

```bash
python app.py
```

### Step 7: Open in Browser

Open the following URL in your browser:

```text
http://127.0.0.1:5000/
```

## 🔍 How to Use

1. Open the Crime Rate Prediction web application.
2. Select your desired city.
3. Select the crime category.
4. Enter the prediction year.
5. Submit the details.
6. View the predicted crime rate, crime status, and estimated number of cases.

## 📊 Crime Categories

The application supports these crime categories:

- Crime Committed by Juveniles
- Crime Against SC
- Crime Against ST
- Crime Against Senior Citizens
- Crime Against Children
- Crime Against Women
- Cyber Crimes
- Economic Offences
- Kidnapping
- Murder

## 📌 Note

- The application requires the trained machine learning model file `Model/model.pkl`.
- The model file must be present in the correct directory.
- Population growth is estimated using an assumed annual growth rate of 1%.
- Predictions are estimates and should not be treated as official crime statistics.

## 🚀 Future Enhancements

- Add more cities and crime categories.
- Improve prediction accuracy with updated datasets.
- Add graphical crime analysis and visualization.
- Implement year-wise crime trend analysis.
- Develop an interactive dashboard.
- Add downloadable prediction reports.

## 👨‍💻 Author

**Puja Mahajan**

GitHub: [https://github.com/](https://github.com/) PujaMahajan-05



## 📄 License

This project is developed for educational and academic purposes.
