

In order to test out this project, follow these steps:
- clone the repository
- run: npm install, this will install the required frontend packages
- run: npm run build, this will make the production react build folder
- run: python3 -m venv venv
- then activate the virtual environment
- run: pip install -r requirements.txt
- Set .env file
- sample .env file 
    REACT_APP_API_URL = `http://localhost:8000/`
    DATABASE_NAME=db_name
    DATABASE_USER=db_user
    DATABASE_PASSWORD=password
    DATABASE_PORT=port
    DATABASE_HOST=localhost
    EMAIL_HOST_USER = 'app user email'  
    EMAIL_HOST_PASSWORD = 'app password'
    EMAIL_USE_TLS = True

- in contacts/views.py, under the send_mail function, input the email you are using
