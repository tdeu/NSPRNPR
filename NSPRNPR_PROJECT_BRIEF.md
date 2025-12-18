# NSPRNPR - Quality Job Application Assistant
## Complete Project Brief & Technical Specification (Legal Two-Mode Architecture)

---

## 🎯 Executive Summary

**Product Name:** NSPRNPR (No Spray No Pray)

**Tagline:** "Smart job application assistant that analyzes your fit and auto-fills company applications—saving you 40 minutes per job while landing 3x more interviews."

**Core Philosophy:** 10 perfect applications beat 100 mediocre ones.

**What We're Building:** A Chrome extension with two modes:
1. **Analysis Mode** (Manual): Select job descriptions on LinkedIn/Indeed, get instant fit scores and tailored responses via side panel
2. **Auto-Fill Mode** (Automated): Automatically detect and fill application forms on company career pages (Stripe, Notion, etc.)

**Legal Status:** ✅ 100% compliant with all ToS. We don't scrape or inject into job boards—we analyze selected text and only auto-fill on company domains where it's allowed.

---

## 🚨 Legal & Technical Clarifications

### What's Legal vs Illegal

#### ❌ ILLEGAL (We DON'T Do This):
- Scraping LinkedIn/Indeed job listings automatically
- Injecting UI elements (badges, buttons) into LinkedIn/Indeed
- Auto-filling forms on LinkedIn.com, Indeed.com, ZipRecruiter.com
- Automating actions on job board domains
- Reading page content without user initiation

#### ✅ LEGAL (What We DO):
- User manually selects text on any page (context menu)
- Show fit analysis in isolated side panel (our UI, not theirs)
- Auto-fill forms on **company career pages** (stripe.com/careers, greenhouse.io, lever.co)
- User clicks "Auto-Fill" button (user-initiated)
- Copy responses to clipboard for manual paste on job boards

### Why This Architecture Works

**On Job Boards (LinkedIn, Indeed):**
- User controls everything (select text, right-click, copy/paste)
- We provide analysis in separate side panel
- No automation on their domain
- **Result:** Legal, ToS-compliant

**On Company Career Pages (Stripe, Notion, etc.):**
- These are public forms on company domains
- No job board ToS applies
- User clicks "Auto-Fill" (explicit consent)
- We fill form fields (standard browser automation)
- **Result:** Legal, no ToS violations

---

## 👤 Complete User Experience Flow

### Mode 1: Analysis on Job Boards (Manual)

#### **Scenario: User browsing LinkedIn jobs**

**Step 1: Discovery**
```
User on LinkedIn Jobs
Finds: "Product Manager @ Stripe"
Reads job description
Interested in applying
```

**Step 2: Quick Analysis**
```
User selects job description text (click + drag)
Right-clicks selected text
Menu appears: "Analyze with NSPRNPR ✨"
User clicks menu item
```

**Step 3: Side Panel Opens**
```
Chrome Side Panel slides in from right
Shows loading: "Analyzing job fit..."
3 seconds later, analysis complete:

┌─────────────────────────────────────────┐
│ Product Manager @ Stripe                │
│ 🟢 87% FIT - Strong Match!             │
│                                         │
│ ✅ Your Strengths:                      │
│ • 8 years product management            │
│ • B2B SaaS background                   │
│ • Data-driven decision making           │
│ • Team leadership experience            │
│                                         │
│ ⚠️  Watch Out For:                      │
│ • They want 5yrs fintech (you: 2yrs)    │
│ • Heavy payments domain focus           │
│ • On-site 3 days/week (you: full remote)│
│                                         │
│ 💡 Recent Stripe News:                  │
│ • Launched in Nigeria (Dec 2025)        │
│ • New CFO hire - expansion focus        │
│ • Hiring spree: 200+ open roles         │
│                                         │
│ 📊 Market Intel:                        │
│ • Estimated salary: €110K-€150K         │
│ • 127 applicants (posted 4 days ago)    │
│ • Competitive: Apply within 7 days      │
│                                         │
│ ─────────────────────────────────────   │
│                                         │
│ 📝 Generated Responses:                 │
│                                         │
│ Q: "Why Stripe?"                        │
│ A: "Stripe's recent expansion into...   │
│    [198 words, quality: ⭐⭐⭐⭐ 89/100]│
│ [Copy to Clipboard] [Edit] [Regenerate]│
│                                         │
│ Q: "Biggest achievement?"               │
│ A: "In my role at [Company], I led...   │
│    [215 words, quality: ⭐⭐⭐⭐⭐ 94/100│
│ [Copy to Clipboard] [Edit] [Regenerate]│
│                                         │
│ Q: "Why are you a good fit?"            │
│ A: "My 8 years in B2B SaaS product...   │
│    [187 words, quality: ⭐⭐⭐⭐ 86/100]│
│ [Copy to Clipboard] [Edit] [Regenerate]│
│                                         │
│ Q: "Salary expectations?"               │
│ A: "€120K-€140K based on market...      │
│    [52 words, quality: ⭐⭐⭐⭐ 82/100] │
│ [Copy to Clipboard] [Edit] [Regenerate]│
│                                         │
│ 💡 Recommendation:                      │
│ This is a strong fit despite the        │
│ fintech gap. Emphasize your payments    │
│ experience at [previous company].       │
│                                         │
│ [Apply Now] [Save for Later] [Skip]    │
└─────────────────────────────────────────┘
```

**Step 4: Apply on LinkedIn**
```
User clicks "Easy Apply" on LinkedIn
LinkedIn modal opens with form
User copies first response from side panel
Pastes into "Why Stripe?" field
Repeats for each question (copy/paste)
Uploads resume manually
Clicks "Submit application"
```

**Time on LinkedIn:** ~10 minutes (vs 45 minutes manual)

---

### Mode 2: Auto-Fill on Company Career Pages (Automated) ✨

#### **Scenario: User redirected to company site**

**Step 1: Click Apply**
```
User on LinkedIn sees: "Apply on company website"
OR user clicks "Apply" button
Redirected to: jobs.stripe.com/apply/pm-54321
```

**Step 2: Page Loads**
```
Stripe's application form loads
Shows fields:
- First Name
- Last Name  
- Email
- Phone
- Resume upload
- Why Stripe? (500 char limit)
- Biggest achievement? (1000 char limit)
- Links to portfolio
- Salary expectations
```

**Step 3: NSPRNPR Detects Form**
```
Extension detects application form
Banner appears at top of page:

┌─────────────────────────────────────────┐
│ ✨ NSPRNPR: Job Application Detected   │
│                                         │
│ Auto-fill this application with your    │
│ tailored responses?                     │
│                                         │
│ Fit Score: 🟢 87%                       │
│ Fields detected: 12                     │
│ Time saved: ~30 minutes                 │
│                                         │
│ [Auto-Fill Application ✨] [No Thanks] │
└─────────────────────────────────────────┘
```

**Step 4: User Clicks Auto-Fill**
```
User clicks "Auto-Fill Application ✨"
Banner transforms to progress indicator:

┌─────────────────────────────────────────┐
│ 🔄 Filling your application...          │
│ ████████████░░░░░░░░  60% (8/12 fields) │
│                                         │
│ ✓ First Name: John                      │
│ ✓ Last Name: Doe                        │
│ ✓ Email: john@example.com               │
│ ✓ Phone: +352 123 456                   │
│ ✓ Why Stripe?: [AI response]            │
│ ✓ Biggest achievement: [AI response]    │
│ ✓ Portfolio link: github.com/john       │
│ ✓ Salary: €120K-€140K                   │
│ ⏳ Resume: Upload required              │
│ ⏳ Cover letter: Upload required        │
└─────────────────────────────────────────┘
```

**Step 5: Completion**
```
3 seconds later, all fillable fields complete:

┌─────────────────────────────────────────┐
│ ✅ Application Auto-Filled!             │
│ 10 of 12 fields completed               │
│                                         │
│ 📋 Still Need Your Action:              │
│ • Upload resume (required)              │
│ • Upload cover letter (optional)        │
│                                         │
│ ⚠️  Before Submitting:                  │
│ • Review all filled responses           │
│ • Check salary expectations             │
│ • Verify contact information            │
│                                         │
│ [Review Application ✓] [Close]          │
└─────────────────────────────────────────┘
```

**Step 6: User Reviews & Submits**
```
User scrolls through form
Sees all fields filled with green checkmarks
Reviews "Why Stripe?" response
Tweaks one sentence slightly
Uploads resume manually (security: can't auto-upload)
Scrolls to bottom
Clicks "Submit Application"
```

**Time on Company Site:** ~5 minutes (vs 45 minutes manual)

---

## 🏗️ Technical Architecture

### System Overview

```
┌─────────────────────────────────────────────────────┐
│              USER'S BROWSER (Chrome)                │
│                                                     │
│  ┌────────────────────────────────────────────┐   │
│  │   LinkedIn/Indeed (Job Discovery)          │   │
│  │   - User selects job description text      │   │
│  │   - Right-click context menu               │   │
│  └────────────────┬───────────────────────────┘   │
│                   │                                 │
│                   ↓                                 │
│  ┌────────────────────────────────────────────┐   │
│  │   NSPRNPR Chrome Extension                 │   │
│  │                                            │   │
│  │   📱 Side Panel (React App)                │   │
│  │   - Fit analysis display                   │   │
│  │   - Generated responses                    │   │
│  │   - Copy to clipboard                      │   │
│  │                                            │   │
│  │   🔧 Content Scripts                       │   │
│  │   - Detect application forms               │   │
│  │   - Extract form fields                    │   │
│  │   - Auto-fill functionality                │   │
│  │   - Visual feedback                        │   │
│  │                                            │   │
│  │   ⚙️  Background Service Worker            │   │
│  │   - Context menu management                │   │
│  │   - Message routing                        │   │
│  │   - API communication                      │   │
│  └────────────────┬───────────────────────────┘   │
└───────────────────┼─────────────────────────────────┘
                    │
                    ↓ HTTPS
┌─────────────────────────────────────────────────────┐
│         BACKEND API (Next.js on Vercel)             │
│                                                     │
│  ┌────────────────────────────────────────────┐   │
│  │   API Routes                               │   │
│  │   POST /api/analyze-job                    │   │
│  │   POST /api/generate-responses             │   │
│  │   POST /api/research-company               │   │
│  │   POST /api/autofill-data                  │   │
│  │   GET  /api/user/profile                   │   │
│  │   POST /api/applications/track             │   │
│  └────────────────┬───────────────────────────┘   │
│                   │                                 │
│                   ↓                                 │
│  ┌────────────────────────────────────────────┐   │
│  │   Claude API Integration                   │   │
│  │   - Anthropic Claude Sonnet 4              │   │
│  │   - Fit analysis prompts                   │   │
│  │   - Response generation                    │   │
│  │   - Company research (with web search)     │   │
│  └────────────────────────────────────────────┘   │
│                                                     │
│                   ↓                                 │
│  ┌────────────────────────────────────────────┐   │
│  │   Database (Supabase PostgreSQL)           │   │
│  │   - User profiles                          │   │
│  │   - Answer bank                            │   │
│  │   - Application tracking                   │   │
│  │   - Fit analysis cache                     │   │
│  └────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## 🔧 Technical Implementation Details

### 1. Chrome Extension Structure

```
nsprnpr-extension/
├── manifest.json                  # Extension config
├── background/
│   └── service-worker.js         # Background processes
├── content/
│   ├── content-script.js         # Injected into pages
│   ├── form-detector.js          # Detect application forms
│   ├── form-filler.js            # Auto-fill logic
│   └── ui-injector.js            # Banner/modal injection
├── sidepanel/
│   ├── sidepanel.html
│   ├── sidepanel.jsx             # React app
│   ├── components/
│   │   ├── FitAnalysis.jsx
│   │   ├── ResponseCard.jsx
│   │   └── CompanyIntel.jsx
│   └── styles/
│       └── sidepanel.css
├── lib/
│   ├── api-client.js             # Backend API calls
│   ├── field-matcher.js          # Match questions to responses
│   ├── cache.js                  # Client-side caching
│   └── utils.js
└── assets/
    ├── icons/
    └── styles/

```

---

### 2. Manifest Configuration

```json
{
  "manifest_version": 3,
  "name": "NSPRNPR - Quality Job Applications",
  "version": "1.0.0",
  "description": "Stop spray-and-pray. Get 3x more interviews with AI-powered, tailored applications.",
  
  "permissions": [
    "sidePanel",
    "contextMenus",
    "storage",
    "clipboardWrite",
    "activeTab"
  ],
  
  "host_permissions": [
    "https://*/*"
  ],
  
  "background": {
    "service_worker": "background/service-worker.js"
  },
  
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content/content-script.js"],
      "run_at": "document_idle"
    }
  ],
  
  "side_panel": {
    "default_path": "sidepanel/sidepanel.html"
  },
  
  "action": {
    "default_title": "NSPRNPR"
  },
  
  "icons": {
    "16": "assets/icons/icon-16.png",
    "48": "assets/icons/icon-48.png",
    "128": "assets/icons/icon-128.png"
  }
}
```

---

### 3. Context Menu (Right-Click Analysis)

```javascript
// background/service-worker.js

// Create context menu on install
chrome.runtime.onInstalled.addListener(() => {
  chrome.contextMenus.create({
    id: 'analyze-job',
    title: 'Analyze with NSPRNPR ✨',
    contexts: ['selection']
  });
});

// Handle context menu click
chrome.contextMenus.onClicked.addListener(async (info, tab) => {
  if (info.menuItemId === 'analyze-job') {
    const selectedText = info.selectionText;
    const pageUrl = tab.url;
    
    // Open side panel
    await chrome.sidePanel.open({ windowId: tab.windowId });
    
    // Send job text to side panel for analysis
    chrome.runtime.sendMessage({
      action: 'analyzeJob',
      jobDescription: selectedText,
      sourceUrl: pageUrl,
      timestamp: Date.now()
    });
  }
});
```

---

### 4. Side Panel Application

```jsx
// sidepanel/sidepanel.jsx
import React, { useState, useEffect } from 'react';
import { analyzeJob, getUserProfile } from '../lib/api-client';
import FitAnalysis from './components/FitAnalysis';
import ResponseCard from './components/ResponseCard';
import CompanyIntel from './components/CompanyIntel';

function SidePanel() {
  const [analysis, setAnalysis] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Listen for job text from background script
    chrome.runtime.onMessage.addListener(handleMessage);
    
    return () => {
      chrome.runtime.onMessage.removeListener(handleMessage);
    };
  }, []);

  async function handleMessage(message) {
    if (message.action === 'analyzeJob') {
      await processJobAnalysis(message.jobDescription, message.sourceUrl);
    }
  }

  async function processJobAnalysis(jobDescription, sourceUrl) {
    setLoading(true);
    setError(null);
    
    try {
      // Get user profile
      const userProfile = await getUserProfile();
      
      // Send to backend for analysis
      const result = await analyzeJob({
        jobDescription,
        sourceUrl,
        userProfile
      });
      
      setAnalysis(result);
      
      // Cache result locally
      await cacheAnalysis(result);
      
    } catch (err) {
      console.error('Analysis error:', err);
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  async function copyToClipboard(text) {
    try {
      await navigator.clipboard.writeText(text);
      showToast('Copied to clipboard! ✓');
    } catch (err) {
      showToast('Failed to copy', 'error');
    }
  }

  async function regenerateResponse(questionId) {
    setLoading(true);
    try {
      const newResponse = await regenerateSingleResponse(
        analysis.jobDescription,
        questionId
      );
      
      // Update analysis with new response
      setAnalysis(prev => ({
        ...prev,
        responses: prev.responses.map(r => 
          r.id === questionId ? newResponse : r
        )
      }));
      
      showToast('Response regenerated! ✓');
    } catch (err) {
      showToast('Failed to regenerate', 'error');
    } finally {
      setLoading(false);
    }
  }

  if (loading && !analysis) {
    return (
      <div className="loading-state">
        <div className="spinner"></div>
        <p>Analyzing job fit...</p>
        <p className="text-sm text-gray-500">This takes about 5-10 seconds</p>
      </div>
    );
  }

  if (error) {
    return (
      <div className="error-state">
        <h3>❌ Analysis Failed</h3>
        <p>{error}</p>
        <button onClick={() => setError(null)}>Try Again</button>
      </div>
    );
  }

  if (!analysis) {
    return (
      <div className="welcome-state">
        <h2>👋 Welcome to NSPRNPR</h2>
        <p>Select job description text on any page, then right-click and choose "Analyze with NSPRNPR"</p>
        <div className="quick-tips">
          <h3>Quick Tips:</h3>
          <ul>
            <li>Select the entire job description for best results</li>
            <li>Works on LinkedIn, Indeed, company sites, anywhere!</li>
            <li>Your responses are tailored to each specific job</li>
          </ul>
        </div>
      </div>
    );
  }

  return (
    <div className="sidepanel-container">
      {/* Header */}
      <div className="sidepanel-header">
        <h1>{analysis.jobTitle}</h1>
        <p className="company">{analysis.company}</p>
      </div>

      {/* Fit Score */}
      <FitAnalysis 
        fitScore={analysis.fitScore}
        strengths={analysis.strengths}
        challenges={analysis.challenges}
        dealBreakers={analysis.dealBreakers}
        recommendation={analysis.recommendation}
      />

      {/* Company Intel */}
      <CompanyIntel 
        company={analysis.company}
        recentNews={analysis.companyIntel.recentNews}
        funding={analysis.companyIntel.funding}
        culture={analysis.companyIntel.culture}
      />

      {/* Market Context */}
      <div className="market-context">
        <h3>📊 Market Intel</h3>
        <div className="intel-grid">
          <div className="intel-item">
            <span className="label">Estimated Salary</span>
            <span className="value">{analysis.salaryRange}</span>
          </div>
          <div className="intel-item">
            <span className="label">Applicants</span>
            <span className="value">{analysis.applicantCount || 'Unknown'}</span>
          </div>
          <div className="intel-item">
            <span className="label">Posted</span>
            <span className="value">{analysis.postedDate}</span>
          </div>
        </div>
      </div>

      {/* Generated Responses */}
      <div className="responses-section">
        <h3>📝 Your Tailored Responses</h3>
        <p className="section-hint">Click to copy, then paste into application</p>
        
        {analysis.responses.map(response => (
          <ResponseCard
            key={response.id}
            question={response.question}
            answer={response.answer}
            qualityScore={response.qualityScore}
            wordCount={response.wordCount}
            warnings={response.warnings}
            onCopy={() => copyToClipboard(response.answer)}
            onRegenerate={() => regenerateResponse(response.id)}
          />
        ))}
      </div>

      {/* Actions */}
      <div className="sidepanel-actions">
        <button className="btn-primary" onClick={() => trackApplication(analysis)}>
          Save & Track Application
        </button>
        <button className="btn-secondary" onClick={() => setAnalysis(null)}>
          Analyze Another Job
        </button>
      </div>
    </div>
  );
}

export default SidePanel;
```

---

### 5. Form Detection & Auto-Fill

```javascript
// content/content-script.js

// Domain classification
const JOB_BOARD_DOMAINS = [
  'linkedin.com',
  'indeed.com',
  'ziprecruiter.com',
  'glassdoor.com',
  'monster.com'
];

const ATS_DOMAINS = [
  'greenhouse.io',
  'lever.co',
  'myworkdayjobs.com',
  'bamboohr.com',
  'workable.com',
  'breezy.hr',
  'smartrecruiters.com',
  'icims.com',
  'taleo.net'
];

// Check if we should auto-fill on this domain
function canAutoFill() {
  const hostname = window.location.hostname;
  
  // Never auto-fill on job boards
  if (JOB_BOARD_DOMAINS.some(domain => hostname.includes(domain))) {
    return false;
  }
  
  // Always auto-fill on ATS platforms
  if (ATS_DOMAINS.some(domain => hostname.includes(domain))) {
    return true;
  }
  
  // Default: allow on company domains
  return true;
}

// Detect if page is an application form
function isApplicationForm() {
  const indicators = [
    // Form selectors
    'form[class*="application"]',
    'form[class*="job-apply"]',
    'form[class*="career"]',
    'form[action*="apply"]',
    
    // Common field combinations
    'input[name*="resume"]',
    'input[name*="first_name"] + input[name*="last_name"]',
    'textarea[placeholder*="why"]',
    'textarea[name*="cover"]',
    
    // ATS-specific
    '[data-qa="job-application"]',
    '.application-form',
    '#job-application-form'
  ];
  
  // Check for multiple indicators
  let matchCount = 0;
  for (const selector of indicators) {
    if (document.querySelector(selector)) {
      matchCount++;
    }
  }
  
  // Need at least 2 indicators to be confident
  return matchCount >= 2;
}

// Main detection on page load
if (canAutoFill() && isApplicationForm()) {
  showAutoFillPrompt();
}

// Show auto-fill banner
function showAutoFillPrompt() {
  // Don't show if already shown
  if (document.getElementById('nsprnpr-autofill-banner')) {
    return;
  }
  
  const banner = document.createElement('div');
  banner.id = 'nsprnpr-autofill-banner';
  banner.className = 'nsprnpr-banner';
  banner.innerHTML = `
    <div class="banner-content">
      <div class="banner-icon">✨</div>
      <div class="banner-text">
        <strong>NSPRNPR: Job Application Detected</strong>
        <p>Auto-fill with your tailored responses?</p>
        <p class="banner-hint">
          <span class="fit-badge">🟢 87% fit</span>
          <span class="field-count">12 fields detected</span>
          <span class="time-save">~30 min saved</span>
        </p>
      </div>
      <div class="banner-actions">
        <button id="nsprnpr-autofill-yes" class="btn-primary">
          Auto-Fill Application ✨
        </button>
        <button id="nsprnpr-autofill-no" class="btn-secondary">
          No Thanks
        </button>
      </div>
    </div>
  `;
  
  document.body.appendChild(banner);
  
  // Add styles
  injectStyles();
  
  // Handle button clicks
  document.getElementById('nsprnpr-autofill-yes').addEventListener('click', startAutoFill);
  document.getElementById('nsprnpr-autofill-no').addEventListener('click', () => {
    banner.remove();
  });
}

// Start auto-fill process
async function startAutoFill() {
  const banner = document.getElementById('nsprnpr-autofill-banner');
  
  // Change banner to progress mode
  banner.innerHTML = `
    <div class="banner-content">
      <div class="banner-icon">🔄</div>
      <div class="banner-text">
        <strong>Filling your application...</strong>
        <div class="progress-bar">
          <div class="progress-fill" id="nsprnpr-progress"></div>
        </div>
        <p class="progress-text" id="nsprnpr-progress-text">0/12 fields</p>
      </div>
    </div>
  `;
  
  try {
    // 1. Extract form fields
    const fields = await extractFormFields();
    
    // 2. Get auto-fill data from backend
    const autoFillData = await getAutoFillData(fields);
    
    // 3. Fill each field
    await fillFormFields(fields, autoFillData);
    
    // 4. Show success
    showSuccessMessage(fields.length, autoFillData.fieldsFilledCount);
    
  } catch (error) {
    console.error('Auto-fill error:', error);
    showErrorMessage(error.message);
  }
}

// Extract all form fields
async function extractFormFields() {
  const fields = [];
  
  // Text inputs
  document.querySelectorAll('input[type="text"], input[type="email"], input[type="tel"], input[type="url"]').forEach(input => {
    if (input.offsetParent !== null) { // Visible check
      fields.push({
        element: input,
        type: 'text',
        name: input.name,
        id: input.id,
        label: findLabelForInput(input),
        required: input.required,
        maxLength: input.maxLength > 0 ? input.maxLength : null,
        placeholder: input.placeholder
      });
    }
  });
  
  // Textareas (essay questions)
  document.querySelectorAll('textarea').forEach(textarea => {
    if (textarea.offsetParent !== null) {
      fields.push({
        element: textarea,
        type: 'textarea',
        name: textarea.name,
        id: textarea.id,
        label: findLabelForInput(textarea),
        required: textarea.required,
        maxLength: textarea.maxLength > 0 ? textarea.maxLength : null,
        placeholder: textarea.placeholder
      });
    }
  });
  
  // Select dropdowns
  document.querySelectorAll('select').forEach(select => {
    if (select.offsetParent !== null) {
      fields.push({
        element: select,
        type: 'select',
        name: select.name,
        id: select.id,
        label: findLabelForInput(select),
        required: select.required,
        options: Array.from(select.options).map(o => ({
          value: o.value,
          text: o.text
        }))
      });
    }
  });
  
  // File inputs (note: can't auto-fill for security)
  document.querySelectorAll('input[type="file"]').forEach(input => {
    if (input.offsetParent !== null) {
      fields.push({
        element: input,
        type: 'file',
        name: input.name,
        id: input.id,
        label: findLabelForInput(input),
        required: input.required,
        accept: input.accept,
        autoFillable: false // Can't auto-fill files
      });
    }
  });
  
  return fields;
}

// Find label for input element
function findLabelForInput(input) {
  // Method 1: Label with 'for' attribute
  if (input.id) {
    const label = document.querySelector(`label[for="${input.id}"]`);
    if (label) {
      return cleanLabelText(label.textContent);
    }
  }
  
  // Method 2: Parent label
  const parentLabel = input.closest('label');
  if (parentLabel) {
    return cleanLabelText(parentLabel.textContent);
  }
  
  // Method 3: Previous sibling
  let prev = input.previousElementSibling;
  let attempts = 0;
  while (prev && attempts < 3) {
    if (prev.tagName === 'LABEL') {
      return cleanLabelText(prev.textContent);
    }
    if (prev.textContent && prev.textContent.trim().length > 0) {
      return cleanLabelText(prev.textContent);
    }
    prev = prev.previousElementSibling;
    attempts++;
  }
  
  // Method 4: Aria-label
  if (input.getAttribute('aria-label')) {
    return input.getAttribute('aria-label');
  }
  
  // Method 5: Placeholder
  if (input.placeholder) {
    return input.placeholder;
  }
  
  // Method 6: Name attribute
  if (input.name) {
    return input.name.replace(/[_-]/g, ' ').replace(/([A-Z])/g, ' $1').trim();
  }
  
  return 'Unknown field';
}

function cleanLabelText(text) {
  return text
    .replace(/\*/g, '') // Remove asterisks
    .replace(/\(required\)/gi, '') // Remove "(required)"
    .replace(/\(optional\)/gi, '') // Remove "(optional)"
    .trim();
}

// Get auto-fill data from backend
async function getAutoFillData(fields) {
  // Get job context (URL, page title, etc.)
  const jobContext = {
    url: window.location.href,
    title: document.title,
    company: extractCompanyName()
  };
  
  // Prepare field data for backend
  const fieldData = fields.map(f => ({
    label: f.label,
    type: f.type,
    name: f.name,
    required: f.required,
    maxLength: f.maxLength,
    options: f.options
  }));
  
  // Call backend API
  const response = await fetch('https://api.nsprnpr.com/api/autofill-data', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${await getAuthToken()}`
    },
    body: JSON.stringify({
      jobContext,
      fields: fieldData
    })
  });
  
  if (!response.ok) {
    throw new Error('Failed to get auto-fill data');
  }
  
  return await response.json();
}

// Fill form fields with data
async function fillFormFields(fields, autoFillData) {
  const responses = autoFillData.responses;
  let filledCount = 0;
  
  for (let i = 0; i < fields.length; i++) {
    const field = fields[i];
    
    // Skip non-auto-fillable fields
    if (field.autoFillable === false) {
      continue;
    }
    
    // Find matching response
    const response = findMatchingResponse(field, responses);
    
    if (!response) {
      console.log('No response found for field:', field.label);
      continue;
    }
    
    // Fill based on type
    try {
      switch (field.type) {
        case 'text':
        case 'email':
        case 'tel':
        case 'url':
          await fillTextInput(field.element, response.value);
          break;
          
        case 'textarea':
          await fillTextarea(field.element, response.value, field.maxLength);
          break;
          
        case 'select':
          await fillSelect(field.element, response.value, field.options);
          break;
      }
      
      // Visual feedback
      field.element.classList.add('nsprnpr-filled');
      field.element.style.borderColor = '#10b981';
      field.element.style.borderWidth = '2px';
      
      filledCount++;
      updateProgress(filledCount, fields.length);
      
      // Small delay for smooth animation
      await sleep(100);
      
    } catch (error) {
      console.error('Error filling field:', field.label, error);
    }
  }
  
  return filledCount;
}

// Fill text input
async function fillTextInput(element, value) {
  element.value = value;
  
  // Trigger events for frameworks (React, Vue, etc.)
  element.dispatchEvent(new Event('input', { bubbles: true }));
  element.dispatchEvent(new Event('change', { bubbles: true }));
  element.dispatchEvent(new Event('blur', { bubbles: true }));
}

// Fill textarea with character limit respect
async function fillTextarea(element, value, maxLength) {
  let finalValue = value;
  
  // Truncate if exceeds limit
  if (maxLength && value.length > maxLength) {
    finalValue = value.substring(0, maxLength - 3) + '...';
  }
  
  element.value = finalValue;
  
  // Trigger events
  element.dispatchEvent(new Event('input', { bubbles: true }));
  element.dispatchEvent(new Event('change', { bubbles: true }));
  element.dispatchEvent(new Event('blur', { bubbles: true }));
}

// Fill select dropdown
async function fillSelect(element, value, options) {
  // Try exact match first
  let matchedOption = options.find(opt => 
    opt.value.toLowerCase() === value.toLowerCase() ||
    opt.text.toLowerCase() === value.toLowerCase()
  );
  
  // Try partial match
  if (!matchedOption) {
    matchedOption = options.find(opt =>
      opt.text.toLowerCase().includes(value.toLowerCase()) ||
      value.toLowerCase().includes(opt.text.toLowerCase())
    );
  }
  
  if (matchedOption) {
    element.value = matchedOption.value;
    element.dispatchEvent(new Event('change', { bubbles: true }));
  }
}

// Find matching response for field
function findMatchingResponse(field, responses) {
  // 1. Exact label match
  let match = responses.find(r => 
    r.fieldLabel.toLowerCase() === field.label.toLowerCase()
  );
  if (match) return match;
  
  // 2. Semantic matching with common patterns
  const patterns = {
    first_name: ['first', 'given', 'forename'],
    last_name: ['last', 'surname', 'family'],
    email: ['email', 'e-mail', 'mail'],
    phone: ['phone', 'mobile', 'tel', 'cell'],
    linkedin: ['linkedin', 'profile'],
    github: ['github', 'git'],
    portfolio: ['portfolio', 'website', 'site'],
    why_company: ['why', 'interest', 'join', 'motivat'],
    achievement: ['achievement', 'accomplishment', 'proud', 'success'],
    experience: ['experience', 'background', 'history'],
    skills: ['skill', 'proficien', 'expert'],
    salary: ['salary', 'compensation', 'expect', 'range'],
    start_date: ['start', 'available', 'when'],
    location: ['location', 'where', 'city']
  };
  
  const fieldLower = field.label.toLowerCase();
  
  for (const [type, keywords] of Object.entries(patterns)) {
    if (keywords.some(kw => fieldLower.includes(kw))) {
      match = responses.find(r => r.fieldType === type);
      if (match) return match;
    }
  }
  
  // 3. Fuzzy string similarity (Levenshtein distance)
  let bestMatch = null;
  let bestScore = 0;
  
  for (const response of responses) {
    const similarity = calculateSimilarity(field.label, response.fieldLabel);
    if (similarity > bestScore && similarity > 0.6) {
      bestScore = similarity;
      bestMatch = response;
    }
  }
  
  return bestMatch;
}

// Calculate string similarity (0-1)
function calculateSimilarity(str1, str2) {
  const longer = str1.length > str2.length ? str1 : str2;
  const shorter = str1.length > str2.length ? str2 : str1;
  
  if (longer.length === 0) return 1.0;
  
  const editDistance = levenshteinDistance(longer.toLowerCase(), shorter.toLowerCase());
  return (longer.length - editDistance) / longer.length;
}

function levenshteinDistance(str1, str2) {
  const matrix = [];
  
  for (let i = 0; i <= str2.length; i++) {
    matrix[i] = [i];
  }
  
  for (let j = 0; j <= str1.length; j++) {
    matrix[0][j] = j;
  }
  
  for (let i = 1; i <= str2.length; i++) {
    for (let j = 1; j <= str1.length; j++) {
      if (str2.charAt(i - 1) === str1.charAt(j - 1)) {
        matrix[i][j] = matrix[i - 1][j - 1];
      } else {
        matrix[i][j] = Math.min(
          matrix[i - 1][j - 1] + 1,
          matrix[i][j - 1] + 1,
          matrix[i - 1][j] + 1
        );
      }
    }
  }
  
  return matrix[str2.length][str1.length];
}

// Update progress bar
function updateProgress(current, total) {
  const progress = document.getElementById('nsprnpr-progress');
  const text = document.getElementById('nsprnpr-progress-text');
  
  if (progress && text) {
    const percentage = (current / total) * 100;
    progress.style.width = `${percentage}%`;
    text.textContent = `${current}/${total} fields`;
  }
}

// Show success message
function showSuccessMessage(totalFields, filledFields) {
  const banner = document.getElementById('nsprnpr-autofill-banner');
  const manualFields = totalFields - filledFields;
  
  banner.innerHTML = `
    <div class="banner-content success">
      <div class="banner-icon">✅</div>
      <div class="banner-text">
        <strong>Application Auto-Filled!</strong>
        <p>${filledFields} of ${totalFields} fields completed</p>
        
        ${manualFields > 0 ? `
          <div class="manual-fields">
            <strong>📋 Still Need Your Action:</strong>
            <ul>
              ${manualFields > 0 ? '<li>Upload resume (required)</li>' : ''}
              <li>Review all filled responses</li>
              <li>Verify contact information</li>
            </ul>
          </div>
        ` : ''}
        
        <div class="reminder">
          <strong>⚠️ Before Submitting:</strong>
          <ul>
            <li>Double-check salary expectations</li>
            <li>Verify all responses sound like you</li>
            <li>Review for any errors</li>
          </ul>
        </div>
      </div>
      <div class="banner-actions">
        <button id="nsprnpr-close-banner" class="btn-primary">
          Got it! ✓
        </button>
        <button id="nsprnpr-track-app" class="btn-secondary">
          Track Application
        </button>
      </div>
    </div>
  `;
  
  // Scroll to top so user sees banner
  window.scrollTo({ top: 0, behavior: 'smooth' });
  
  // Handle buttons
  document.getElementById('nsprnpr-close-banner').addEventListener('click', () => {
    banner.classList.add('minimized');
  });
  
  document.getElementById('nsprnpr-track-app').addEventListener('click', () => {
    trackApplication();
  });
}

// Utility: sleep
function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

// Inject CSS styles
function injectStyles() {
  if (document.getElementById('nsprnpr-styles')) return;
  
  const style = document.createElement('style');
  style.id = 'nsprnpr-styles';
  style.textContent = `
    .nsprnpr-banner {
      position: fixed;
      top: 20px;
      right: 20px;
      background: white;
      border: 2px solid #0066CC;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
      z-index: 999999;
      max-width: 450px;
      animation: slideInRight 0.3s ease;
    }
    
    .nsprnpr-banner.minimized {
      transform: translateX(calc(100% + 20px));
      transition: transform 0.3s ease;
    }
    
    @keyframes slideInRight {
      from {
        transform: translateX(calc(100% + 20px));
        opacity: 0;
      }
      to {
        transform: translateX(0);
        opacity: 1;
      }
    }
    
    .banner-content {
      display: flex;
      gap: 16px;
      align-items: flex-start;
    }
    
    .banner-icon {
      font-size: 32px;
      flex-shrink: 0;
    }
    
    .banner-text {
      flex: 1;
    }
    
    .banner-text strong {
      display: block;
      font-size: 16px;
      margin-bottom: 4px;
      color: #111827;
    }
    
    .banner-text p {
      margin: 4px 0;
      font-size: 14px;
      color: #4B5563;
    }
    
    .banner-hint {
      display: flex;
      gap: 12px;
      margin-top: 8px;
      font-size: 12px;
    }
    
    .fit-badge {
      background: #d4f4dd;
      color: #0e6027;
      padding: 2px 8px;
      border-radius: 12px;
      font-weight: 600;
    }
    
    .field-count, .time-save {
      color: #6B7280;
    }
    
    .banner-actions {
      display: flex;
      gap: 8px;
      margin-top: 12px;
    }
    
    .btn-primary {
      background: #0066CC;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
      font-size: 14px;
      transition: background 0.2s;
    }
    
    .btn-primary:hover {
      background: #0052A3;
    }
    
    .btn-secondary {
      background: white;
      color: #4B5563;
      border: 1px solid #D1D5DB;
      padding: 10px 20px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
      font-size: 14px;
      transition: all 0.2s;
    }
    
    .btn-secondary:hover {
      background: #F3F4F6;
      border-color: #9CA3AF;
    }
    
    .progress-bar {
      width: 100%;
      height: 8px;
      background: #E5E7EB;
      border-radius: 4px;
      margin: 12px 0 8px 0;
      overflow: hidden;
    }
    
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #0066CC, #00A86B);
      border-radius: 4px;
      transition: width 0.3s ease;
      width: 0%;
    }
    
    .progress-text {
      font-size: 12px;
      color: #6B7280;
      text-align: center;
    }
    
    .manual-fields {
      background: #FFF3CD;
      border: 1px solid #FDB022;
      border-radius: 8px;
      padding: 12px;
      margin: 12px 0;
    }
    
    .manual-fields strong {
      color: #856404;
      font-size: 14px;
    }
    
    .manual-fields ul {
      margin: 8px 0 0 20px;
      padding: 0;
      font-size: 13px;
      color: #856404;
    }
    
    .reminder {
      background: #F3F4F6;
      border-radius: 8px;
      padding: 12px;
      margin-top: 12px;
    }
    
    .reminder strong {
      color: #1F2937;
      font-size: 14px;
    }
    
    .reminder ul {
      margin: 8px 0 0 20px;
      padding: 0;
      font-size: 13px;
      color: #4B5563;
    }
    
    .nsprnpr-filled {
      animation: highlightField 0.5s ease;
    }
    
    @keyframes highlightField {
      0% {
        background: #d4f4dd;
      }
      100% {
        background: transparent;
      }
    }
  `;
  
  document.head.appendChild(style);
}
```

---

### 6. Backend API Endpoints

#### POST /api/analyze-job

```typescript
// pages/api/analyze-job.ts
import type { NextApiRequest, NextApiResponse } from 'next';
import Anthropic from '@anthropic-ai/sdk';
import { getUserProfile } from '@/lib/db';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});

interface AnalyzeJobRequest {
  jobDescription: string;
  sourceUrl: string;
  userProfile?: any;
  userId: string;
}

interface AnalyzeJobResponse {
  jobTitle: string;
  company: string;
  location: string;
  fitScore: number;
  strengths: string[];
  challenges: string[];
  dealBreakers: string[];
  recommendation: 'apply' | 'review' | 'skip';
  reasoning: string;
  responses: Array<{
    id: string;
    question: string;
    answer: string;
    qualityScore: number;
    wordCount: number;
    warnings: string[];
  }>;
  companyIntel: {
    recentNews: Array<{
      title: string;
      date: string;
      source: string;
      summary: string;
    }>;
    funding: any;
    culture: string[];
  };
  salaryRange: string;
  applicantCount: string;
  postedDate: string;
}

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<AnalyzeJobResponse | { error: string }>
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  try {
    const { jobDescription, sourceUrl, userId }: AnalyzeJobRequest = req.body;

    // Get user profile from database
    const userProfile = await getUserProfile(userId);

    // Build comprehensive analysis prompt
    const analysisPrompt = `
You are an expert career advisor analyzing job fit and generating tailored application responses.

USER PROFILE:
${JSON.stringify(userProfile, null, 2)}

JOB POSTING:
${jobDescription}

Source URL: ${sourceUrl}

TASK 1: Analyze job fit
Provide detailed analysis:
1. Extract job title, company, location
2. Calculate fit score (0-100) based on:
   - Years of experience match
   - Skills alignment
   - Industry background
   - Education requirements
   - Location/remote preferences
3. List specific strengths (what user has that matches)
4. List challenges (potential concerns)
5. Identify deal-breakers (critical mismatches)
6. Provide recommendation: apply/review/skip
7. Explain reasoning

TASK 2: Generate tailored responses
Create responses for common application questions:
1. "Why do you want to work here?" (200-300 words)
2. "What is your biggest professional achievement?" (200-250 words)
3. "Why are you a good fit for this role?" (150-200 words)
4. "What are your salary expectations?" (50-75 words)

For each response:
- Use user's actual experience and accomplishments
- Reference the specific company and role
- Incorporate recent company news if relevant
- Sound authentic, not AI-generated
- Avoid clichés
- Include metrics and specifics
- Rate quality 0-100
- Note any warnings

TASK 3: Company research
Find recent news, funding info, and culture notes about the company.

Return structured JSON with all information.
`;

    // Call Claude API with web search for company research
    const message = await anthropic.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 4000,
      tools: [
        {
          type: 'web_search_20250305',
          name: 'web_search'
        }
      ],
      messages: [
        {
          role: 'user',
          content: analysisPrompt
        }
      ]
    });

    // Parse response
    const analysisText = message.content
      .filter(block => block.type === 'text')
      .map(block => block.text)
      .join('\n');

    const analysis = JSON.parse(analysisText);

    // Add metadata
    analysis.analyzedAt = new Date().toISOString();
    analysis.userId = userId;

    // Cache result
    await cacheAnalysis(userId, analysis);

    return res.status(200).json(analysis);

  } catch (error) {
    console.error('Analysis error:', error);
    return res.status(500).json({ 
      error: error.message || 'Failed to analyze job' 
    });
  }
}
```

#### POST /api/autofill-data

```typescript
// pages/api/autofill-data.ts
import type { NextApiRequest, NextApiResponse } from 'next';
import Anthropic from '@anthropic-ai/sdk';
import { getUserProfile } from '@/lib/db';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});

interface AutoFillRequest {
  jobContext: {
    url: string;
    title: string;
    company: string;
  };
  fields: Array<{
    label: string;
    type: string;
    name: string;
    required: boolean;
    maxLength?: number;
    options?: Array<{ value: string; text: string }>;
  }>;
  userId: string;
}

interface AutoFillResponse {
  responses: Array<{
    fieldLabel: string;
    fieldType: string;
    value: string;
  }>;
  jobTitle: string;
  company: string;
  fitScore: number;
  fieldsFilledCount: number;
}

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<AutoFillResponse | { error: string }>
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  try {
    const { jobContext, fields, userId }: AutoFillRequest = req.body;

    // Get user profile
    const userProfile = await getUserProfile(userId);

    // Check if we have cached analysis for this job
    const cachedAnalysis = await getCachedAnalysis(userId, jobContext.url);

    let jobAnalysis;
    if (cachedAnalysis) {
      jobAnalysis = cachedAnalysis;
    } else {
      // Fetch job description from URL
      const jobDescription = await fetchJobDescription(jobContext.url);
      
      // Analyze job quickly
      jobAnalysis = await quickAnalyzeJob(jobDescription, userProfile);
    }

    // Generate responses for specific fields
    const fieldResponses = await generateFieldResponses(
      fields,
      userProfile,
      jobAnalysis
    );

    return res.status(200).json({
      responses: fieldResponses,
      jobTitle: jobAnalysis.jobTitle,
      company: jobAnalysis.company,
      fitScore: jobAnalysis.fitScore,
      fieldsFilledCount: fieldResponses.length
    });

  } catch (error) {
    console.error('Auto-fill error:', error);
    return res.status(500).json({ 
      error: error.message || 'Failed to generate auto-fill data' 
    });
  }
}

async function generateFieldResponses(fields, userProfile, jobAnalysis) {
  const responses = [];

  // Standard fields from user profile
  const standardFields = {
    first_name: userProfile.firstName,
    last_name: userProfile.lastName,
    email: userProfile.email,
    phone: userProfile.phone,
    linkedin: userProfile.linkedinUrl,
    github: userProfile.githubUrl,
    portfolio: userProfile.portfolioUrl,
    location: userProfile.location
  };

  for (const field of fields) {
    // Check if it's a standard field
    const fieldType = detectFieldType(field.label);
    
    if (fieldType && standardFields[fieldType]) {
      responses.push({
        fieldLabel: field.label,
        fieldType: fieldType,
        value: standardFields[fieldType]
      });
      continue;
    }

    // For essay questions, generate AI response
    if (field.type === 'textarea') {
      const response = await generateEssayResponse(
        field,
        userProfile,
        jobAnalysis
      );
      responses.push(response);
    }

    // For select fields, try to match
    if (field.type === 'select' && field.options) {
      const response = matchSelectOption(field, userProfile);
      if (response) {
        responses.push(response);
      }
    }
  }

  return responses;
}

async function generateEssayResponse(field, userProfile, jobAnalysis) {
  // Check answer bank first
  const savedAnswer = await findSimilarAnswerInBank(
    field.label,
    userProfile.userId
  );

  if (savedAnswer) {
    // Adapt saved answer to this specific job
    const adapted = await adaptAnswer(savedAnswer, jobAnalysis);
    return {
      fieldLabel: field.label,
      fieldType: 'essay',
      value: adapted
    };
  }

  // Generate new response
  const prompt = `
Generate a tailored response for this application question.

QUESTION: "${field.label}"
${field.maxLength ? `Max length: ${field.maxLength} characters` : ''}

USER PROFILE:
${JSON.stringify(userProfile)}

JOB CONTEXT:
${JSON.stringify(jobAnalysis)}

Requirements:
- Sound authentic and personal
- Use specific examples from user's background
- Reference this specific company and role
- Stay within character limit
- Avoid clichés and AI-sounding language

Return only the response text, no metadata.
`;

  const message = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1000,
    messages: [{ role: 'user', content: prompt }]
  });

  const responseText = message.content[0].text;

  return {
    fieldLabel: field.label,
    fieldType: 'essay',
    value: responseText
  };
}

function detectFieldType(label: string): string | null {
  const lower = label.toLowerCase();
  
  const patterns = {
    first_name: ['first', 'given', 'forename'],
    last_name: ['last', 'surname', 'family'],
    email: ['email', 'e-mail'],
    phone: ['phone', 'mobile', 'tel', 'cell'],
    linkedin: ['linkedin'],
    github: ['github', 'git'],
    portfolio: ['portfolio', 'website', 'personal site'],
    location: ['location', 'city', 'where']
  };

  for (const [type, keywords] of Object.entries(patterns)) {
    if (keywords.some(kw => lower.includes(kw))) {
      return type;
    }
  }

  return null;
}
```

---

### 7. Database Schema

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  subscription_tier TEXT DEFAULT 'free', -- free, pro
  monthly_usage INT DEFAULT 0,
  monthly_limit INT DEFAULT 20
);

-- User profiles
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  
  -- Basic info
  first_name TEXT,
  last_name TEXT,
  email TEXT,
  phone TEXT,
  location TEXT,
  
  -- Professional info
  years_experience INT,
  current_title TEXT,
  target_roles TEXT[],
  
  -- Resume
  resume_text TEXT,
  resume_url TEXT,
  
  -- Skills
  skills TEXT[],
  industries TEXT[],
  
  -- Links
  linkedin_url TEXT,
  github_url TEXT,
  portfolio_url TEXT,
  
  -- Preferences
  remote_preference TEXT, -- remote, hybrid, onsite, flexible
  salary_min INT,
  salary_max INT,
  preferred_locations TEXT[],
  
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Answer bank (reusable responses)
CREATE TABLE answer_bank (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  question_text TEXT NOT NULL,
  answer_text TEXT NOT NULL,
  quality_score INT,
  times_used INT DEFAULT 0,
  last_used_at TIMESTAMP,
  tags TEXT[],
  created_at TIMESTAMP DEFAULT NOW()
);

-- Applications tracking
CREATE TABLE applications (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  
  -- Job details
  job_title TEXT NOT NULL,
  company TEXT NOT NULL,
  location TEXT,
  job_url TEXT,
  source_platform TEXT, -- linkedin, indeed, company_site, etc.
  
  -- Analysis
  fit_score INT,
  fit_analysis JSONB,
  
  -- Application
  applied_at TIMESTAMP DEFAULT NOW(),
  application_method TEXT, -- manual, auto-fill
  status TEXT DEFAULT 'submitted', -- submitted, interview, offer, rejected, withdrawn
  
  -- Responses used
  responses_used JSONB,
  
  -- Follow-up
  follow_up_date DATE,
  notes TEXT,
  
  -- Timeline
  status_history JSONB,
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Fit analysis cache
CREATE TABLE fit_analysis_cache (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  job_url TEXT NOT NULL,
  job_description_hash TEXT,
  
  -- Cached data
  fit_score INT,
  analysis JSONB,
  
  -- Cache metadata
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  
  UNIQUE(user_id, job_url)
);

-- Usage tracking (for rate limiting)
CREATE TABLE usage_tracking (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  action TEXT NOT NULL, -- analyze, autofill, regenerate
  timestamp TIMESTAMP DEFAULT NOW(),
  metadata JSONB
);

-- Indexes
CREATE INDEX idx_applications_user_status ON applications(user_id, status);
CREATE INDEX idx_applications_applied_at ON applications(applied_at DESC);
CREATE INDEX idx_answer_bank_user ON answer_bank(user_id);
CREATE INDEX idx_fit_cache_user_url ON fit_analysis_cache(user_id, job_url);
CREATE INDEX idx_fit_cache_expires ON fit_analysis_cache(expires_at);
CREATE INDEX idx_usage_user_timestamp ON usage_tracking(user_id, timestamp DESC);
```

---

## 📊 Key Features & Requirements

### Must-Have Features (MVP - 12 Weeks)

#### Mode 1: Analysis (Weeks 1-6)
1. ✅ **Context menu integration** - Right-click on selected text
2. ✅ **Side panel UI** - Clean, responsive interface
3. ✅ **Fit scoring** - 0-100 score with detailed breakdown
4. ✅ **Strengths/challenges analysis** - Specific, actionable insights
5. ✅ **Company research** - Recent news, funding, culture
6. ✅ **Response generation** - 4-6 tailored responses per job
7. ✅ **Quality scores** - Per-response quality rating
8. ✅ **Copy to clipboard** - One-click copy
9. ✅ **Regenerate responses** - Improve individual answers
10. ✅ **Answer bank** - Save and reuse successful responses

#### Mode 2: Auto-Fill (Weeks 7-12)
1. ✅ **Form detection** - Automatically detect application forms
2. ✅ **Domain filtering** - Only auto-fill on safe domains
3. ✅ **Field extraction** - Identify all form fields and labels
4. ✅ **Smart matching** - Match questions to responses semantically
5. ✅ **Auto-fill execution** - Fill all fields with user consent
6. ✅ **Progress indicators** - Show filling progress
7. ✅ **Visual feedback** - Highlight filled fields
8. ✅ **Manual field warnings** - Alert for files/special fields
9. ✅ **Review prompt** - Remind user to review before submit
10. ✅ **Character limit respect** - Truncate if necessary

#### Supporting Features
1. ✅ **User profile management** - Resume, skills, preferences
2. ✅ **Application tracking** - Dashboard of all applications
3. ✅ **Status updates** - Track interview stages
4. ✅ **Analytics** - Success rate, avg fit score, trends
5. ✅ **Caching** - Fast repeat analyses (7-day expiry)

---

## 🚀 Development Timeline (12 Weeks)

### Phase 1: Foundation (Weeks 1-2)
**Focus:** Backend infrastructure + API setup

**Week 1:**
- ✅ Set up Next.js project structure
- ✅ Configure Supabase database
- ✅ Implement database schema
- ✅ Set up authentication (Supabase Auth)
- ✅ Create basic API routes

**Week 2:**
- ✅ Integrate Claude API
- ✅ Build POST /api/analyze-job endpoint
- ✅ Test fit scoring with real job postings
- ✅ Optimize prompts for quality
- ✅ Implement caching layer

**Deliverable:** Working backend that analyzes jobs

---

### Phase 2: Analysis Mode (Weeks 3-6)
**Focus:** Chrome extension with side panel analysis

**Week 3:**
- ✅ Initialize Chrome extension project
- ✅ Configure manifest.json
- ✅ Implement context menu
- ✅ Set up side panel structure
- ✅ Create basic React app for side panel

**Week 4:**
- ✅ Build side panel UI components
  - FitAnalysis component
  - ResponseCard component
  - CompanyIntel component
- ✅ Implement copy to clipboard
- ✅ Add loading states
- ✅ Handle errors gracefully

**Week 5:**
- ✅ Build answer bank system
- ✅ Implement response regeneration
- ✅ Add edit capability
- ✅ Create user profile management UI
- ✅ Implement local caching

**Week 6:**
- ✅ Build application tracker
- ✅ Create dashboard view
- ✅ Add analytics/statistics
- ✅ Polish UI/UX
- ✅ End-to-end testing

**Deliverable:** Working extension with full analysis mode

---

### Phase 3: Auto-Fill Mode (Weeks 7-10)
**Focus:** Intelligent form filling on company sites

**Week 7:**
- ✅ Implement form detection logic
- ✅ Build domain filtering system
- ✅ Create auto-fill banner UI
- ✅ Test on major ATS platforms (Greenhouse, Lever, Workday)

**Week 8:**
- ✅ Build field extraction system
- ✅ Implement label finding algorithm
- ✅ Create semantic matching logic
- ✅ Test matching accuracy

**Week 9:**
- ✅ Build auto-fill execution
- ✅ Implement progress indicators
- ✅ Add visual feedback (green borders, etc.)
- ✅ Handle edge cases (hidden fields, dynamic forms)

**Week 10:**
- ✅ Create POST /api/autofill-data endpoint
- ✅ Implement field response generation
- ✅ Add character limit handling
- ✅ Build success/error modals
- ✅ Comprehensive testing on multiple sites

**Deliverable:** Working auto-fill mode on company sites

---

### Phase 4: Polish & Launch (Weeks 11-12)
**Focus:** Refinement, testing, deployment

**Week 11:**
- ✅ UI/UX polish across all components
- ✅ Add animations and transitions
- ✅ Build onboarding flow
- ✅ Create settings panel
- ✅ Write help documentation
- ✅ Add keyboard shortcuts

**Week 12:**
- ✅ Comprehensive end-to-end testing
- ✅ Fix critical bugs
- ✅ Performance optimization
- ✅ Prepare Chrome Web Store listing
  - Screenshots
  - Description
  - Privacy policy
  - Demo video
- ✅ Submit to Chrome Web Store
- ✅ Deploy backend to production

**Deliverable:** Production-ready extension live on Chrome Web Store

---

## 💰 Business Model

### Pricing Tiers

**Free Tier:**
- 20 job analyses per month
- Basic fit scoring
- Standard response generation (4 questions)
- Application tracking (10 applications)
- Manual copy/paste only

**Pro Tier - $25/month:**
- ✅ **Unlimited** job analyses
- ✅ Advanced fit scoring with company research
- ✅ Premium response generation (6+ questions)
- ✅ Unlimited application tracking
- ✅ **Auto-fill on company sites** (the killer feature)
- ✅ Unlimited answer bank
- ✅ Advanced analytics
- ✅ Response regeneration (unlimited)
- ✅ Priority support

**Pro Annual - $240/year ($20/month):**
- ✅ All Pro features
- ✅ Save $60/year (2 months free)
- ✅ Early access to new features

---

### Revenue Projections

**Conservative Scenario:**

| Month | Free Users | Pro Users | MRR | Notes |
|-------|------------|-----------|-----|-------|
| 1-2 | 50 | 0 | $0 | Beta testing |
| 3 | 200 | 10 | $250 | Soft launch |
| 4 | 400 | 30 | $750 | Product Hunt launch |
| 5 | 700 | 60 | $1,500 | Word of mouth |
| 6 | 1,000 | 100 | $2,500 | Content marketing |
| 7 | 1,500 | 150 | $3,750 | Partnerships |
| 8 | 2,000 | 220 | $5,500 | LinkedIn ads |
| 9 | 2,500 | 300 | $7,500 | Referral program |
| 10 | 3,000 | 380 | $9,500 | Community growth |
| 11 | 3,500 | 450 | $11,250 | Career coaches |
| 12 | 4,000 | 500 | $12,500 | **Target achieved!** |

**Key Assumptions:**
- 10-15% free-to-paid conversion (conservative)
- 5% monthly churn (industry average)
- 25% month-over-month user growth
- $25/month pricing point

**Break-even:** Month 7 (~200 pro users)

---

### Cost Structure

**Fixed Costs (Monthly):**
- Backend hosting (Vercel Pro): $20
- Database (Supabase Pro): $25
- Domain + SSL: $10
- Email service (Resend): $10
- Analytics (PostHog): $0 (free tier)
- **Total Fixed: $65/month**

**Variable Costs (Per User):**
- Claude API:
  - Fit analysis: ~$0.015 per job (input: 3K tokens, output: 2K tokens)
  - Response generation: included in above
  - Company research (web search): ~$0.005 per job
  - **Average user (20 analyses): $0.40/month**
  - **Heavy user (100+ analyses): $2.00/month**
  
**At 500 Pro Users:**
- Fixed: $65
- Variable (avg 50 analyses/user): $1,250
- **Total Costs: $1,315/month**
- **Revenue: $12,500/month**
- **Profit: $11,185/month**
- **Margin: 89.5%**

**Very healthy margins!** 💰

---

## 📈 Success Metrics

### Product KPIs

**Engagement:**
- DAU/MAU ratio: Target 40%+ (daily/monthly active users)
- Analyses per user per month: Target 15-25
- Auto-fills per user per month: Target 8-12
- Time saved per application: Target 35+ minutes

**Quality:**
- Response quality score: Target 85/100 average
- Fit score accuracy: Target 85%+ correlation with interview rate
- Auto-fill success rate: Target 90%+ (fields filled correctly)
- User satisfaction (NPS): Target 50+

**Conversion:**
- Free → Pro conversion: Target 12% after 30 days
- Trial → Paid (if we add trials): Target 25%
- Interview rate improvement: Target 2-3x baseline
- User retention (monthly): Target 85%+

### Business KPIs

**Growth:**
- Monthly user growth: Target 25%+
- MRR growth: Target 30%+
- Organic growth %: Target 70%+ (vs paid)
- Viral coefficient: Target 0.3+ (referrals per user)

**Revenue:**
- MRR: Target $10K by month 12
- ARPU (Average Revenue Per User): $25/month
- LTV (Lifetime Value): Target $300+ (12+ months)
- CAC (Customer Acquisition Cost): Target <$15
- LTV:CAC ratio: Target >20:1

**Retention:**
- Monthly churn: Target <7%
- Reason for cancellation: Track and address
- Re-activation rate: Target 15%+

---

## 🎯 Go-to-Market Strategy

### Launch Plan

#### Phase 1: Beta Launch (Week 11-12)
**Goal:** 50 beta testers, gather feedback

**Tactics:**
- Personal network outreach
- Post in r/jobs, r/cscareerquestions
- LinkedIn post with demo video
- Invite-only beta program

**Success Criteria:**
- 50+ beta signups
- 10+ detailed feedback sessions
- 5+ testimonials
- No critical bugs

---

#### Phase 2: Public Launch (Month 3)
**Goal:** 200 free users, 10 pro users

**Tactics:**
- **Product Hunt launch** (aim for top 5)
  - Prepare makers + hunters outreach
  - Schedule for Tuesday-Thursday
  - Engage in comments actively
  
- **Reddit posts:**
  - r/jobs: "I built a tool to stop spray-and-pray"
  - r/cscareerquestions: Success story format
  - r/ProductManagement, r/sales, etc. (role-specific)
  
- **LinkedIn strategy:**
  - Personal story: "Why I built this"
  - Before/after comparison
  - Demo video (2 min)
  
- **Content:**
  - Blog post: "The death of spray-and-pray"
  - Guide: "How to write job applications that get interviews"

**Success Criteria:**
- 200+ free users
- 10+ pro users
- 4+ star Chrome Store rating
- Media mention (1+)

---

#### Phase 3: Growth (Month 4-6)
**Goal:** 1,000 free users, 100 pro users

**Tactics:**
- **Content marketing:**
  - Weekly blog posts (SEO-focused)
  - YouTube tutorials
  - LinkedIn posts with results
  - Twitter thread series
  
- **Partnerships:**
  - Career coaches (affiliate program)
  - University career centers
  - Bootcamps (referral deals)
  
- **Community building:**
  - Discord server
  - Weekly "office hours"
  - User success stories (social proof)
  
- **Paid ads (small budget):**
  - LinkedIn ads ($500/month)
  - Reddit ads ($200/month)
  - Target: CAC <$15

**Success Criteria:**
- 1,000+ free users
- 100+ pro users
- 10% conversion rate
- <$15 CAC

---

#### Phase 4: Scale (Month 7-12)
**Goal:** 4,000 free users, 500 pro users

**Tactics:**
- **Referral program:**
  - Give 1 month free for each referral
  - Track with unique codes
  
- **SEO dominance:**
  - Rank for "job application assistant"
  - Rank for "auto-fill job applications"
  - Long-tail keywords
  
- **PR outreach:**
  - Tech publications (TechCrunch, VentureBeat)
  - Career advice sites (The Muse, Career Contessa)
  - Podcasts (career, tech, productivity)
  
- **Advanced features:**
  - Interview prep module
  - Salary negotiation assistant
  - Cover letter generator

**Success Criteria:**
- 4,000+ free users
- 500+ pro users
- $12.5K MRR
- Self-sustaining growth

---

### Marketing Messages

**Primary Message:**
> "Stop spray-and-pray job applications. Get 3x more interviews with AI-powered applications that recruiters actually read."

**Key Value Props:**
1. **Time savings:** "45 minutes → 5 minutes per application"
2. **Quality improvement:** "Tailored responses that pass the 'did they research us?' test"
3. **Better outcomes:** "3x higher interview rate vs mass-applying"
4. **Smart filtering:** "Know your fit before wasting time applying"
5. **Universal:** "Works on any job site—LinkedIn, company pages, ATS platforms"

**Objection Handling:**

Q: "Is this ethical?"
A: "100% yes. You control everything—we just help you write better, faster. Every word is reviewed by you before submitting."

Q: "Will recruiters know I used AI?"
A: "No. Our responses are tailored to YOUR experience and sound like YOU wrote them. We avoid AI-sounding language."

Q: "What if I get caught?"
A: "There's nothing to catch. Using AI to write application responses is legal and common. We're just a better writing assistant."

Q: "Does it work on [specific site]?"
A: "Analysis works everywhere. Auto-fill works on company career pages (70%+ of applications). On LinkedIn/Indeed, you copy/paste manually."

---

## 🔒 Security & Privacy

### Data Protection

**Encryption:**
- All API calls over HTTPS (TLS 1.3)
- Database encryption at rest (Supabase default)
- User passwords hashed with bcrypt
- API keys stored in environment variables

**Data Storage:**
- Resume text stored encrypted
- Application responses stored in database
- No sensitive data (SSN, credit cards) stored
- Users can delete all data anytime

**Privacy Policy Highlights:**
1. We analyze job descriptions to help users
2. We store user profiles and application history
3. We send data to Claude API for analysis
4. We don't sell user data to third parties
5. We don't share data with employers
6. Anonymous usage analytics (opt-out available)

### Claude API Usage

**Anthropic's Terms:**
- Data not used for training (commercial terms)
- Data deleted after 90 days
- SOC 2 Type II compliant
- GDPR compliant

**Our Practices:**
- Minimal data sent to Claude
- No PII sent unnecessarily
- User can opt out of cloud features
- Local caching reduces API calls

---

## 🐛 Known Limitations & Future Work

### Current Limitations

#### Technical:
1. **Chrome only** - Safari/Firefox not supported (MVP)
2. **English only** - Multi-language support later
3. **No auto-fill on job boards** - Legal constraints
4. **File uploads manual** - Security restrictions prevent auto-upload
5. **Rate limits** - Free tier capped at 20 analyses/month

#### Product:
1. **Not a job search tool** - Doesn't find jobs for users
2. **No auto-submit** - User must review and click submit
3. **Requires good input** - Quality depends on accurate user profile
4. **May miss some forms** - Edge cases in form detection

---

### Future Enhancements (Post-MVP)

#### Phase 2 (Months 13-18):
- 📧 **Email follow-up templates** - Auto-generated follow-up emails
- 🎤 **Interview prep** - Common questions for role + company
- 💼 **Cover letter generator** - Tailored cover letters
- 📊 **Advanced analytics** - Success patterns, A/B testing
- 🌐 **Multi-language** - Spanish, French, German

#### Phase 3 (Months 19-24):
- 🤝 **Referral finder** - Identify mutual connections
- 💰 **Salary negotiation** - Coaching and email templates
- 📱 **Mobile app** - iOS/Android versions
- 🔗 **LinkedIn integration** - Direct LinkedIn Easy Apply support (if ToS allows)
- 🏢 **Team plans** - For career coaches, universities

#### Moonshot Ideas:
- AI mock interviews with feedback
- Application tracking with recruiter insights
- Job recommendation engine
- Company culture fit analysis
- Automated portfolio creation

---

## 📚 Developer Resources

### Required Tools & Services

**Development:**
- Node.js 18+
- npm or pnpm
- Chrome browser (for extension development)
- VS Code (recommended)
- Git

**APIs & Services:**
- Anthropic API key (Claude)
- Supabase account (database + auth)
- Vercel account (hosting)
- Chrome Web Store developer account ($5 one-time)

**Optional:**
- PostHog (analytics)
- Sentry (error tracking)
- Resend (email service)

---

### Documentation Links

**Core Technologies:**
- Chrome Extensions: https://developer.chrome.com/docs/extensions/
- Side Panel API: https://developer.chrome.com/docs/extensions/reference/api/sidePanel
- Context Menus: https://developer.chrome.com/docs/extensions/reference/api/contextMenus

**APIs:**
- Claude API: https://docs.anthropic.com/
- Supabase: https://supabase.com/docs
- Vercel: https://vercel.com/docs

**Guides:**
- Extension Architecture: https://developer.chrome.com/docs/extensions/develop/concepts
- Manifest V3: https://developer.chrome.com/docs/extensions/develop/migrate

---

## ✅ Success Criteria

### MVP is Successful if:

**Product Quality:**
1. ✅ Analysis works on 95%+ of job descriptions
2. ✅ Fit scores correlate 80%+ with actual interview rates
3. ✅ Response quality averages 85/100
4. ✅ Auto-fill works on 90%+ of company career pages
5. ✅ Time saved: 35+ minutes per application

**User Satisfaction:**
1. ✅ 4+ star rating on Chrome Web Store
2. ✅ <5% critical bug rate
3. ✅ 50+ NPS score
4. ✅ 10+ detailed testimonials

**Business Metrics:**
1. ✅ 500+ free users by month 6
2. ✅ 50+ pro users by month 6 ($1,250 MRR)
3. ✅ 10%+ free-to-pro conversion
4. ✅ <$15 CAC
5. ✅ <10% monthly churn

**Market Validation:**
1. ✅ Users report 2x-3x more interviews
2. ✅ Positive media coverage (1+ article)
3. ✅ Community engagement (Discord, social media)
4. ✅ Organic growth (referrals, word-of-mouth)

---

## 🚧 Immediate Next Steps

### Week 1 Actions

**Day 1-2: Environment Setup**
- [ ] Install Node.js and dependencies
- [ ] Create Anthropic API account + get key
- [ ] Create Supabase account + new project
- [ ] Set up GitHub repository
- [ ] Initialize Next.js project
- [ ] Initialize Chrome extension project

**Day 3-4: Backend Foundation**
- [ ] Implement database schema in Supabase
- [ ] Create basic API routes
- [ ] Test Claude API integration
- [ ] Analyze 5 real job postings manually
- [ ] Validate response quality

**Day 5-7: Extension Basics**
- [ ] Create manifest.json
- [ ] Implement context menu
- [ ] Set up side panel structure
- [ ] Test message passing between scripts
- [ ] Create basic UI mockup

---

## ❓ Key Questions to Address

### Technical Questions

1. **Context Menu Timing:** When user selects text on dynamic sites (React apps), how do we ensure context menu appears correctly?

2. **Form Detection Accuracy:** What's the best heuristic for distinguishing job applications from other forms (contact forms, surveys)?

3. **Field Matching:** How do we handle same question asked differently across platforms? ("Why us?" vs "Why this company?" vs "What interests you?")

4. **Rate Limiting:** How do we handle Claude API rate limits gracefully during high usage?

5. **Caching Strategy:** Client-side (IndexedDB) vs server-side vs both? What data should we cache?

6. **Error Recovery:** What happens if auto-fill fails halfway through? How do we recover gracefully?

### Product Questions

1. **Pricing:** Is $25/month the right price point? Should we test $20 vs $30?

2. **Free Tier Limits:** Is 20 analyses/month too generous or too stingy?

3. **Auto-Fill Consent:** Should we require consent per form, per domain, or set-and-forget?

4. **Quality Control:** How do we ensure responses don't sound AI-generated?

5. **Answer Bank:** Should we auto-save all responses, or only when user explicitly saves?

### Business Questions

1. **Target Market:** Should we focus on specific roles first (tech, sales) or be generalist?

2. **Partnerships:** Which career coaches/bootcamps should we approach first?

3. **Content Strategy:** Blog, YouTube, LinkedIn, Twitter—where should we focus?

4. **Competition:** How do we position against Teal/Simplify if they add similar features?

5. **Expansion:** After job applications, what's next? Interview prep? Networking?

---

## 🎉 Conclusion

This is a **comprehensive, legally compliant, technically feasible** plan to build NSPRNPR in 12 weeks.

**Key Differentiators:**
- ✅ Legal (no ToS violations)
- ✅ Two-mode architecture (analysis + auto-fill)
- ✅ Quality over quantity focus
- ✅ Works on any job site
- ✅ Realistic time savings (35+ min per application)

**Success Factors:**
- 🎯 Clear value proposition
- ⚡ Fast time-to-value (5-10 min per application)
- 💰 Healthy unit economics (89% margin)
- 🚀 Viral potential (users see 3x results)
- 🔒 Legal and sustainable

**Next Step:** Start building Week 1! 🚀

---

**This is the real, buildable, legal version. Let's ship it!** ✨