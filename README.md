# SignCrypt 🚀

An inclusive communication platform integrating gesture recognition, Morse code input, and encrypted messaging for the speech and hearing-impaired community.

## Features

- **Gesture Recognition**: Real-time ASL gesture recognition using webcam
- **Morse Code Detection**: Webcam-based Morse code input (OK = dot, Swag = dash)
- **Encrypted Messaging**: Secure communication with AES/RSA encryption
- **SOS Alert System**: Emergency SMS alerts to registered contacts
- **Chatbot Assistant**: AI-powered conversational support
- **Emergency Contacts Management**: CRUD operations for emergency contacts
- **Responsive Design**: Mobile-first design with bottom navbar on mobile

## Tech Stack

- **Backend**: Flask (Python)
- **Frontend**: ReactJS
- **Database**: SQLite (for development)
- **Encryption**: Fernet/AES
- **SMS**: Twilio (for SOS alerts)

## Project Structure

```
signcrypt/
├── backend/
│   ├── app.py
│   ├── models/
│   ├── routes/
│   └── utils/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── utils/
│   └── package.json
└── README.md
```

## Setup Instructions

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## API Endpoints

- `POST /api/register` - User registration
- `GET /api/user/<name>` - Get user info
- `POST /api/encrypt` - Encrypt message
- `POST /api/decrypt` - Decrypt message
- `POST /api/sos` - Send SOS alert
- `GET /api/contacts` - Get emergency contacts
- `POST /api/contacts` - Add emergency contact
- `DELETE /api/contacts/<id>` - Delete emergency contact

## Development Status

- [x] Project structure setup
- [x] Flask backend with basic routes
- [x] React frontend with responsive design
- [x] User registration system
- [x] Home page with welcome screen
- [x] Navigation system
- [ ] Gesture recognition integration
- [ ] Morse code detection
- [ ] Encryption/decryption logic
- [ ] SOS alert system
- [ ] Chatbot assistant
- [ ] Emergency contacts management 