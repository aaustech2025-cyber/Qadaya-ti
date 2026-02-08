# MongoDB Setup Instructions

## Download and Install MongoDB

1. Download the MongoDB Community Server:
   - Visit https://www.mongodb.com/try/download/community
   - Download the appropriate version for your operating system

2. Install MongoDB:
   - Follow the installation instructions for your OS

## Start MongoDB Server

### On Windows:
```bash
# Create a data directory for MongoDB
mkdir data

# Start MongoDB server
mongod --dbpath="./data"
```

### On macOS/Linux:
```bash
# Create a data directory for MongoDB
mkdir -p data/db

# Start MongoDB server
mongod --dbpath=data/db
```

## Verify MongoDB is Running

```bash
# Check if MongoDB service is running
# Windows (PowerShell):
Get-Service MongoDB

# macOS/Linux:
ps -ef | grep mongod
```

## Connect to MongoDB

You can connect to MongoDB using the MongoDB Compass GUI or the mongo shell:

```bash
# Using mongo shell
mongo
```

## Troubleshooting

1. **Port 27017 is already in use:**
   ```bash
   # Find and kill the process using port 27017
   # Windows:
   netstat -ano | findstr :27017
   taskkill /PID <PID> /F

   # macOS/Linux:
   lsof -ti:27017 | xargs kill -9
   ```

2. **MongoDB service won't start:**
   - Check that you have the correct permissions on the data directory
   - Verify the MongoDB installation path is correct

3. **Connection timeout:**
   - Ensure MongoDB server is running
   - Check the connection string in your application
