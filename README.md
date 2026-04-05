# Asset Manager

A simplified web-based asset management system with user authentication and incomplete asset tracking.

## Quick Start (Easiest Way)

### Windows Users
**Double-click `start_server.bat`** to start the application automatically.

### PowerShell Users
Run `.\start_server.ps1` in PowerShell.

### Manual Start
```powershell
C:\Users\RITESH\AppData\Local\Programs\Python\Python313\python.exe backend.py
```

## Access the Application

1. Open your web browser
2. Go to: `http://localhost:5000`
3. Login with:
   - Username: `admin`
   - Password: `admin123`

## Features

- **User Authentication**: Login/logout with session management
- **Role-Based Access**: Admin and regular user roles
- **Asset Management**: CRUD operations for company assets
- **Incomplete Asset Alerts**: Automatic alerts for assets missing required information
- **User Management**: Admin panel for managing users

## Data Structure

Each asset tracks:
- **Asset ID**: Unique identifier
- **User**: Person assigned to the asset
- **Department**: Department information
- **Company**: Company information
- **Contact**: Contact phone or email

## Setup (Alternative Manual Method)

1. Install dependencies:
   ```bash
   pip install flask flask-cors
   ```

2. Run the backend server:
   ```bash
   python backend.py
   ```

3. Open your browser to `http://localhost:5000`

## Default Credentials

- **Admin**: username: `admin`, password: `admin123`
- Create additional users through the registration form

## API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /auth/logout` - User logout
- `GET /auth/me` - Get current user info
- `POST /auth/register` - User registration

### Assets (Authenticated)
- `GET /assets` - Get all assets
- `POST /assets` - Add new asset
- `PUT /assets/<id>` - Update asset
- `DELETE /assets/<id>` - Delete asset

### Alerts (Authenticated)
- `GET /alerts/incomplete` - Get assets with missing information

### Users (Admin Only)
- `GET /users` - Get all users
- `PUT /users/<id>` - Update user
- `DELETE /users/<id>` - Delete user

## Data Persistence

All data is stored in JSON files:
- `assets.json` - Asset data
- `users.json` - User accounts
- `reports.json` - Generated reports

## Features Removed

- Antivirus Status Tracking
- Device Information (Model, OS, etc.)
- Real-time Statistics Dashboard
- Antivirus Coverage Reports

## Alerts

The system now focuses on completing asset information. Alerts are shown for any assets missing:
- User assignment
- Department
- Company
- Contact information