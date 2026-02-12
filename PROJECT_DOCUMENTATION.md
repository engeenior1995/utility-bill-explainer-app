# Utility Bill Explainer - Project Documentation

## 📋 Project Overview

**Project Name:** Utility Bill Explainer  
**Version:** 1.0.0  
**Developer:** Muhammad Zarq Ali  
**Technology Stack:** React + Vite, Tesseract.js, Chart.js, HTML2Canvas, jsPDF  
**Purpose:** AI-powered multi-utility bill analysis and optimization tool

## 🎯 Project Objectives

The Utility Bill Explainer is an intelligent web application designed to help users understand and optimize their utility bills across multiple services (Electricity, Gas, Water, and Internet). The application provides:

1. **Bill Analysis**: Automated OCR scanning and manual entry options
2. **Visual Breakdown**: Interactive charts showing cost distribution
3. **AI Insights**: Context-aware tips and recommendations
4. **Savings Projections**: Solar ROI calculator and appliance cost estimator
5. **Multi-Utility Support**: Comprehensive support for 4 utility types

## 🏗️ System Architecture

### Technology Stack

#### Frontend Framework
- **React 18** with **Vite 7.3.1** for fast development and optimized builds
- **Vanilla CSS** with custom design system (no framework dependencies)

#### Core Libraries
- **Tesseract.js**: Client-side OCR for bill scanning
- **Chart.js + react-chartjs-2**: Data visualization (Doughnut and Bar charts)
- **Lucide React**: Modern icon library
- **html2canvas + jsPDF**: PDF export functionality

#### Design System
- **Glassmorphism**: Frosted glass effect with backdrop blur
- **CSS Variables**: Centralized theming system
- **Animations**: Custom keyframe animations for enhanced UX

### Project Structure

```
bill-generator-app/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── AIExplanationPanel.jsx      # AI analysis with chat interface
│   │   ├── ApplianceBreakdown.jsx      # Interactive appliance cost calculator
│   │   ├── Dashboard.jsx               # Bill summary and charts
│   │   ├── Footer.jsx                  # App footer with credits
│   │   ├── ImageUpload.jsx             # OCR bill scanning
│   │   ├── ManualEntryForm.jsx         # Multi-utility manual entry
│   │   ├── PDFDownloadButton.jsx       # PDF export functionality
│   │   ├── SavingsSimulator.jsx        # Usage reduction simulator
│   │   ├── SolarEstimator.jsx          # Solar ROI calculator
│   │   └── UtilitySelector.jsx         # Utility type switcher
│   ├── App.jsx                         # Main application component
│   ├── App.css                         # Component-specific styles
│   ├── index.css                       # Global styles and animations
│   └── main.jsx                        # Application entry point
├── index.html
├── package.json
└── vite.config.js
```

## 🎨 Features Documentation

### 1. Multi-Utility Support

The application supports four utility types, each with custom logic:

#### Electricity ⚡
- **Units**: kWh (Kilowatt-hours)
- **Default Rate**: 10 PKR/unit
- **Tax**: 5%
- **Threshold**: 300 units (high usage alert)
- **Exclusive Features**: Solar Estimator, Appliance Breakdown

#### Gas 🔥
- **Units**: hm³ (Cubic hectometers)
- **Default Rate**: 150 PKR/hm³
- **Tax**: 17%
- **Threshold**: 3 hm³ (high usage alert)
- **AI Tips**: Geyser optimization, leak detection

#### Water 💧
- **Units**: Gallons/Liters
- **Default Rate**: 2 PKR/gallon
- **Tax**: 5%
- **Threshold**: 5000 gallons (high usage alert)
- **AI Tips**: Leak detection, conservation strategies

#### Internet 🌐
- **Primary Input**: Monthly Plan Cost (PKR)
- **Secondary**: Data Usage (GB) - optional
- **Tax**: 19.5%
- **Threshold**: 1000 GB (data cap warning)
- **AI Tips**: Data optimization, streaming quality management

### 2. Bill Input Methods

#### OCR Scanning (ImageUpload.jsx)
- **Technology**: Tesseract.js v4
- **Supported Formats**: JPG, PNG
- **Recognition Patterns**:
  - Units: `Units|Consumed|Reading|KwH`
  - Amount: `Total|Amount|Payable|Net|PKR|Rs`
- **Fallback Logic**: Estimates units from total amount if direct detection fails
- **Progress Indicator**: Real-time OCR progress percentage

#### Manual Entry (ManualEntryForm.jsx)
- **Dynamic Fields**: Adapts based on selected utility type
- **Validation**: Required fields with placeholder hints
- **Auto-Reset**: Form resets when switching utility types
- **Default Values**: Pre-filled rates for quick calculations

### 3. Dashboard & Visualization

#### Bill Summary (Dashboard.jsx)
- **Total Display**: Large, prominent total amount
- **Usage Metrics**: Units consumed with utility-specific labels
- **Breakdown Chart**: Doughnut chart showing:
  - Base Cost (Primary color)
  - Tax (Danger color)
  - Extra Charges (Warning color)
- **Alert System**: Dynamic alerts for high usage

#### Charts
- **Doughnut Chart**: Cost breakdown visualization
- **Bar Chart**: Appliance-wise cost estimation (Electricity only)

### 4. AI Analysis System

#### Deep Analysis (AIExplanationPanel.jsx)
The AI provides context-aware analysis based on:

**Electricity:**
- Slab-based usage warnings (>300 units)
- Appliance consumption tips
- Tax percentage analysis

**Gas:**
- Seasonal usage patterns
- Geyser efficiency recommendations
- Leak detection alerts

**Water:**
- Conservation strategies
- Leak impact calculations
- Usage benchmarking

**Internet:**
- Data cap warnings
- Streaming optimization
- Off-peak usage tips

#### Chat Interface
- **Mock AI Responses**: Keyword-based intelligent replies
- **Question Types Supported**:
  - "How to reduce bill?"
  - "Why is tax high?"
  - "What are slabs/tiers?"
- **Chat History**: Persistent within session

### 5. Advanced Features

#### Solar Estimator (SolarEstimator.jsx)
**Electricity Only**

**Calculations:**
- System Size: `units / 120 kW` (120 units/month per kW in Pakistan)
- System Cost: `size × 150,000 PKR`
- Monthly Savings: `90% of current bill`
- Annual Savings: `monthly × 12`
- Payback Period: `cost / annual savings`

**Display:**
- Recommended system size (kW)
- Estimated installation cost
- Annual savings projection
- ROI timeline

#### Appliance Breakdown (ApplianceBreakdown.jsx)
**Electricity Only**

**Tracked Appliances:**
1. AC (1.5 Ton) - 2000W
2. Refrigerator - 300W
3. Fan - 80W
4. Lights (LED) - 20W
5. TV - 100W
6. Iron - 1000W

**Features:**
- Adjustable daily usage hours
- Real-time cost calculation
- Interactive bar chart
- Cost formula: `(Watts × Hours × 30 days / 1000) × Rate`

#### Savings Simulator (SavingsSimulator.jsx)
- **Slider Control**: Reduce usage by 0-50%
- **Real-time Updates**: Instant savings calculation
- **Visual Feedback**: Color-coded savings display

### 6. PDF Export

**Technology:** html2canvas + jsPDF

**Features:**
- Captures entire dashboard area
- Maintains styling and colors
- Custom filename per utility type
- A4 format, portrait orientation
- Loading state with spinner

**Export Includes:**
- Bill summary
- Charts and visualizations
- AI analysis (if generated)
- All visible components except "no-print" elements

## 🎨 Design System

### Color Palette

```css
--primary: #818cf8        /* Indigo - Primary actions */
--primary-hover: #6366f1  /* Darker indigo - Hover states */
--secondary: #f472b6      /* Pink - Accents */
--background: #0f172a     /* Dark slate - Page background */
--surface: rgba(30, 41, 59, 0.7)  /* Translucent - Cards */
--text: #f8fafc           /* Almost white - Primary text */
--text-muted: #94a3b8     /* Slate gray - Secondary text */
--success: #34d399        /* Green - Success states */
--warning: #facc15        /* Yellow - Warnings */
--danger: #f87171         /* Red - Errors/Alerts */
```

### Typography

- **Primary Font**: 'Outfit', 'Inter', system-ui
- **Heading Sizes**: 
  - H1: 3rem (48px) - App title
  - H2: 2rem (32px) - Section headers
  - H3: 1.5rem (24px) - Card titles
- **Body**: 1rem (16px)
- **Small**: 0.8-0.9rem (12.8-14.4px)

### Animations

#### Background Pulse
```css
@keyframes backgroundPulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.6; }
}
```
**Duration:** 8s infinite

#### Card Shine Effect
- Horizontal light sweep on hover
- Transition: 0.5s
- Triggered by hover state

#### Button Ripple
- Radial expansion from click point
- White overlay at 30% opacity
- Expands to 300px diameter

#### Alert Pulse (Danger)
```css
@keyframes alertPulse {
  0%, 100% { box-shadow: 0 4px 12px rgba(248, 113, 113, 0.2); }
  50% { box-shadow: 0 4px 20px rgba(248, 113, 113, 0.4); }
}
```
**Duration:** 2s infinite

#### Fade In Scale
```css
@keyframes fadeInScale {
  from { opacity: 0; transform: scale(0.95) translateY(20px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}
```
**Duration:** 0.5s cubic-bezier

### Glassmorphism Implementation

```css
.card {
  background: rgba(30, 41, 59, 0.7);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}
```

## 📊 Data Flow

### State Management

**App.jsx (Root State):**
```javascript
const [billData, setBillData] = useState(null)
const [utilityType, setUtilityType] = useState('Electricity')
```

**Bill Data Structure:**
```javascript
{
  units: number,           // Consumption amount
  rate: number,            // Per-unit rate
  extraCharges: number,    // Additional fees
  baseCost: number,        // units × rate
  tax: number,             // Calculated tax
  total: number,           // Final amount
  utilityType: string,     // 'Electricity' | 'Gas' | 'Water' | 'Internet'
  source: string          // 'Manual Entry' | 'OCR Scan'
}
```

### Component Communication

```
App.jsx
  ├─> UtilitySelector (utilityType, onSelect)
  ├─> ImageUpload (onUpdateBill, utilityType)
  ├─> ManualEntryForm (onUpdateBill, utilityType)
  └─> Dashboard Components (billData)
       ├─> Dashboard
       ├─> AIExplanationPanel
       ├─> SavingsSimulator
       ├─> SolarEstimator (if Electricity)
       └─> ApplianceBreakdown (if Electricity)
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js v24.13.1 or higher
- npm v10.x or higher

### Installation Steps

```bash
# Navigate to project directory
cd "d:/AI work/Bill generator app"

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Dependencies

```json
{
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tesseract.js": "^5.1.1",
    "chart.js": "^4.4.7",
    "react-chartjs-2": "^5.3.0",
    "lucide-react": "^0.468.0",
    "html2canvas": "^1.4.1",
    "jspdf": "^2.5.2"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^7.3.1"
  }
}
```

## 🧪 Testing & Verification

### Manual Test Cases

#### Test Case 1: Electricity Bill Entry
1. Select "Electricity" utility
2. Enter 250 units, rate 10, extra charges 50
3. **Expected**: Total = 2675 PKR (2500 base + 125 tax + 50 extra)
4. **Verify**: Chart shows correct breakdown

#### Test Case 2: Gas Bill Entry
1. Select "Gas" utility
2. Enter 2.5 hm³, rate 150
3. **Expected**: Total = 438.75 PKR (375 base + 63.75 tax)
4. **Verify**: No high usage alert (threshold is 3)

#### Test Case 3: Internet Bill Entry
1. Select "Internet" utility
2. Enter plan cost 3000, data 800 GB
3. **Expected**: Total = 3585 PKR (3000 + 585 tax)
4. **Verify**: No data cap warning (threshold is 1000)

#### Test Case 4: OCR Scanning
1. Upload clear bill image
2. **Verify**: Progress indicator shows
3. **Verify**: Units or amount extracted
4. **Verify**: Fallback to manual if detection fails

#### Test Case 5: PDF Export
1. Generate bill with all data
2. Click "Download PDF"
3. **Verify**: PDF contains dashboard snapshot
4. **Verify**: Filename matches utility type

### Build Verification

```bash
npm run build
# Expected: ✓ built in ~15s
# No errors, only chunk size warning (acceptable)
```

## 🚀 Deployment

### Production Build

```bash
npm run build
```

**Output:** `dist/` folder containing:
- `index.html` (~0.47 kB)
- `assets/index-*.css` (~5 kB)
- `assets/index-*.js` (~986 kB)
- `assets/purify.es-*.js` (~22 kB)
- `assets/index.es-*.js` (~158 kB)

### Deployment Options

1. **Static Hosting** (Recommended):
   - Netlify
   - Vercel
   - GitHub Pages
   - Firebase Hosting

2. **Server Deployment**:
   - Nginx/Apache serving `dist/` folder
   - Node.js with `serve` package

### Environment Configuration

No environment variables required. All logic is client-side.

## 📈 Performance Metrics

### Build Statistics
- **Total Bundle Size**: ~1.17 MB (uncompressed)
- **Gzipped Size**: ~370 kB
- **Build Time**: ~15 seconds
- **Lighthouse Score** (estimated):
  - Performance: 85+
  - Accessibility: 90+
  - Best Practices: 95+
  - SEO: 90+

### Optimization Opportunities
- Code splitting for Chart.js (currently in main bundle)
- Lazy loading for Tesseract.js worker
- Image optimization for OCR uploads

## 🔐 Security Considerations

### Client-Side Processing
- **OCR**: Runs entirely in browser (no server upload)
- **Data Privacy**: No bill data sent to external servers
- **PDF Generation**: Client-side rendering

### Limitations
- No user authentication (single-user app)
- No data persistence (session-based)
- No backend integration required

## 🐛 Known Issues & Limitations

### OCR Accuracy
- **Dependency**: Image quality, lighting, bill format
- **Success Rate**: ~60-70% for clear images
- **Mitigation**: Fallback to manual entry always available

### Browser Compatibility
- **Tested**: Chrome 120+, Edge 120+, Firefox 120+
- **Not Supported**: IE11 (uses modern ES6+ features)
- **Mobile**: Responsive but optimized for desktop

### Performance
- **Large Bundle**: Chart.js and Tesseract.js increase bundle size
- **OCR Speed**: 3-5 seconds for typical bill image
- **Memory**: ~150 MB during OCR processing

## 📝 Future Enhancements

### Planned Features
1. **Data Persistence**: LocalStorage or IndexedDB integration
2. **Bill History**: Track bills over time with trend analysis
3. **Comparison**: Month-over-month usage comparison
4. **Real AI**: Integration with OpenAI/Gemini API
5. **Multi-Language**: Urdu language support
6. **Dark/Light Mode**: Theme toggle
7. **Export Options**: CSV, Excel export for bill history

### Technical Improvements
1. **Code Splitting**: Reduce initial bundle size
2. **PWA**: Offline support with service workers
3. **Unit Tests**: Jest + React Testing Library
4. **E2E Tests**: Playwright/Cypress integration
5. **Accessibility**: WCAG 2.1 AA compliance

## 👨‍💻 Developer Notes

### Code Style
- **Components**: Functional components with hooks
- **Naming**: PascalCase for components, camelCase for functions
- **Comments**: Inline comments for complex logic
- **Formatting**: 2-space indentation, semicolons

### Key Design Decisions

1. **No CSS Framework**: Custom CSS for full control and smaller bundle
2. **Mock AI**: Avoids API costs, works offline, instant responses
3. **Client-Side OCR**: Privacy-first, no server dependency
4. **Vite over CRA**: Faster dev server, optimized builds

### Maintenance

**Regular Updates:**
- Dependencies: Monthly security updates
- Tesseract.js: Check for accuracy improvements
- Chart.js: Monitor for breaking changes

**Code Quality:**
- ESLint: Configured in Vite
- No PropTypes: Using TypeScript would be beneficial
- Component Size: Keep under 200 lines when possible

## 📞 Support & Contact

**Developer:** Muhammad Zarq Ali  
**Year:** 2026  
**License:** All Rights Reserved

---

## 📚 Appendix

### Utility Rate References (Pakistan - 2026)

**Electricity (LESCO/K-Electric):**
- 0-100 units: ~8 PKR/unit
- 101-200 units: ~10 PKR/unit
- 201-300 units: ~12 PKR/unit
- 300+ units: ~15 PKR/unit

**Gas (SNGPL/SSGC):**
- Domestic: ~150-200 PKR/hm³
- Winter surcharge: +20%

**Water (WASA):**
- Varies by city
- Typical: 1-3 PKR/gallon

**Internet:**
- 10 Mbps: ~1500-2000 PKR/month
- 50 Mbps: ~3000-4000 PKR/month
- 100 Mbps: ~5000-6000 PKR/month

### Glossary

- **kWh**: Kilowatt-hour, unit of electrical energy
- **hm³**: Cubic hectometer, unit of gas volume
- **GCV**: Gross Calorific Value (gas heating value)
- **OCR**: Optical Character Recognition
- **ROI**: Return on Investment
- **PKR**: Pakistani Rupee

---

**Document Version:** 1.0  
**Last Updated:** February 12, 2026  
**Status:** Production Ready ✅
