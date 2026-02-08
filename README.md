# قضيتی (Qadaya-ti) - Legal Management Application

قضيتی (Qadaya-ti) is a smart legal management application designed specifically for Sudanese lawyers. It digitizes traditional law offices, making it easier to manage cases, track court sessions, and store client files in one secure place, considering the infrastructure and internet conditions in Sudan.

The application features a modern, responsive landing page that showcases its key features and provides easy access to the login and registration forms.

## Features

### Core Features
- **Case Management**: Create and manage legal cases with details including case number, type, court, parties, and status
- **Legal Calendar**: Schedule court sessions with smart notifications before hearings
- **Client Management**: CRM system to store client information and communication history
- **Document Archive**: Upload, scan, and search documents with OCR support
- **Financial Management**: Track fees, expenses, and generate financial reports

### Unique Selling Points
- **Offline Mode**: Full functionality without internet connection, with automatic sync when online
- **Sudanese Legal Terminology**: Built with understanding of local legal terms
- **Payment Integration**: Send invoices with payment links via WhatsApp
- **Document Templates**: Pre-made legal document templates for quick PDF generation

## Tech Stack

### Backend
- Node.js + Express.js
- MongoDB with Mongoose
- JWT Authentication
- Multer for file uploads
- PDFKit for document generation

### Frontend (Web Dashboard)
- React.js
- TypeScript
- Tailwind CSS
- Axios for API calls
- React Router for navigation

### Mobile App
- React Native
- Redux for state management
- AsyncStorage for offline storage
- React Navigation for routing

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- npm or yarn

### Backend Setup
1. Install dependencies:
```bash
npm install
```

2. Create `.env` file with your configuration:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/qadaya-ti
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development
```

3. Start the server:
```bash
npm run dev
```

### Frontend Setup
1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `PUT /api/auth/change-password` - Change password

### Cases
- `GET /api/cases` - Get all cases
- `GET /api/cases/:id` - Get case by ID
- `POST /api/cases` - Create new case
- `PUT /api/cases/:id` - Update case
- `DELETE /api/cases/:id` - Delete case
- `GET /api/cases/search/:query` - Search cases

### Clients
- `GET /api/clients` - Get all clients
- `GET /api/clients/:id` - Get client by ID
- `POST /api/clients` - Create new client
- `PUT /api/clients/:id` - Update client
- `DELETE /api/clients/:id` - Delete client
- `POST /api/clients/:id/communication` - Add communication history
- `GET /api/clients/search/:query` - Search clients

### Calendar
- `GET /api/calendar` - Get calendar events
- `GET /api/calendar/:id` - Get event by ID
- `POST /api/calendar` - Create new event
- `PUT /api/calendar/:id` - Update event
- `DELETE /api/calendar/:id` - Delete event
- `GET /api/calendar/today/events` - Get today's events
- `PUT /api/calendar/:id/outcome` - Record session outcome

### Documents
- `GET /api/documents` - Get all documents
- `GET /api/documents/:id` - Get document by ID
- `POST /api/documents` - Upload document
- `PUT /api/documents/:id` - Update document
- `DELETE /api/documents/:id` - Delete document
- `GET /api/documents/download/:id` - Download document
- `GET /api/documents/search/:query` - Search documents

### Financials
- `GET /api/financials` - Get all financial records
- `GET /api/financials/:id` - Get financial record by ID
- `POST /api/financials` - Create financial record
- `PUT /api/financials/:id` - Update financial record
- `DELETE /api/financials/:id` - Delete financial record
- `GET /api/financials/reports/summary` - Get financial summary
- `GET /api/financials/reports/case/:caseId` - Get case financial report

## Database Models

### User
- Full name, email, phone, license number, law firm
- Subscription type (free, premium, enterprise)
- Case limit for free plan

### Case
- Case number, type, court, parties
- Case stage, status, description
- Lawyer, client, files, court dates

### Client
- Full name, national ID, phone, address
- Communication history, associated cases

### Calendar
- Event title, date, time, type
- Case, client, lawyer, status
- Reminders, outcome, next date

### Document
- Title, type, file URL
- Case, client, lawyer
- OCR text for search functionality

### Financial
- Type (fee or expense), description, amount
- Currency, date, payment method
- Status (paid, pending, cancelled)

## Security Features

- End-to-end encryption of all data
- JWT authentication with secure tokens
- Password hashing using bcrypt
- Role-based access control
- API rate limiting

## Contributing

Please read our contributing guidelines for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions or support, please contact us at support@qadaya-ti.com

## Privacy Policy

Your privacy is important to us. Please read our privacy policy to understand how we collect, use, and protect your information.