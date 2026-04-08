# 🎫 Tickets Application - Testing Guide

## Problem: 401 Unauthorized Error
Your API was requiring JWT authentication from Keycloak, preventing testing without valid tokens.

## ✅ Solution Implemented

### 1. Modified Security Configuration
**File**: `src/main/java/com/kheng/tickets/configs/SecurityConfig.java`

- Added public access to `/auth/ping` and `/auth/health` endpoints
- Added public access to `/api/v1/events/**` endpoints for testing
- JWT still validates for other endpoints (configurable)

### 2. Created Health Check Controller
**File**: `src/main/java/com/kheng/tickets/controllers/HealthController.java`

Two new endpoints:
- `GET /auth/ping` - Returns `{"status": "ok", "message": "Service is running"}`
- `GET /auth/health` - Returns health status with timestamp

### 3. Updated Event Controller
**File**: `src/main/java/com/kheng/tickets/controllers/EventController.java`

- Made JWT optional in createEvent
- Uses test user ID `550e8400-e29b-41d4-a716-446655440001` when no JWT provided
- Allows testing without Keycloak running

## 🚀 How to Run

### Step 1: Start Docker Containers
```powershell
cd D:\YT\tickets
docker-compose up -d
```

Wait 20-30 seconds for PostgreSQL and Keycloak to start.

### Step 2: Rebuild Application
```powershell
mvn clean package -DskipTests
```

### Step 3: Run Application
```powershell
mvn spring-boot:run
```

Or run from IDE (press Shift+F10 in IntelliJ)

### Step 4: Test API
Open `test-requests.http` in IntelliJ and click the ▶️ button next to each request.

## 📝 Test Endpoints

### 1. Health Check (No Auth Required)
```
GET http://localhost:8080/auth/ping
```
Response:
```json
{
  "status": "ok",
  "message": "Service is running",
  "timestamp": "1712898812345"
}
```

### 2. Create Event (No Auth Required)
```
POST http://localhost:8080/api/v1/events
Content-Type: application/json

{
  "name": "Summer Music Festival 2025",
  "start": "2025-07-15T18:00:00",
  "end": "2025-07-15T23:00:00",
  "venue": "Central Park, New York",
  "salesStart": "2025-06-01T00:00:00",
  "salesEnd": "2025-07-14T23:59:59",
  "status": "DRAFT",
  "ticketTypes": [
    {
      "name": "General Admission",
      "price": 50.00,
      "description": "General admission to the festival",
      "totalAvailable": 1000
    }
  ]
}
```

### 3. Get All Events
```
GET http://localhost:8080/api/v1/events
```

### 4. Get Event by ID
```
GET http://localhost:8080/api/v1/events/{eventId}
```

### 5. Update Event
```
PATCH http://localhost:8080/api/v1/events/{eventId}
Content-Type: application/json

{
  "status": "PUBLISHED"
}
```

### 6. Delete Event
```
DELETE http://localhost:8080/api/v1/events/{eventId}
```

## 🗄️ Load Dummy Data (Optional)

Connect to PostgreSQL and load sample data:

```powershell
psql -U postgres -h localhost -p 5433 -d postgres -f dummy-data.sql
```

Or use Adminer at http://localhost:8888

**Credentials**:
- Server: `db`
- Username: `postgres`
- Password: `123456`
- Database: `postgres`

## 🔧 Docker Compose Services

Running at `docker-compose up -d`:
- **PostgreSQL**: http://localhost:5433
- **Adminer** (Database UI): http://localhost:8888
- **Keycloak** (Auth Server): http://localhost:9090
- **Spring Boot App**: http://localhost:8080

## 📊 Database Schema

The application auto-creates tables with Hibernate (ddl-auto: update)

Main tables:
- `users` - User accounts
- `events` - Events
- `ticket_types` - Ticket types for events
- `tickets` - Individual tickets
- `user_attending_events` - Many-to-many relationships
- `user_staffing_events` - Many-to-many relationships

## ⚙️ Configuration Files

- `application.yaml` - Spring Boot configuration
- `docker-compose.yml` - Docker services
- `pom.xml` - Maven dependencies
- `test-requests.http` - HTTP test requests (IntelliJ)
- `dummy-data.sql` - Sample test data

## 🔒 Security Note

For **production**, remove `.permitAll()` from these endpoints and properly configure JWT validation with Keycloak.

Current test setup allows anyone to create events. Production should:
1. Require valid JWT from Keycloak
2. Use real user IDs from JWT token
3. Implement proper role-based access control

## Troubleshooting

**Error: Connection refused on port 5433**
- PostgreSQL not running: `docker-compose up -d`
- Wait 30 seconds for container to start

**Error: 401 Unauthorized**
- Not using latest code: `mvn clean package -DskipTests`
- App not restarted: Restart Spring Boot

**Error: Keycloak not available**
- Only needed for JWT authentication (tests don't require it now)
- Optional: `docker-compose up -d keycloak` if you want auth testing

---

Happy testing! 🎉

