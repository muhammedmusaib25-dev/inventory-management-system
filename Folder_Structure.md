Inventory-Management-System/
│
├── backend/
│
│   ├── src/
│   │
│   │── main/
│   │   │
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── ims/
│   │   │
│   │   │           ├── config/
│   │   │           │
│   │   │           ├── common/
│   │   │           │   ├── constants/
│   │   │           │   ├── enums/
│   │   │           │   ├── exception/
│   │   │           │   ├── response/
│   │   │           │   ├── utility/
│   │   │           │   └── validation/
│   │   │           │
│   │   │           ├── security/
│   │   │           │
│   │   │           ├── product/
│   │   │           │   ├── controller/
│   │   │           │   ├── service/
│   │   │           │   │      ├── impl/
│   │   │           │   │      └── interface/
│   │   │           │   ├── repository/
│   │   │           │   ├── entity/
│   │   │           │   ├── dto/
│   │   │           │   ├── mapper/
│   │   │           │   ├── specification/
│   │   │           │   └── validator/
│   │   │           │
│   │   │           ├── category/
│   │   │           │   ├── controller/
│   │   │           │   ├── service/
│   │   │           │   ├── repository/
│   │   │           │   ├── entity/
│   │   │           │   ├── dto/
│   │   │           │   └── mapper/
│   │   │           │
│   │   │           ├── inventory/
│   │   │           │
│   │   │           ├── supplier/
│   │   │           │
│   │   │           ├── purchase/
│   │   │           │
│   │   │           ├── customer/
│   │   │           │
│   │   │           ├── order/
│   │   │           │
│   │   │           ├── dashboard/
│   │   │           │
│   │   │           ├── notification/
│   │   │           │
│   │   │           ├── report/
│   │   │           │
│   │   │           ├── audit/
│   │   │           │
│   │   │           └── IMSApplication.java
│   │
│   │
│   │── resources/
│   │   │
│   │   ├── application.properties
│   │   ├── application-dev.properties
│   │   ├── application-prod.properties
│   │   ├── static/
│   │   ├── templates/
│   │   └── db/
│   │       └── migration/
│   │
│   │── test/
│
│   ├── pom.xml
│   └── README.md
│
│
├── frontend/
│
│   ├── public/
│   │
│   ├── src/
│   │
│   │   ├── app/
│   │   │     ├── store.js
│   │   │     └── rootReducer.js
│   │   │
│   │   ├── api/
│   │   │     ├── axiosConfig.js
│   │   │     └── endpoints.js
│   │   │
│   │   ├── assets/
│   │   │     ├── images/
│   │   │     ├── icons/
│   │   │     └── styles/
│   │   │
│   │   ├── layouts/
│   │   │     ├── AdminLayout/
│   │   │     ├── AuthLayout/
│   │   │     └── PublicLayout/
│   │   │
│   │   ├── routes/
│   │   │
│   │   ├── shared/
│   │   │
│   │   │     ├── components/
│   │   │     ├── hooks/
│   │   │     ├── utils/
│   │   │     ├── constants/
│   │   │     └── services/
│   │   │
│   │   ├── modules/
│   │   │
│   │   │     ├── authentication/
│   │   │     │
│   │   │     │     ├── api/
│   │   │     │     ├── components/
│   │   │     │     ├── pages/
│   │   │     │     ├── redux/
│   │   │     │     └── validation/
│   │   │     │
│   │   │     ├── dashboard/
│   │   │     │
│   │   │     ├── product/
│   │   │     │     ├── api/
│   │   │     │     ├── components/
│   │   │     │     ├── pages/
│   │   │     │     ├── redux/
│   │   │     │     ├── hooks/
│   │   │     │     └── validation/
│   │   │     │
│   │   │     ├── category/
│   │   │     │
│   │   │     ├── inventory/
│   │   │     │
│   │   │     ├── supplier/
│   │   │     │
│   │   │     ├── purchase/
│   │   │     │
│   │   │     ├── customer/
│   │   │     │
│   │   │     ├── order/
│   │   │     │
│   │   │     ├── report/
│   │   │     │
│   │   │     └── settings/
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── README.md
│
│
├── docs/
│
│   ├── 01-Project-Overview.md
│   ├── 02-Architecture.md
│   ├── 03-API-Documentation.md
│   └── 04-Prompt-Context.md
│
│
├── project-management/
│
│   ├── IMS-Project-Tracker.xlsx
│   ├── CHANGELOG.md
│   └── ROADMAP.md
│
│
├── .gitignore
├── README.md
├── LICENSE
└── docker-compose.yml