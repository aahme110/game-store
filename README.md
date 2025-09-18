# Computer Game Shop

Computer Game Shop web app built with Django.

## Features

- View all games  
- View details of a single game  
- View games by platform (PS5, Xbox, Switch, etc.)  
- Display out-of-stock message when stock is empty  
- Add games to a user’s shopping basket  
- View shopping basket with updated stock management  
- Staff can add new games via custom Django forms  
- Bootstrap preloaded in base template  

## Accounts

### Admin
```bash
Username: admin@admin.com  
Password: testing123456
```
Or create your own superuser by running:  
```bash
python manage.py createsuperuser  
```
### Demo User  
```bash
Username: user  
Email: user@user.com  
Password: user123456  
```
## Installation

Clone the repository:

Go into the backend folder and follow these steps:
```bash  
git clone https://github.com/aahme110/game-store
cd game-store    
```
Create and activate a virtual environment:
```bash  
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows  
```
Install dependencies:

```bash  
pip install -r requirements.txt 
```
Apply migrations:  
```bash
python manage.py migrate  
```
Run the development server:  
```bash
python manage.py runserver  
```
Visit the app in your browser:  
```bash
http://127.0.0.1:8000  
```
## Usage

- Browse all games  
- Filter games by platform  
- View single game details  
- Add items to basket (stock decreases automatically)   
- View and manage shopping basket
- Staff can add new games via custom forms
- Admin panel available for full management
