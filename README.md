# 🐼 PANDA – Smart Paid Parking Finder

**PANDA** is a mobile application that helps drivers find paid parking using a ranking model based on **price**, **distance**, and **user preferences**.

The system is designed to support informed parking decisions by presenting options ordered according to what matters most to the user.

---

## Core Capabilities

- Search for paid parking near a selected location  
- Rank results using price–distance balance  
- Apply filters (EV charging, security, covered parking, accessibility, rating)  
- View parking details  
- Save and manage favorite parkings  
- Navigate to the selected parking location  

---

## Ranking Approach

Parking options are evaluated using a multi-criteria score that considers:

- Price per hour  
- Distance from the user’s location  
- Match with selected filters  

This allows different users to prioritize cost savings or walking distance according to their needs.

---

## System Architecture

PANDA follows a **client–server architecture**:

- **Mobile Client:** React Native application  
- **Backend API:** Handles search, ranking, filtering, favorites, and ratings  
- **Database:** Stores parking data, user data, and preferences  
- **External Services:** Map display and navigation integration  

Communication between components is performed over secure HTTP using JSON.

---

## Technology Stack

- React Native  
- RESTful API architecture  
- Relational database design  
- JSON over HTTPS  

---

## Project Status

PANDA is developed as an academic final project and is currently in active development.

---

## Team

Sergey Ovchinikov  
Asaf Yaffe
