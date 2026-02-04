# Chemical Equipment Parameter Visualizer

A hybrid **Web + Desktop** application for data visualization and analytics of chemical equipment. Built for the FOSSEE Semester Long Internship 2026 screening task.

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Django](https://img.shields.io/badge/Django-4.2-green.svg)
![React](https://img.shields.io/badge/React-18.2-61DAFB.svg)
![PyQt5](https://img.shields.io/badge/PyQt5-5.15-41CD52.svg)

## 📋 Project Overview

This application allows users to upload CSV files containing chemical equipment data (Equipment Name, Type, Flowrate, Pressure, Temperature) and provides:

- **Data Summary Statistics** - Total count, averages, and type distribution
- **Interactive Visualizations** - Bar charts, pie charts, and line graphs
- **History Management** - Stores last 5 uploaded datasets
- **PDF Report Generation** - Downloadable analysis reports
- **Basic Authentication** - User registration and login

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Django Backend                          │
│                    (REST API + SQLite DB)                       │
└──────────────────┬────────────────────────┬─────────────────────┘
                   │                        │
         ┌─────────▼─────────┐    ┌─────────▼─────────┐
         │   React Web App   │    │  PyQt5 Desktop    │
         │   (Chart.js)      │    │  (Matplotlib)     │
         └───────────────────┘    └───────────────────┘
```

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend (Web) | React.js + Chart.js | Web-based data visualization |
| Frontend (Desktop) | PyQt5 + Matplotlib | Desktop application |
| Backend | Django + Django REST Framework | API server |
| Data Processing | Pandas | CSV parsing & analytics |
| Database | SQLite | Store upload history |
| PDF Generation | ReportLab | Generate reports |

## 📁 Project Structure

```
web_app_screening_task/
├── backend/                    # Django Backend
│   ├── api/                    # REST API app
│   │   ├── models.py           # Database models
│   │   ├── serializers.py      # DRF serializers
│   │   ├── views.py            # API endpoints
│   │   ├── urls.py             # URL routing
│   │   └── utils.py            # CSV parsing & PDF generation
│   ├── chemical_equipment_api/ # Django project settings
│   ├── manage.py
│   └── requirements.txt
├── frontend/                   # React Web Frontend
│   ├── src/
│   │   ├── App.jsx             # Main React component
│   │   ├── api.js              # API service
│   │   ├── index.css           # Styling
│   │   └── main.jsx            # Entry point
│   ├── package.json
│   └── vite.config.js
├── desktop/                    # PyQt5 Desktop App
│   ├── main.py                 # Desktop application
│   └── requirements.txt
├── sample_equipment_data.csv   # Sample data for testing
└── README.md
```

## 🚀 Setup Instructions

### Prerequisites

- Python 3.9 or higher
- Node.js 18+ and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/chemical-equipment-visualizer.git
cd chemical-equipment-visualizer
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser (optional)
python manage.py createsuperuser

# Start the server
python manage.py runserver
```

The backend will be available at `http://localhost:8000`

### 3. React Web Frontend Setup

```bash
# Open new terminal, navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The web app will be available at `http://localhost:3000`

### 4. PyQt5 Desktop App Setup

```bash
# Open new terminal, navigate to desktop
cd desktop

# Create virtual environment (or use existing)
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Run the desktop app
python main.py
```

> **Note:** Make sure the Django backend is running before using either frontend.

## 📊 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/upload/` | POST | Upload CSV file |
| `/api/summary/<id>/` | GET | Get summary statistics |
| `/api/history/` | GET | Get last 5 uploads |
| `/api/report/<id>/` | GET | Download PDF report |
| `/api/delete/<id>/` | DELETE | Delete an upload |
| `/api/auth/register/` | POST | User registration |
| `/api/auth/login/` | POST | User login |
| `/api/auth/logout/` | POST | User logout |

## 📄 Sample CSV Format

The application expects CSV files with the following columns:

```csv
Equipment Name,Type,Flowrate,Pressure,Temperature
Pump-101,Pump,150.5,3.2,45
Reactor-201,Reactor,75.0,15.8,320
Heat Exchanger-301,Heat Exchanger,200.0,2.5,180
```

A sample file `sample_equipment_data.csv` is included for testing.

## ✨ Features

### Web Application
- 📤 Drag & drop CSV upload
- 📊 Interactive Chart.js visualizations
- 📋 Responsive data table
- 📜 Upload history management
- 📥 PDF report download
- 🔐 User authentication

### Desktop Application
- 📁 File browser for CSV selection
- 📈 Matplotlib charts (Bar, Pie, Line)
- 📋 Sortable data table
- 📜 History panel with quick actions
- 📥 PDF export functionality
- 🎨 Modern dark theme UI

## 🎬 Demo Video

[Link to 2-3 minute demo video]

## 🌐 Deployment (Optional)

The web version can be deployed using:
- **Backend**: Heroku, PythonAnywhere, Railway
- **Frontend**: Vercel, Netlify

## 📝 License

This project was created for the FOSSEE Semester Long Internship 2026 screening task.

## 👤 Author

**Shardul**

---

*Built with ❤️ for FOSSEE Internship 2026*
