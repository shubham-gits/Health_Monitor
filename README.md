# Health Monitoring App

Health Monitoring App is a cross-platform web and mobile application that allows users to record vital health metrics, monitor health trends, receive alerts, and share health reports with healthcare providers.

> **Disclaimer:** This application is intended for personal health tracking and educational purposes. It is not a replacement for professional medical advice, diagnosis, or emergency treatment.

## Features

* User registration and login
* Personal health profile
* Record daily health metrics
* Interactive health dashboard
* Daily, weekly, and monthly health trends
* Custom health alerts
* Medication and health-check reminders
* Downloadable health reports
* Secure report sharing
* Responsive web and mobile interface
* Dark mode support

## Health Metrics

Users can record and monitor:

* Heart rate
* Blood pressure
* Blood oxygen level (SpO₂)
* Body temperature
* Blood glucose
* Body weight
* Body Mass Index (BMI)
* Sleep duration
* Daily water intake
* Daily steps

## User Roles

### Patient

* Create and manage a health profile
* Record health measurements
* View health trends
* Configure health alerts
* Set medication reminders
* Generate and share reports

### Healthcare Provider

* View reports shared by patients
* Monitor historical health trends
* Add observations and recommendations
* Identify abnormal readings

### Administrator

* Manage users and healthcare providers
* Verify healthcare provider accounts
* Manage alert configurations
* Monitor application activity

## Application Workflow

1. The user creates an account and completes their health profile.
2. The user records daily health measurements.
3. The application displays the readings on the dashboard.
4. Charts are generated to show changes over time.
5. The application checks readings against configured health limits.
6. An alert is displayed when an unusual reading is detected.
7. The user can generate and share a health report with a healthcare provider.

## Suggested Technologies

| Component            | Technology                          |
| -------------------- | ----------------------------------- |
| Web application      | React.js                            |
| Mobile application   | React Native                        |
| Programming language | JavaScript                          |
| UI styling           | CSS3 (Flexbox, Grid)                       |
| Version control      | Git and GitHub                      |
| Deployment           | Vercel                              |

## Installation

### Prerequisites

Install the following software:

* Node.js
* npm
* Git
* Expo Go application for mobile testing
* Visual Studio Code



### Install Dependencies

```bash
npm install
```



### Run the Web Application

```bash
npm run dev
```

### Run the Mobile Application

```bash
npx expo start
```

## Main Screens

### Login and Registration

Allows users to create an account and securely log in.

### Health Dashboard

Displays:

* Latest health readings
* Health summary
* Recent alerts
* Upcoming reminders
* Health trend charts

### Add Health Record

Allows users to enter a new health measurement with:

* Metric type
* Measurement value
* Unit
* Date and time
* Additional notes

### Health Trends

Displays daily, weekly, and monthly health data using charts and graphs.

### Alerts

Displays warnings when a recorded value crosses a configured health limit.

### Reminders

Allows users to create reminders for:

* Medicines
* Drinking water
* Exercise
* Sleep
* Health measurements
* Doctor appointments

### Reports

Allows users to generate health reports and download them in PDF format.

## Example Health Record



Create a production build using:

```bash
npm run build
```

> AI-generated insights should be clearly labelled and verified by qualified healthcare professionals.

## Development Roadmap

### Phase 1: Basic Application

* User authentication
* Health profile
* Manual health data entry
* Health dashboard
* Basic trend charts

### Phase 2: Alerts and Reports

* Health threshold alerts
* Medication reminders
* PDF report generation
* Report sharing
* Push notifications

### Phase 3: Advanced Features

* Wearable-device integration
* AI-based anomaly detection
* Healthcare provider dashboard
* Appointment scheduling
* Multilingual support

## Screenshots

Add your application screenshots here:


## Contributing

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature/feature-name
```

3. Commit your changes.

```bash
git commit -m "Add health trend chart"
```

4. Push the branch.

```bash
git push origin feature/feature-name
```

5. Open a pull request.

## License

This project is licensed under the MIT License.

## Author

**Shubham Yadav**

Developed as a portfolio project to demonstrate cross-platform application development, health-data visualization, user authentication, notification management, and privacy-focused design.
