# 🌾 Krishi Rates – Live Market Rates for Farmers

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Agriculture](https://img.shields.io/badge/Domain-Smart_Agriculture-green)

**Empowering Farmers with Real-Time Market Intelligence**

Krishi Rates is a smart agriculture platform designed to help farmers make informed selling decisions by providing agricultural market price information, mandi comparisons, and price trend analysis.

The platform aims to simplify access to market intelligence by bringing crop prices, market insights, and location-based recommendations together in one farmer-friendly interface.

## 📌 Key Features

- **Live Market Rates:** Access agricultural commodity prices from configured market data sources.
- **Commodity Search & Filtering:** Find relevant crops and compare available market prices.
- **Historical Trend Analysis:** Visualize price movements across available time periods.
- **Mandi Comparison:** Compare crop prices across different markets to identify potential selling opportunities.
- **Location-Based Recommendations:** Discover nearby mandis using supported location services.
- **Smart Price Alerts:** Configure price thresholds and receive notifications when supported integrations are enabled.
- **Interactive Dashboard:** View market information and agricultural price trends in an accessible interface.
- **Responsive UI:** Designed to support convenient access across desktop and mobile devices.

## 🏗️ System Architecture

```text
Farmer / User
      |
      v
Frontend Application
React + TypeScript + Tailwind CSS
      |
      v
Backend Services
Supabase Edge Functions
      |
      +----------------------+
      |                      |
      v                      v
Market Data APIs       Authentication
AGMARKNET / eNAM       Supabase Auth
      |                      |
      +-----------+----------+
                  |
                  v
          Supabase PostgreSQL
                  |
                  v
       Market Data & Analytics
                  |
                  v
      Dashboard / Price Insights
```

*Architecture overview: actual API integrations, authentication services, and data flows depend on the implemented project configuration.*

## 🛠️ Tech Stack

### Frontend
- [React.js](https://react.dev/) — Component-based user interface
- [TypeScript](https://www.typescriptlang.org/) — Type-safe application development
- [Tailwind CSS](https://tailwindcss.com/) — Responsive UI styling
- [Recharts](https://recharts.org/) / [Chart.js](https://www.chartjs.org/) — Interactive charts, depending on the library used

### Backend & Database
- [Supabase](https://supabase.com/) — Backend platform and managed services
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions) — Server-side functions, if configured
- [PostgreSQL](https://www.postgresql.org/) — Relational database
- [Supabase Auth](https://supabase.com/docs/guides/auth) — Authentication, if implemented

### APIs & Integrations
- [AGMARKNET](https://agmarknet.gov.in/) — Agricultural market information
- [eNAM](https://www.enam.gov.in/) — National Agriculture Market
- [OpenStreetMap](https://www.openstreetmap.org/) — Mapping and geographic data options
- [Twilio](https://www.twilio.com/) — Messaging integration, if configured

### Development Tools
- [Git](https://git-scm.com/) & [GitHub](https://github.com/) — Version control
- [Postman](https://www.postman.com/) — API testing
- [Visual Studio Code](https://code.visualstudio.com/) — Development environment
- [Vercel](https://vercel.com/) / [Netlify](https://www.netlify.com/) — Deployment options

## 📂 Core Modules

### 1. Market Rates Dashboard
- Display available agricultural commodity prices.
- Search and filter crops and market locations.
- Present relevant market information in a structured interface.

### 2. Market Comparison
- Compare available prices across multiple mandis.
- Identify markets offering comparatively higher prices.
- Support market selection using available location and pricing data.

### 3. Price Trend Analysis
- Visualize historical market prices.
- Analyze price movements over available periods.
- Present trends using interactive charts.

### 4. Location-Based Market Discovery
- Identify nearby markets using supported geolocation services.
- Explore mandi locations on a map.
- Support distance-based market comparison where location data is available.

### 5. Price Alerts
- Configure target price thresholds.
- Monitor price updates through the configured data source.
- Support notification delivery when the relevant services are implemented.

## 📸 Project Screenshots

Screenshots help demonstrate the actual user interface and project functionality.

### Dashboard

![Krishi Rates Dashboard](screenshots/dashboard.png)

### Market Rates

![Krishi Rates Market Rates](screenshots/market-rates.png)

### Price Trends

![Krishi Rates Price Trends](screenshots/trends.png)

> Add the corresponding screenshots to the `screenshots/` directory. Make sure the filenames and paths match your repository.

## 🎯 Problem Statement

Farmers may face challenges when accessing reliable and timely agricultural market information.

- Limited visibility into prices across different mandis.
- Difficulty comparing selling opportunities across markets.
- Dependence on intermediaries for market information.
- Limited access to historical price trends and digital market tools.

### Our Approach

Krishi Rates aims to address these challenges by bringing market information and analytical tools into one platform.

- Provide accessible agricultural price information.
- Simplify comparisons between available markets.
- Visualize historical price trends.
- Help farmers evaluate potential selling opportunities.

*Actual benefits depend on data accuracy, market coverage, and the availability of current information.*

## 📊 Data & Performance

The platform is designed to support:

- Commodity-wise and mandi-wise price discovery.
- Historical market data visualization.
- Efficient filtering and comparison of available prices.
- Integration with external agricultural data sources.

Performance metrics such as data accuracy, response time, and refresh frequency should be documented after measuring the deployed application under defined test conditions.

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) — LTS version recommended
- npm — included with Node.js
- [Git](https://git-scm.com/)
- A Supabase project, if required by the application

### Installation

**1. Clone the repository**

```bash
git clone <your-github-repository-url>
```

**2. Navigate to the project directory**

```bash
cd <your-project-directory>
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file using the variable names expected by your application.

For example, a Vite-based application using Supabase may require:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_key
```

Use the exact variable names required by your source code. Never commit private API keys, database passwords, or service-role keys to GitHub.

**5. Start the development server**

```bash
npm run dev
```

Open the local URL printed in your terminal to access the application.

*Note: These commands assume the project uses npm and a Vite-compatible React setup. Check `package.json` for the actual scripts and dependencies.*

## 🔐 Security & Data Reliability

- Keep private credentials in environment variables or secure deployment settings.
- Validate and handle errors returned by external market data sources.
- Display the source and date of market prices where available.
- Distinguish the latest available market data from genuinely real-time updates.
- Apply appropriate authentication and database access policies when user accounts or private data are involved.

## 🔮 Future Enhancements

- AI-based agricultural price forecasting.
- Weather forecast integration.
- Marathi, Hindi, and English language support.
- Voice-based assistance for farmers.
- Android and iOS applications.
- Transport cost estimation for market selection.
- Additional notification channels for price alerts.
- Expanded market coverage and historical analytics.

## 👥 Contributors

- **Abhishek Yewale**
- **Suraj Lakkas**
- **Syed Gilman**
- **Harshal Gore**

## 🎓 Academic Information

- **Project Title:** Live Market Rates for Farmers — Krishi Rates
- **Institution:** MGM University, Chhatrapati Sambhajinagar
- **Department:** Information Technology
- **Academic Year:** 2025–2026
- **Project Guide:** Prof. Poonam Patil

## 🔗 Useful Links

- [AGMARKNET](https://agmarknet.gov.in/)
- [eNAM — National Agriculture Market](https://www.enam.gov.in/)
- [Supabase Documentation](https://supabase.com/docs)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

## 👨‍💻 Author

**Abhishek Yewale**

Information Technology Graduate | Software Development & Data Science Enthusiast

GitHub: [@AbhiYewale96](https://github.com/AbhiYewale96)

---

⭐ If you find this project useful, consider giving the repository a star.

**🌾 Empowering Farmers Through Technology & Data-Driven Decisions.**
