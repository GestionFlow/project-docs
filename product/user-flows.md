# User Flows

## 1. Purpose

This document defines the primary user flows of the system to:

- Guide feature development  
- Ensure consistent user experience  
- Support test case creation  
- Reduce ambiguity in requirements  

Each flow represents a sequence of steps a user follows to accomplish a specific goal.

---

## 2. User Roles

- Head / Organizer  
- Lead  
- Volunteer  

Permissions vary based on role.

---

## 3. Authentication Flow (All Users)

### Goal
Allow users to securely access the platform.

### Flow
1. Open application  
2. Select Login or Sign Up  
3. Enter credentials  
4. System validates credentials  
5. JWT token issued  
6. Redirect to dashboard  

### Alternate Flow
- Invalid credentials → Show error  
- Forgot password → Reset flow  

---

## 4. Onboarding Flow (First-Time Login)

### Goal
Prepare user for system usage.

### Flow
1. Complete profile (name, department)  
2. Select role (if allowed)  
3. Grant permissions (location, notifications)  
4. Finish onboarding  
5. Redirect to dashboard  

---

## 5. Volunteer Task Execution Flow

### Goal
Complete assigned tasks.

### Flow
1. Open dashboard  
2. View assigned tasks  
3. Open task  
4. Read details  
5. Change status → In Progress  
6. Add comment/update  
7. Change status → Done  

### Post-Condition
- Task appears in "Completed" list  
- Lead can verify task  

---

## 6. Lead Task Management Flow

### Goal
Manage department work.

### Flow
1. Open department board  
2. Create task  
3. Enter metadata (priority, complexity, deadline)  
4. Assign volunteer  
5. Monitor progress  
6. Verify completed task  

---

## 7. Head / Organizer Oversight Flow

### Goal
Oversee entire event.

### Flow
1. Open global dashboard  
2. View department summaries  
3. Create or assign tasks  
4. Reassign tasks if needed  
5. Review analytics  

---

## 8. Task Creation Flow

### Flow
1. Click "Create Task"  
2. Enter title & description  
3. Select department  
4. Set priority & complexity  
5. Set start & end date  
6. Assign user  
7. Save  

---

## 9. Subtask Flow

### Flow
1. Open parent task  
2. Add subtask  
3. Assign subtask  
4. Track subtask status  

---

## 10. Comment & Mention Flow

### Flow
1. Open task  
2. Add comment  
3. Mention user (@username)  
4. User receives notification  

---

## 11. Search & Filter Flow

### Flow
1. Enter search term  
2. Apply filters  
3. View results  
4. Open selected item  

---

## 12. Profile & Analytics Flow

### Flow
1. Open profile  
2. View completed tasks  
3. View weekly stats  
4. View complexity distribution  

---

## 13. Location-Based Assignment Flow

### Flow
1. Volunteer app sends location  
2. Lead opens map view  
3. Sees nearby volunteers  
4. Selects volunteer  
5. Assigns task  

---

## 14. Voice-Based Task Creation Flow

### Flow
1. Tap microphone  
2. Speak command  
3. Speech converted to text  
4. NLP extracts task fields  
5. Task created  

---

## 15. Notification Flow

### Flow
1. Event occurs (task assigned, comment added)  
2. Notification service triggered  
3. User receives push/email  

---

## 16. Error Handling Flow

### Flow
1. Error occurs  
2. Display user-friendly message  
3. Log error  
4. Allow retry  

---

## 17. Logout Flow

### Flow
1. Click Logout  
2. Token invalidated  
3. Redirect to login  

---
