# AI Interview Prep App - Requirements

## 1. Overview
The AI Interview Prep App helps users prepare for job interviews by providing **mock interviews**, **AI-generated feedback**, and **behavioral analysis** using real-time video. The app targets students and professionals who want to improve both **technical and HR interview skills**.

---

## 2. Functional Requirements
1. **User Authentication**
   - Signup/Login via **AWS Cognito**
   - Secure access to personal data and CVs

2. **CV & Resume Upload**
   - Users can upload **CV and resume** in PDF format
   - AI system extracts **skills, education, experience, and projects**

3. **User Profile Summary**
   - Displays **skills**, **education**, **experience**
   - AI-based **strengths and weaknesses analysis**

4. **Interview Types**
   - Technical Interview (Coding, DS/Algo, System Design)
   - HR/Behavioral Interview (Common HR + STAR method)
   - Role-specific Interview (AI/ML, Web Dev, Data Science)
   - Full Mock Interview (Combines all)

5. **Real-Time Video Analysis**
   - Eye contact detection (OpenCV)
   - Facial expression detection
   - Optional: posture hints

6. **Question Presentation**
   - Shows **one question at a time**
   - User can answer via **voice or text**
   - Capture coding answers for technical rounds

7. **Performance Feedback**
   - Technical correctness
   - Behavioral evaluation
   - Eye contact and expression score
   - Suggested improvements & exercises

8. **Dashboard**
   - Past mock interview history
   - Improvement graph (weekly/monthly)
   - Skills improvement suggestions

---

## 3. Non-Functional Requirements
1. **Platform:** Web application (MERN stack)
2. **Backend:** Node.js/Express + Python AI modules
3. **Database:** DynamoDB (AWS free tier)
4. **Storage:** AWS S3 for CVs/videos
5. **AI Module:** Python + OpenCV + optional SageMaker
6. **Security:** User authentication with AWS Cognito
7. **Performance:** Must support at least **5 concurrent users** during demo
8. **Usability:** Simple UI for easy navigation and mock interview simulation

---

## 4. Optional/Future Features
- Notifications for new mock interviews
- Integration with GitHub to fetch projects
- Multi-language support for questions
- Real-time posture analysis for professional behavior
