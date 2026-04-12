# SMART HEALTH FACILITY MANAGEMENT SYSTEM
## DESIGN REQUIREMENTS DOCUMENT (DRD) v0.0 – Final Prototype Specification

**Document Status:** Final  
**Target Tools:** Figma (Desktop & Mobile)  
**Prepared by Victoire Ushindi:**  


---

## 1. INTRODUCTION

### 1.1 Purpose
This document is the **single source of truth** for the UI/UX design team. It provides complete design requirements, wireframe blueprints, interaction logic, and system behavior specifications. The goal is to create a consistent, user‑friendly, and functional interface that directly addresses the problems identified in the project presentation.

### 1.2 System Overview
The Smart Health Facility Management System is a centralized web‑based platform designed to:
- Reduce patient waiting time by 30–40%
- Improve equipment and room utilization
- Provide real‑time operatio\nal dashboards
- Enhance coordination among hospital staff

---

## 2. DESIGN OBJECTIVES

The design must:
- Be simple and intuitive for all user roles
- Support real‑time updates across all screens
- Be fully responsive (desktop‑first for staff, mobile‑first for patients)
- Ensure accessibility (WCAG AA) and usability
- Reflect a professional, trustworthy healthcare environment

---

## 3. DESIGN SYSTEM & FOUNDATIONS

### 3.1 Color Palette (Futuristic Healthcare)
| Role          | Color Name  | Hex Code | Usage |
|---------------|-------------|----------|-------|
| Primary       | Deep Indigo | `#1A2B4C` | Headers, primary buttons, sidebar |
| Secondary CTA | Soft Teal   | `#00A896` | “Call Next”, “Check‑In”, positive actions |
| Alert/Urgent  | Coral Red   | `#F25F5C` | Delays, critical alerts, emergency |
| Neutral BG    | Light Gray  | `#F4F7F9` | Main content background |
| Status – Available | Mint Green | `#70E000` | Free rooms, on‑time appointments |
| Status – Busy | Amber       | `#FFD166` | Occupied, in use |
| Status – Waiting | Slate Blue | `#6C757D` | Queue waiting, pending |

### 3.2 Typography & Iconography
- **Font:** Inter (sans‑serif) – excellent readability for data tables.
- **Numeric Data:** Use **Tabular Lining** for aligned columns.
- **Icon Set:** Phosphor Icons or Font Awesome 6 (Duotone). Filled = active; Outline = inactive.

### 3.3 Spacing & Grid
- Desktop content width: max 1440px, centered.
- Sidebar width: 280px (fixed).
- Touch targets: minimum 44px × 44px.

---

## 4. USER ROLES & PERMISSIONS MATRIX

| Feature               | Receptionist | Doctor | Nurse | Admin | Patient |
|-----------------------|--------------|--------|-------|-------|---------|
| Login                 | ✅           | ✅     | ✅    | ✅    | ✅      |
| Add/Register Patient  | ✅           | ❌     | ❌    | ✅    | ❌      |
| Manage Queue          | ✅           | ❌     | ❌    | ❌    | ❌      |
| Call Next Patient     | ❌           | ✅     | ❌    | ❌    | ❌      |
| View Patient Records  | ✅ (limited) | ✅     | ✅    | ✅    | Limited |
| Edit Medical Notes    | ❌           | ✅     | ❌    | ❌    | ❌      |
| View Reports/Analytics| ❌           | ❌     | ❌    | ✅    | ❌      |
| View Own Queue Status | ❌           | ❌     | ❌    | ❌    | ✅      |

---

## 5. CORE SYSTEM FEATURES

1. **Authentication & Access Control** – Role‑based login, secure session handling.
2. **Patient Management** – Registration, search, visit history.
3. **Queue Management** – Real‑time ticket system, ETA calculation, “Call Next”.
4. **Appointment Scheduling** – Calendar view, reschedule/cancel.
5. **Real‑Time Dashboards** – Wait times, patient volume, resource utilization.
6. **Resource Management** – Room availability, equipment tracking.
7. **Notifications System** – In‑app, email/SMS for queue updates and delays.

---

## 6. DETAILED UI WIREFRAMES (SCREEN‑BY‑SCREEN LAYOUTS)

*All screens follow the **Global App Shell** (Sidebar + Header + Main Content).*

### 6.1 Login Screen
```
+--------------------------------------+
| System Logo                          |
|                                      |
| Smart Health Facility System         |
| [Staff] [Patient] [Admin] (Pills)    |
|                                      |
| Email / Username [______________]    |
| Password [______________]            |
|                                      |
| [ Login ]                            |
| Forgot Password?                     |
+--------------------------------------+
```
**Requirements:** Centered card, role selection before login, error messages inline.

### 6.2 Receptionist Dashboard (Check‑In + Queue)
```
+--------------------------------------------------------------------------------+
| Header                                                                         |
+----------------------+---------------------------------------------------------+
| Sidebar              | [Quick Check‑In]                                    |
|                      | Search Patient: [________] [Add to Queue]           |
|                      | Emergency Walk‑In [Bypass Queue]                    |
|                      |---------------------------------------------------------|
|                      | Live Queue Monitor                                  |
|                      | Ticket | Patient | Service | Wait | Status | Progress|
|                      | A‑12   | J.Doe  | GP     | 12m  | Waiting| ▰▰▰▱▱   |
|                      | A‑13   | M.Smith| Lab    | 25m  | Waiting| ▰▱▱▱▱   |
+----------------------+---------------------------------------------------------+
```

### 6.3 Doctor Dashboard
```
+--------------------------------------------------------------------------------+
| Header                                                                         |
+----------------------+---------------------------------------------------------+
| Sidebar              | My Roster (4 remaining)                             |
|                      | [Patient Name] | Wait Timer | Chief Complaint        |
|                      |                                                     |
|                      | [Large Teal Button: CALL NEXT PATIENT]              |
|                      |---------------------------------------------------------|
|                      | Active Patient Chart (Tabs: Vitals / History / Notes)|
|                      | BP: [] HR: [] Temp: [___]                           |
+----------------------+---------------------------------------------------------+
```

### 6.4 Admin Dashboard (Analytics & Reporting)
```
+--------------------------------------------------------------------------------+
| Header                                                                         |
+----------------------+---------------------------------------------------------+
| Sidebar              | KPI Cards                                           |
|                      | [Avg Wait 18m] [In Queue 24] [Utilization 82%]     |
|                      |---------------------------------------------------------|
|                      | Trend: Wait Time (Line Chart)                       |
|                      | Bottlenecks: Rooms (Bar Chart)                      |
|                      |---------------------------------------------------------|
|                      | Equipment Status Table                              |
|                      | Device | Status | Location                        |
|                      | Portable XR | In Use | Ward 3B                    |
+----------------------+---------------------------------------------------------+
```

### 6.5 Patient Mobile View (PWA)
+------------------------------+

[Facility Logo]
Your Queue Number
A-14	(64px Bold)
Estimated Wait: ~25 min
[Progress Ring: 60%]
------------------------------
[My Appointments]
[Notifications]
+------------------------------+
text

### 6.6 Resource Management Screen (Rooms & Equipment)
- Grid of room cards with status color dot and current occupant.
- Equipment list with “Request Transfer” action.

---

## 7. COMPONENT LIBRARY REQUIREMENTS

| Component        | States Required                                   | Design Note |
|------------------|---------------------------------------------------|-------------|
| **Data Table Row** | Default, Hover, Selected, Skeleton Loading        | Include 3‑dot menu for actions |
| **Status Badge**   | Available, Waiting, In Service, Completed, Urgent | Pill shape (`border-radius: 24px`) |
| **Modal Overlay**  | Alert, Confirmation, Quick Edit                   | Background blur to retain context |
| **KPI Card**       | Positive trend (▲), Negative trend (▼)            | Clickable to drill down |
| **Toast Notification** | Success, Error, Info                           | Auto‑dismiss after 4s, top‑right |

---

## 8. INTERACTION & MICRO‑ANIMATIONS

1. **Queue Update:** New patient row slides in from right with `ease‑out` bounce.
2. **Call Next Patient:** Patient name flashes once and transitions to “In Service” section.
3. **Loading States:** Use **Skeleton Screens** instead of spinners.
4. **Real‑Time Clock:** Simulated in prototype, updates every minute.

---

## 9. USER FLOWS (END‑TO‑END JOURNEYS)

### 9.1 Receptionist Flow
1. Login → Reception Dashboard  
2. Search/Scan Patient → Add to Queue  
3. System assigns Ticket # and ETA  
4. Queue list updates in real‑time → Patient receives notification  

### 9.2 Doctor Flow
1. Login → Doctor Dashboard → View “My Roster”  
2. Click **“Call Next Patient”** → Status changes to “In Service”  
3. Open Patient Chart → Enter vitals/notes → Mark Complete  
4. Next patient automatically promoted  

### 9.3 Admin Flow
1. Login → Admin Dashboard  
2. Review KPI trends → Identify bottleneck (e.g., Room 3 wait spike)  
3. Reallocate staff/room via Resource Management  

---

## 10. DATA DEFINITIONS (UI‑LEVEL MODELS)

| Entity      | Fields                                                                 |
|-------------|------------------------------------------------------------------------|
| **Patient** | ID, Full Name, Age, Phone, Visit History, Queue Number, Status         |
| **Queue Item** | Ticket #, Patient ID, Service Type, Status, ETA, Assigned Doctor    |
| **Room**    | Room ID, Status (Available/Occupied/Cleaning), Assigned Doctor/Patient |
| **Appointment** | Patient ID, Doctor, Date/Time, Service, Status                      |

---

## 11. NON‑FUNCTIONAL REQUIREMENTS

### 11.1 Performance
- Page load < 3 seconds.
- Real‑time updates via WebSocket simulation (Figma prototype: use timed transitions).

### 11.2 Security UX
- Auto‑logout after 10 minutes of inactivity with warning modal.
- Role‑based UI visibility (e.g., Admin charts hidden from Receptionist).

### 11.3 Reliability & Offline Mode
- Persistent yellow banner: “Network Unstable – Queue updates paused.”
- Allow local check‑in with sync when connection restored.

### 11.4 Accessibility (WCAG 2.1 AA)
- Minimum contrast ratio 4.5:1.
- All interactive elements have visible focus states.
- Screen‑reader labels (ARIA) included in design annotations.

---

## 12. ERROR HANDLING & EMPTY STATES

| Scenario                | Design Solution |
|-------------------------|-----------------|
| Empty Queue             | Illustration + “All caught up! No patients waiting.” + Ghost button “+ Add Walk‑In” |
| Form Validation Error   | Red border + error message below field |
| 401 Unauthorized        | “You do not have permission to view this page.” Redirect to Login |
| No Internet             | Sticky yellow banner with warning icon |

---

## 13. PROTOTYPE DELIVERABLES CHECKLIST

The design team must deliver a **Figma file** containing:

- [ ] **Auto‑Layout:** All components use Figma Auto‑Layout for responsive resizing.
- [ ] **Variables:** Colors and text styles connected to Figma Variables.
- [ ] **Frames (1920x1080 Desktop / 390x844 Mobile):**
    1. Login (Desktop)
    2. Reception – Queue Full View
    3. Doctor – Roster + Chart Open
    4. Admin – Utilization Dashboard
    5. Nurse – Workflow Board
    6. Patient – Mobile Home
    7. Components (Master Library)
- [ ] **Interactive Prototype Flows:**
    - Receptionist checks in new patient → queue updates.
    - Doctor calls next patient → chart opens.
    - Admin filters report by “Week”.
- [ ] **Accessibility Check:** Contrast ratios annotated.
- [ ] **Asset Export:** All icons as SVG.

---

## 14. CONCLUSION

This Design Requirements Document integrates all findings from the feasibility study and stakeholder analysis. It provides a complete, actionable blueprint for the UI/UX design team to create a **high‑fidelity, interactive prototype** ready for development handoff. Following this specification will ensure the Smart Health Facility Management System meets its objectives of reducing wait times, improving resource visibility, and delivering a seamless user experience for both staff and patients.

**Status: READY FOR PROTOTYPING**