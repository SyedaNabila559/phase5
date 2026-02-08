# 📝 The Evolution of Todo — Phase V

A **production-grade, cloud-native Todo application** built with modern full-stack technologies.  
Phase V focuses on **advanced task management**, **event-driven architecture**, and **cloud deployment** using **Dapr, Kafka (Redpanda), and Oracle OKE**.

---

## 🚀 Features

### ✅ Priority Management
- Three priority levels: **High, Medium, Low**
- Color-coded priority badges
- Filter and sort tasks by priority

---

### 🏷️ Tag Management
- Multiple tags per task
- Interactive tag chips
- Tag-based filtering
- On-the-fly tag creation

---

### 🔍 Advanced Search & Filtering
- Full-text search (title & description)
- Combined filters (status, priority, tags)
- Optimized queries for fast performance

---

### 📅 Due Date Management
- Due date assignment (`YYYY-MM-DD`)
- Overdue task indicators (red & bold)
- Date-based sorting
- Proper date validation

---

### 🔁 Recurring Tasks
- Daily, Weekly, Monthly recurrence
- Automatic task regeneration on completion
- Preserves task properties (priority, tags, description)
- Intelligent next due-date calculation

---

### 🔃 Advanced Sorting
- Sort by:
  - Due date
  - Priority
  - Title
  - Creation date
- Ascending / descending toggle
- Works seamlessly with filters & search

---

## 🔌 API Endpoints

### `GET /api/tasks/`
**Query Parameters**
- `status` → all | pending | completed
- `filter_priority` → High | Medium | Low
- `filter_tag` → tag name
- `search` → keyword search
- `sort` →  
  `due_date_asc`, `due_date_desc`  
  `priority_asc`, `priority_desc`  
  `title_asc`, `title_desc`  
  `created_at_asc`, `created_at_desc`

---

### `POST /api/tasks/`
```json
{
  "title": "Task title",
  "description": "Task description",
  "priority": "High",
  "tags": ["work", "urgent"],
  "due_date": "2026-12-31",
  "recurrence": "weekly"
}

PATCH /api/tasks/{id}/complete

Marks task as completed

Automatically handles recurring task creation

🎨 Frontend Components
TodoCard

Priority badges

Interactive tag chips

Overdue indicators

Clean due-date formatting

Task Form

Priority dropdown

Multi-tag selector

Date picker

Recurrence selector

Filters & Sorting

Debounced search input

Status, priority & tag filters

Multi-option sorting

Clear-filters functionality

⚙️ Environment Variables
Backend (.env)
COHERE_API_KEY=your_cohere_key
BETTER_AUTH_SECRET=your_auth_secret
DATABASE_URL=postgresql_connection_string

Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:8000


⚠️ Never commit .env files. Ensure they are added to .gitignore.

🧪 Development
Install Dependencies
npm install

Run Backend
cd backend
uvicorn main:app --reload

Run Frontend
cd frontend
npm run dev

🧪 Testing

Unit tests for business logic

Integration tests for API endpoints

End-to-end user workflow tests

Performance testing for search & filters

🏗️ Architecture
Layer	Technology
Frontend	Next.js 16+, TypeScript, Tailwind CSS

## ☁️ Cloud Deployment (Short & Clean)

The application is designed for cloud-native deployment using modern DevOps practices.

Platform: Oracle Cloud OKE (Kubernetes)

Architecture: Microservices with Dapr sidecars

Event Streaming: Kafka (Redpanda)

State Management: PostgreSQL via Dapr

CI/CD: GitHub Actions for automated builds & deployments

Monitoring: Prometheus & Grafana

This setup enables scalability, resilience, and event-driven communication in a production environment.
Backend	FastAPI, Python 3.11+, SQLModel
Database	PostgreSQL (JSONB for tags)
API Style	RESTful JS
