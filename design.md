# AI Interview Prep App - Design

## 1. System Architecture
The app is designed using a **modular cloud-based architecture**:

### **Components**
1. **User App**
   - Web/Mobile interface
   - Allows login, upload CV/resume, and take mock interviews

2. **Authentication**
   - **AWS Cognito** for secure user login

3. **Backend**
   - Node.js / Express server
   - Handles API requests, manages session, connects to DB and AI modules

4. **Database & Storage**
   - **DynamoDB**: Stores user profiles, questions, performance data
   - **S3 Storage**: Stores uploaded CVs, video responses, AI model data

5. **AI & CV Modules**
   - **SageMaker AI / Python**: CV/Resume parsing, question generation, performance evaluation
   - **OpenCV / Rekognition CV**: Eye contact, facial expression, posture analysis

6. **Dashboard**
   - **QuickSight / Web UI**: Displays user progress, improvement graph, and feedback

---

## 2. Process Flow
1. User logs in → authenticated via AWS Cognito
2. Uploads CV & Resume → AI parses and updates profile
3. Chooses type of mock interview → Technical, HR, Role-specific, or Full
4. Takes mock interview → Real-time video analyzed
5. Feedback & Performance analysis generated → shown on Dashboard
6. Suggested exercises available → User can retake interview

---

## 3. Data Flow Diagram
