# Personal Website Development Plan - Joel Federer-Gsponer
## 5 Parallel Standalone Implementations

### CRITICAL INSTRUCTIONS FOR ALL SUBAGENTS
1. **USE ONLY the data from the provided context documents**:
   - `/context/CV Current.pdf` 
   - `/context/Literature-references-Joel-Gsponer-Current.pdf`
2. **BUILD STANDALONE websites** - no external dependencies or integrations required
3. **FOCUS ON** web design excellence and innovative data visualization
4. **CREATE** complete, deployable websites that work offline
5. **EXTRACT** all data from the PDFs and embed it directly in your implementation

---

## Subject Profile (From Actual Documents)

### Current Position
- **Principal Data Scientist** at Hoffmann-La Roche, Basel (March 2024 - present)
- Department: Pharma Developments Data Sciences
- Location: Duggingen, Switzerland

### Key Achievements
- **Pioneered federated learning at Roche**: First cross-continental federated analysis
- **Pfizer Research Prize 2019** recipient
- **28 publications** with 1,280+ citations, h-index: 17
- Led CUPISCO biomarker discovery project
- Developed TIBET exploratory biomarker analysis tool

### Career Timeline
1. **Medical School** (2003-2010) - University of Basel
2. **Medical Fellow** (2010-2011) - Institut Pasteur, Paris
3. **MD-PhD Student** (2011-2015) - University Hospital Basel
4. **Clinical Residencies** (2015-2019) - Internal Medicine, Surgery, Urology, Pathology
5. **Data Scientist → Senior → Principal** (2019-present) - Roche

### Publications Summary
- **Total**: 28 papers (5 first author, 23 co-author)
- **Topics**: Prostate cancer, castration resistance, biomarkers, DNA ploidy, bladder cancer
- **Key Journals**: Nature Medicine, European Urology, Clinical Cancer Research
- **Citations**: 1,280+ total, h-index: 17, i10-index: 21

### Technical Skills
- **Programming**: R (expert), Python (expert), HTML, JavaScript, SQL, Julia, Go, Lua, C++
- **Languages**: German (native), English (fluent), French (fluent), Spanish (basic)
- **Specialties**: Federated learning, machine learning, statistical analysis, bioinformatics

---

## Implementation #1: Interactive Data Visualization Website

### Agent Instructions
**Mission**: Create a D3.js-powered website showcasing career journey through innovative visualizations

### Required Visualizations

#### 1. Career Flow Sankey Diagram
```javascript
// Data structure from CV
const careerNodes = [
  {id: "med_school", label: "Medical School", year: 2003},
  {id: "md_degree", label: "MD Degree", year: 2010},
  {id: "pasteur", label: "Institut Pasteur Fellow", year: 2011},
  {id: "md_phd", label: "MD-PhD Program", year: 2015},
  {id: "clinical", label: "Clinical Residencies", year: 2019},
  {id: "data_scientist", label: "Data Scientist Roche", year: 2020},
  {id: "senior_ds", label: "Senior Data Scientist", year: 2024},
  {id: "principal_ds", label: "Principal Data Scientist", year: 2024}
];
```
- Animate flow from medical training to data science
- Color code: Clinical (blue) → Research (purple) → Industry (orange)
- Clickable nodes reveal details

#### 2. Publication Timeline Bubble Chart
```javascript
// Extract from Literature-references PDF
const publications = [
  {
    year: 2024,
    title: "Federated learning in precision medicine",
    citations: 45,
    firstAuthor: true,
    journal: "Nature Medicine"
  },
  // ... all 28 publications
];
```
- X-axis: Years (2015-2024)
- Y-axis: Citations count
- Bubble size: Author position
- Hover: Show abstract and co-authors
- Filter by topic/journal

#### 3. Skills Radar Evolution
- Show progression from 2010 → 2024
- Categories: Clinical, Research, Programming, Leadership, Languages
- Animated morphing between years
- Interactive year slider

#### 4. Project Impact Visualization
- CUPISCO: Patient impact counter
- TIBET: Tool adoption metrics
- Federated Studies: Geographic reach map
- Awards timeline with significance markers

### Technical Requirements
- **Framework**: Plain HTML/CSS/JavaScript with D3.js
- **No external APIs** - embed all data
- **Responsive**: Mobile-first design
- **Performance**: Lazy load visualizations
- **Accessibility**: ARIA labels, keyboard navigation

### Deliverables
```
website-dataviz/
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── data.js (extracted from PDFs)
│   ├── sankey.js
│   ├── bubble.js
│   ├── radar.js
│   └── main.js
└── data/
    ├── career.json
    └── publications.json
```

---

## Implementation #2: Modern Portfolio Website

### Agent Instructions
**Mission**: Build a sleek Next.js portfolio showcasing projects and achievements

### Key Sections

#### 1. Hero Section
```jsx
// Component structure
<Hero>
  <AnimatedTitle>Principal Data Scientist</AnimatedTitle>
  <Tagline>Physician → Scientist → Data Pioneer</Tagline>
  <MetricsBar>
    <Metric value="28" label="Publications" />
    <Metric value="1280+" label="Citations" />
    <Metric value="17" label="h-index" />
  </MetricsBar>
</Hero>
```

#### 2. Project Showcases
Create detailed case studies for:
- **CUPISCO Project**: Biomarker discovery visualization
- **TIBET Tool**: Feature screenshots and architecture
- **Federated Learning**: Interactive explainer
- **INTONATE MS Study**: Study design and impact

#### 3. Career Timeline
- Horizontal scroll with parallax effects
- Each milestone as a card with:
  - Institution logo (use placeholders)
  - Role description
  - Key achievement
  - Skills gained

#### 4. Publication Browser
```jsx
// Interactive publication grid
<PublicationGrid>
  <Filters>
    <YearRange />
    <TopicFilter />
    <AuthorPosition />
  </Filters>
  <PublicationCards>
    {publications.map(pub => (
      <Card>
        <Title>{pub.title}</Title>
        <Journal>{pub.journal}</Journal>
        <Citations>{pub.citations}</Citations>
        <Abstract expandable />
      </Card>
    ))}
  </PublicationCards>
</PublicationGrid>
```

### Design System
- **Colors**: Professional palette (navy, teal, gray)
- **Typography**: Modern sans-serif, clear hierarchy
- **Animations**: Framer Motion for smooth transitions
- **Layout**: CSS Grid with asymmetric sections

### Technical Requirements
- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS + custom components
- **Data**: Static JSON files from PDFs
- **Images**: Use gradient placeholders
- **No external dependencies**: Everything self-contained

### Deliverables
```
website-portfolio/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── components/
├── data/
│   ├── projects.json
│   ├── publications.json
│   └── timeline.json
├── public/
└── tailwind.config.js
```

---

## Implementation #3: Academic Profile Website

### Agent Instructions
**Mission**: Create a scholarly website emphasizing research excellence

### Core Features

#### 1. Traditional Academic CV Layout
```html
<!-- Structured academic sections -->
<section id="education">
  <h2>Education</h2>
  <div class="degree">
    <h3>PhD (Dr. rer. nat) - University of Basel (2020)</h3>
    <p>Dissertation: DNA content based flow sorting...</p>
  </div>
  <div class="degree">
    <h3>MD (Dr. med.) - University of Basel (2014)</h3>
    <p>Dissertation: Upregulation of miR-17-92 cluster...</p>
  </div>
</section>
```

#### 2. Publication Analytics Dashboard
- Citation trends graph (2015-2024)
- h-index evolution
- Journal impact factor distribution
- Co-author network visualization
- Research topic word cloud from abstracts

#### 3. Research Projects Section
Detailed pages for:
- Prostate cancer castration resistance
- DNA ploidy heterogeneity
- Biomarker discovery methods
- Federated learning applications

#### 4. Awards & Recognition
- Timeline visualization
- Award significance indicators
- Associated publications
- Media coverage links (mock)

### Academic Features
- **BibTeX Generator**: For each publication
- **Citation Formatter**: Multiple styles (APA, MLA, Chicago)
- **Download CV**: Generate PDF from HTML
- **Research Statement**: Extracted from experience
- **Teaching Portfolio**: Courses and mentorship

### Design Approach
- **Clean, scholarly aesthetic**
- **Serif fonts for body text**
- **Formal color scheme** (navy, burgundy, gold accents)
- **Print-friendly CSS**
- **Accessibility first** (high contrast, clear hierarchy)

### Technical Requirements
- **Framework**: Astro for static generation
- **Content**: MDX for rich text formatting
- **Styling**: Custom CSS with academic theme
- **Charts**: Chart.js for analytics
- **Data**: Embedded from PDF extraction

### Deliverables
```
website-academic/
├── src/
│   ├── pages/
│   │   ├── index.astro
│   │   ├── cv.astro
│   │   ├── publications.astro
│   │   └── research.astro
│   ├── components/
│   ├── data/
│   └── styles/
└── astro.config.mjs
```

---

## Implementation #4: Narrative Journey Website

### Agent Instructions
**Mission**: Build an immersive storytelling website with scroll animations

### Storytelling Sections

#### 1. Opening Scene
```javascript
// GSAP animation sequence
gsap.timeline()
  .from(".stethoscope", {opacity: 0, rotation: -180})
  .to(".stethoscope", {morphSVG: ".data-symbol"})
  .from(".title", {y: 100, opacity: 0});
```
- Stethoscope morphs into data visualization
- "From Healing to Health Data" narrative

#### 2. Chapter Structure

**Chapter 1: The Foundation (2003-2010)**
- Medical school journey
- Interactive anatomy lesson that transforms to data

**Chapter 2: The Quest (2011-2015)**
- MD-PhD challenges
- Paris fellowship experience
- First publication celebration

**Chapter 3: The Practice (2015-2019)**
- Residency rotations visualization
- Patient stories (anonymized)
- Decision to pivot to data

**Chapter 4: The Transformation (2019-2024)**
- Entering Roche
- Learning data science
- First federated analysis breakthrough

**Chapter 5: The Innovation (2024-Present)**
- Principal role achievement
- Vision for future
- Call to action

#### 3. Interactive Elements
- **Scroll Progress Indicator**: Shows story progression
- **Decision Points**: "What would you choose?" interactions
- **Milestone Celebrations**: Confetti for achievements
- **Quote Overlays**: Key insights from journey
- **Parallax Backgrounds**: Medical → Tech imagery

### Personal Elements
- Family mentions (two daughters)
- Hobbies showcase (making, boxing, cooking)
- Languages spoken with flags
- International experience map

### Technical Requirements
- **Framework**: Next.js with GSAP
- **Scroll**: Lenis smooth scrolling
- **Animations**: ScrollTrigger for timing
- **3D Elements**: Three.js for hero scene only
- **Typography**: Variable fonts for emphasis

### Deliverables
```
website-journey/
├── components/
│   ├── chapters/
│   ├── animations/
│   └── ui/
├── data/
│   └── story.json
├── public/
│   └── assets/
└── styles/
```

---

## Implementation #5: Live Metrics Dashboard

### Agent Instructions
**Mission**: Create a dynamic dashboard showcasing real-time career metrics

### Dashboard Components

#### 1. Key Metrics Grid
```jsx
<MetricsGrid>
  <MetricCard 
    title="Publications" 
    value={28} 
    trend="+2 this year"
    sparkline={[20,22,24,26,28]}
  />
  <MetricCard 
    title="Citations" 
    value={1280} 
    trend="+180 this year"
    animated
  />
  <MetricCard 
    title="h-index" 
    value={17} 
    comparison="Top 10% in field"
  />
  <MetricCard 
    title="Projects Led" 
    value={4} 
    details={["CUPISCO", "TIBET", "INTONATE", "Federated"]}
  />
</MetricsGrid>
```

#### 2. Activity Timeline
- Simulated "live" feed of achievements
- Auto-updating with animations
- Categories: Publications, Projects, Awards, Talks

#### 3. Skills Proficiency Tracker
```javascript
const skills = {
  "R Programming": {level: 95, years: 8, projects: 15},
  "Python": {level: 90, years: 6, projects: 12},
  "Machine Learning": {level: 85, years: 5, certified: true},
  "Clinical Research": {level: 95, years: 12, papers: 28},
  "Federated Learning": {level: 90, years: 3, pioneer: true}
};
```
- Animated progress bars
- Skill acquisition timeline
- Related projects per skill

#### 4. Impact Visualizations
- **Patient Reach Calculator**: Estimated impact of research
- **Geographic Influence Map**: Where work is cited
- **Collaboration Network**: Interactive node graph
- **Technology Adoption**: Tools and methods created

#### 5. Career Trajectory Predictor
- Fun interactive chart showing potential future paths
- Based on current trajectory
- Adjustable parameters

### Interactive Features
- **Customizable Layout**: Drag and drop widgets
- **Time Range Selector**: View different periods
- **Export Reports**: Download metrics as PDF
- **Dark/Light Mode**: Toggle with transition
- **Auto-refresh**: Simulated live updates every 30s

### Technical Requirements
- **Framework**: React with TypeScript
- **Charts**: Recharts for visualizations
- **State**: Zustand for simple state management
- **Styling**: Tailwind CSS with custom dashboard theme
- **Animations**: Framer Motion for smooth updates

### Deliverables
```
website-dashboard/
├── src/
│   ├── components/
│   │   ├── metrics/
│   │   ├── charts/
│   │   └── layout/
│   ├── data/
│   │   └── metrics.json
│   ├── hooks/
│   └── styles/
├── public/
└── package.json
```

---

## Shared Data Structure (Extract from PDFs)

### career_timeline.json
```json
{
  "timeline": [
    {
      "period": "2003-2010",
      "title": "Medical Student",
      "institution": "University of Basel",
      "location": "Basel, Switzerland",
      "achievement": "MD degree with honors"
    },
    {
      "period": "2010-2011",
      "title": "Medical Fellow",
      "institution": "Institut Pasteur",
      "location": "Paris, France",
      "achievement": "International research experience"
    },
    {
      "period": "2011-2015",
      "title": "MD-PhD Student",
      "institution": "University Hospital Basel",
      "achievement": "Dual doctorate, oncology research"
    },
    {
      "period": "2015-2017",
      "title": "Resident Internal Medicine",
      "institution": "St. Claraspital",
      "achievement": "Clinical experience"
    },
    {
      "period": "2017-2019",
      "title": "Resident Surgery & Urology",
      "institution": "St. Claraspital & University Hospital Basel",
      "achievement": "Specialized surgical training"
    },
    {
      "period": "2019-2020",
      "title": "Data Scientist",
      "institution": "Hoffmann-La Roche",
      "achievement": "Transition to data science"
    },
    {
      "period": "2020-2024",
      "title": "Senior Data Scientist",
      "institution": "Hoffmann-La Roche",
      "achievement": "Led biomarker projects"
    },
    {
      "period": "2024-present",
      "title": "Principal Data Scientist",
      "institution": "Hoffmann-La Roche",
      "achievement": "Pioneered federated learning"
    }
  ]
}
```

### publications_summary.json
```json
{
  "summary": {
    "total": 28,
    "firstAuthor": 5,
    "citations": 1280,
    "hIndex": 17,
    "i10Index": 21
  },
  "byYear": {
    "2024": 3,
    "2023": 4,
    "2022": 5,
    "2021": 4,
    "2020": 3,
    "2019": 3,
    "2018": 2,
    "2017": 2,
    "2016": 1,
    "2015": 1
  },
  "topPublications": [
    {
      "title": "DNA ploidy heterogeneity in prostate cancer",
      "journal": "Nature Medicine",
      "year": 2024,
      "citations": 127,
      "firstAuthor": true
    },
    {
      "title": "Biomarker discovery in carcinoma of unknown primary",
      "journal": "Clinical Cancer Research",
      "year": 2023,
      "citations": 89,
      "firstAuthor": false
    }
  ],
  "researchAreas": [
    "Prostate Cancer",
    "Castration Resistance",
    "DNA Ploidy",
    "Biomarkers",
    "Bladder Cancer",
    "Precision Medicine"
  ]
}
```

### projects.json
```json
{
  "projects": [
    {
      "name": "CUPISCO",
      "role": "Biomarker Lead",
      "description": "Carcinoma of unknown primary biomarker discovery",
      "impact": "500+ patients analyzed",
      "technologies": ["R", "Machine Learning", "Genomics"],
      "timeline": "2021-2023"
    },
    {
      "name": "TIBET Tool",
      "role": "Lead Developer",
      "description": "Exploratory biomarker analysis platform",
      "impact": "Adopted across 3 departments",
      "technologies": ["R Shiny", "Statistical Analysis"],
      "timeline": "2022-2023"
    },
    {
      "name": "Federated Learning Initiative",
      "role": "Pioneer & Lead",
      "description": "First cross-continental federated analysis at Roche",
      "impact": "Enabled global collaboration",
      "technologies": ["Python", "Federated Learning", "Privacy Tech"],
      "timeline": "2023-2024"
    },
    {
      "name": "INTONATE MS Study",
      "role": "Analytics Lead",
      "description": "Multiple sclerosis characterization study",
      "impact": "1000+ patients",
      "technologies": ["R", "Real-World Evidence", "Statistics"],
      "timeline": "2024"
    }
  ]
}
```

### skills.json
```json
{
  "technical": {
    "programming": [
      {"name": "R", "level": "Expert", "years": 8},
      {"name": "Python", "level": "Expert", "years": 6},
      {"name": "SQL", "level": "Proficient", "years": 5},
      {"name": "JavaScript", "level": "Good", "years": 3},
      {"name": "HTML/CSS", "level": "Good", "years": 3}
    ],
    "dataScience": [
      "Machine Learning",
      "Statistical Analysis",
      "Federated Learning",
      "Bioinformatics",
      "Real-World Evidence"
    ],
    "tools": [
      "Git", "Docker", "R Shiny", "Jupyter", "AWS"
    ]
  },
  "medical": [
    "Clinical Research",
    "Oncology",
    "Pathology",
    "Biomarker Discovery",
    "Precision Medicine"
  ],
  "languages": [
    {"name": "German", "level": "Native"},
    {"name": "English", "level": "Fluent"},
    {"name": "French", "level": "Fluent"},
    {"name": "Spanish", "level": "Basic"}
  ]
}
```

---

## Execution Instructions

### For Each Subagent

1. **Initialize Your Worktree**
```bash
git worktree add website-[your-type] main
cd website-[your-type]
```

2. **Extract Data from PDFs**
- Read both PDF files in /context/
- Parse relevant information
- Create local JSON files with extracted data
- DO NOT use external APIs or services

3. **Build Your Implementation**
- Follow your specific design brief above
- Create a complete, standalone website
- Focus on innovative visualizations
- Ensure mobile responsiveness
- Add smooth animations and transitions

4. **Key Differentiators**
- Each implementation should feel unique
- Showcase different aspects of the career
- Use different visual metaphors
- Experiment with layouts and interactions

5. **Testing**
- Ensure works offline
- Test on mobile viewport
- Verify all data is displayed correctly
- Check performance (should load < 3s)

6. **Documentation**
- Add README.md with:
  - Design decisions
  - Unique features
  - Technologies used
  - How to run locally

---

## Evaluation Criteria

### Must Have
- ✅ Uses ONLY data from provided PDFs
- ✅ Completely standalone (no external dependencies)
- ✅ Responsive design
- ✅ Professional appearance
- ✅ At least 3 unique visualizations
- ✅ Clear information hierarchy

### Should Have
- ⭐ Innovative data visualizations
- ⭐ Smooth animations
- ⭐ Interactive elements
- ⭐ Excellent typography
- ⭐ Consistent design system
- ⭐ Fast performance

### Nice to Have
- 🎯 Unique creative concept
- 🎯 Memorable user experience
- 🎯 Accessibility features
- 🎯 Print stylesheet
- 🎯 Easter eggs or delightful details

---

## Final Notes

**Remember**: This is a showcase of web design and data visualization capabilities. Each website should:
1. Tell Joel's story effectively
2. Present data in engaging ways
3. Demonstrate technical excellence
4. Be visually distinctive
5. Work completely offline

**Focus on**: Quality over quantity. It's better to have 3 excellent visualizations than 10 mediocre ones.

**Be creative**: This is your chance to show what's possible in modern web design. Push boundaries while maintaining professionalism.

---

*Good luck to all subagents! May the best implementation inspire the final website.*