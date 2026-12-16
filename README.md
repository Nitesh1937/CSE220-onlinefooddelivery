# CSE220-onlinefooddelivery — Online Food Delivery System (OFDS)

**Course:** CSE 220 – Principles of Software Engineering (Lesson 8 Final Project)  
**University:** International American University (IAU)  
**Instructor:** Professor Gaman Aryal  
**Methodology:** Agile Scrum (2 Two-Week Sprints | Working-Day Capacity | V-1.0 & V-1.1 Baselines)

---

## 1. Team Roles, Branches & Individual Git Contributions

| Team Member | Scrum & Engineering Role | GitHub Branch | Primary Artifacts Authored & Merged via PR |
| :--- | :--- | :--- | :--- |
| **Pujan Gurung** | Developer & Scrum Master | `pujan_gurung` | Trello SP-1 & SP-2 boards, Working-Day Gantt schedule, `US-01/04/05/08/10` (19 pts), `D-UC-01`, `D-SQ-01`, `D-SQ-02`, Release & Security Maintenance (`MNT-03`). |
| **Nitesh** | Developer & Product Owner | `nitesh` | Product Backlog (`EP-01..03`, `US-01..10`), `DOC-01-FR` (`V-1.0` & `V-1.1`), `DOC-02-NFR`, `US-02/03/06/07/09` (20 pts), `D-CL-01` (`V-1.0` & `V-1.1`), `D-UC-02`, `D-ACT-01`, `D-ACT-02`. |
| **Joshen** | QA Lead & Tester | `joshen` | `DOC-04-TC` (`V-1.0` & `V-1.1` — 24 White-Box & Black-Box test cases across Unit, Integration, System, UAT), `BUG-01` & `BUG-02` defect verification, `DOC-05-VC` Master Version Control Log. |

---

## 2. Repository Folder Structure

```text
CSE220-onlinefooddelivery/
├── requirements/
│   ├── V-1.0/
│   │   ├── DOC-01-FR_Functional_Requirements_V-1.0.docx
│   │   ├── DOC-02-NFR_Non_Functional_Requirements_V-1.0.docx
│   │   └── Stakeholder_Analysis_and_Gathering.docx
│   └── V-1.1/
│       ├── DOC-01-FR_Functional_Requirements_V-1.1.docx
│       └── DOC-02-NFR_Non_Functional_Requirements_V-1.0.docx
├── design/
│   ├── V-1.0/
│   │   ├── use-case-diagram-D-UC-01.drawio & .png
│   │   ├── class-diagram-D-CL-01-V1.0.drawio & .png
│   │   ├── sequence-diagram-D-SQ-01.drawio & .png
│   │   ├── activity-diagram-D-ACT-01.drawio & .png
│   │   └── DOC-03-DSGN_UML_Design_Specification_V-1.0.docx
│   └── V-1.1/
│       ├── OFDS_All_UML_Models.drawio
│       ├── use-case-diagram-D-UC-01 / D-UC-02 (.drawio & .png)
│       ├── class-diagram-D-CL-01-V1.1 (.drawio & .png)
│       ├── sequence-diagram-D-SQ-01 / D-SQ-02 (.drawio & .png)
│       ├── activity-diagram-D-ACT-01 / D-ACT-02 (.drawio & .png)
│       └── DOC-03-DSGN_UML_Design_Specification_V-1.1.docx
├── testing/
│   ├── V-1.0/
│   │   └── test-cases-DOC-04-TC-V1.0.xlsx
│   └── V-1.1/
│       └── test-cases-DOC-04-TC-V1.1.xlsx
├── project-management/
│   ├── OFDS_Agile_Project_Workbook.xlsx
│   ├── product-backlog.xlsx
│   ├── DOC-05-VC_Version_Control_Document.docx
│   ├── gantt-chart.png
│   ├── sprint1-trello-screenshots/
│   └── sprint2-trello-screenshots/
└── README.md
```

---

## 3. How to Push This Repository with All Member Branches to GitHub

1. Create a new empty repository on GitHub named **`CSE220-onlinefooddelivery`** (do not check "Add a README").
2. Open a terminal inside `p:\Automated\CSE220-onlinefooddelivery` and run:

```bash
git remote add origin https://github.com/<your-username>/CSE220-onlinefooddelivery.git
git push -u origin main
git push origin pujan_gurung nitesh joshen
```
