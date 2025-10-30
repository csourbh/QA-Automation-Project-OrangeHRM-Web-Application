# 🧪 QA Automation Project — OrangeHRM Web Application  

### 🚀 End-to-End Functional and Automation Testing using Selenium | TestNG | Maven | Java | Jenkins  

This project demonstrates a **complete automation testing framework** for the **OrangeHRM Demo Application**, covering **Login**, **PIM Module**, and **My Info functionalities** using the **Page Object Model (POM)** and **Data-Driven Testing (DDT)** approach.  

---

## 🎯 **Project Objective**

To design and execute a robust, maintainable, and scalable automation framework for validating key HRM functionalities using the latest testing tools and techniques.  

The automation ensures:
- Reliable **functional coverage**  
- **Reusable** and **readable** test scripts  
- **Cross-browser** and **data-driven** support  
- Continuous integration via **Jenkins**

---

## 🧩 **Key Modules Automated**

### 🔹 **Login Module**
- Valid login and invalid credential validation  
- Field validations and error message checks  
- Session management and logout functionality  

### 🔹 **PIM (Employee Management)**
- Add new employee record  
- Update employee details (ID, contact, job info)  
- Search and validation using dynamic data sets  

### 🔹 **My Info Module**
- Update personal details (gender, blood type, DOB)  
- Manage contact details, address, and email  
- Upload and validate profile documents  

---

## 🧰 **Technology Stack**

| Category | Tools & Frameworks |
|-----------|--------------------|
| **Programming Language** | Java |
| **Automation Framework** | Selenium WebDriver |
| **Test Framework** | TestNG |
| **Build Tool** | Maven |
| **Design Pattern** | Page Object Model (POM) |
| **Test Data Source** | Excel (Apache POI) |
| **Reporting** | Extent Reports / Allure |
| **Version Control** | Git, GitHub |
| **CI/CD** | Jenkins |
| **Browsers Tested** | Chrome, Edge, Firefox |

---

## ⚙️ **Framework Highlights**

✅ Modular **Page Object Model (POM)** design  
✅ **Data-Driven Testing** using Excel input  
✅ Parallel test execution with **TestNG.xml**  
✅ **Cross-browser testing** via WebDriverManager  
✅ **Extent/Allure reports** with screenshots on failure  
✅ **Reusable utility classes** for waits, configuration, and assertions  
✅ **Continuous Integration ready** with Jenkins integration  

---

## 📂 **Project Structure**

QA_SDET_Portfolio/
│
├── src/
│   ├── main/java/
│   │   ├── base/              # Base test setup & WebDriver initialization
│   │   ├── pages/             # Page classes for OrangeHRM modules
│   │   ├── utils/             # Helper & data utility classes
│   │   └── config/            # Configurations & property files
│   │
│   ├── test/java/
│   │   └── tests/             # TestNG test cases
│   │
│   └── data/                  # Test data (Excel, JSON)
│
├── testng.xml                 # Test suite configuration
├── pom.xml                    # Maven dependencies & plugins
├── extent-config.xml          # Extent Report configuration
├── README.md                  # Project documentation
└── reports/                   # Test execution reports
