# NSPRNPR Development Plan
## Incremental Build with Testable Milestones

---

## Overview

**Total Duration:** 12 weeks (60 working days)
**Approach:** Each phase produces something you can test as a user
**Philosophy:** Ship working software early, iterate fast

---

## Phase 0: Environment Setup (Day 1)
### Goal: Development environment ready

**Tasks:**
- [ ] Install Node.js 18+
- [ ] Install pnpm (`npm install -g pnpm`)
- [ ] Create GitHub repository
- [ ] Get Anthropic API key (https://console.anthropic.com)
- [ ] Create Supabase account + project (https://supabase.com)
- [ ] Create Vercel account (https://vercel.com)
- [ ] Chrome Web Store developer account ($5 one-time)

**Test as User:**
```
✓ Can run `node --version` (shows 18+)
✓ Can run `pnpm --version`
✓ GitHub repo exists
✓ Have ANTHROPIC_API_KEY ready
✓ Supabase project dashboard accessible
```

---

## Phase 1: Proof of Concept - CLI Analysis (Days 2-4)
### Goal: Prove Claude can analyze jobs well

**Why First:** Before building any UI, validate the core AI actually works.

**Tasks:**
- [ ] Create `/backend` folder with Next.js project
- [ ] Create a simple Node.js script that:
  - Takes a job description as input
  - Sends to Claude API
  - Returns fit analysis + generated responses
- [ ] Test with 5 real job postings
- [ ] Tune prompts until quality is good

**File Structure:**
```
backend/
├── package.json
├── scripts/
│   └── test-analysis.js    # CLI test script
├── lib/
│   └── claude.js           # Claude API wrapper
└── prompts/
    └── analyze-job.txt     # Prompt template
```

**Test as User:**
```bash
# Run from terminal:
node scripts/test-analysis.js "paste job description here"

# Should output:
# - Job title, company extracted
# - Fit score (0-100)
# - Strengths list
# - Challenges list
# - 4 tailored responses
# - Quality feels good (not generic)
```

**Success Criteria:**
- [ ] Analysis completes in <10 seconds
- [ ] Fit score feels accurate for your profile
- [ ] Responses are specific to the job (not generic)
- [ ] Responses sound human, not AI

---

## Phase 2: Backend API (Days 5-8)
### Goal: Working API endpoint you can call

**Tasks:**
- [ ] Set up Next.js API routes
- [ ] Create `POST /api/analyze-job` endpoint
- [ ] Create `POST /api/health` endpoint
- [ ] Add basic error handling
- [ ] Deploy to Vercel
- [ ] Test with Postman/curl

**File Structure:**
```
backend/
├── app/
│   └── api/
│       ├── health/
│       │   └── route.ts
│       └── analyze-job/
│           └── route.ts
├── lib/
│   ├── claude.ts
│   └── prompts.ts
└── .env.local              # ANTHROPIC_API_KEY
```

**Test as User:**
```bash
# Local test:
curl -X POST http://localhost:3000/api/analyze-job \
  -H "Content-Type: application/json" \
  -d '{"jobDescription": "We are looking for a Product Manager..."}'

# After deploy:
curl -X POST https://your-app.vercel.app/api/analyze-job \
  -H "Content-Type: application/json" \
  -d '{"jobDescription": "..."}'

# Should return JSON with fit score, strengths, responses
```

**Success Criteria:**
- [ ] API responds in <15 seconds
- [ ] Returns valid JSON
- [ ] Works on Vercel (not just localhost)
- [ ] Errors return helpful messages

---

## Phase 3: Minimal Chrome Extension (Days 9-12)
### Goal: Extension that can select text and show alert

**Why:** Get the extension infrastructure working before adding features.

**Tasks:**
- [ ] Create `/extension` folder
- [ ] Create `manifest.json` (Manifest V3)
- [ ] Add context menu ("Analyze with NSPRNPR")
- [ ] When clicked, show alert with selected text
- [ ] Load extension in Chrome (developer mode)

**File Structure:**
```
extension/
├── manifest.json
├── background/
│   └── service-worker.js
├── icons/
│   ├── icon-16.png
│   ├── icon-48.png
│   └── icon-128.png
└── README.md
```

**Test as User:**
```
1. Go to chrome://extensions
2. Enable "Developer mode"
3. Click "Load unpacked" → select extension folder
4. Go to any webpage (LinkedIn, etc.)
5. Select some text
6. Right-click → see "Analyze with NSPRNPR"
7. Click it → alert shows the selected text

✓ Context menu appears
✓ Selected text is captured correctly
```

**Success Criteria:**
- [ ] Extension loads without errors
- [ ] Context menu shows on text selection
- [ ] Can capture selected text

---

## Phase 4: Side Panel Basic (Days 13-16)
### Goal: Context menu opens side panel with selected text

**Tasks:**
- [ ] Add side panel to manifest
- [ ] Create basic side panel HTML/CSS
- [ ] Wire context menu to open side panel
- [ ] Pass selected text to side panel
- [ ] Display "Analyzing: [selected text preview]..."

**File Structure:**
```
extension/
├── manifest.json           # Updated with sidePanel
├── background/
│   └── service-worker.js   # Updated to open side panel
├── sidepanel/
│   ├── index.html
│   ├── styles.css
│   └── sidepanel.js
└── icons/
```

**Test as User:**
```
1. Select job description text on any page
2. Right-click → "Analyze with NSPRNPR"
3. Side panel slides open from right
4. Shows: "Analyzing: [first 100 chars of text]..."

✓ Side panel opens
✓ Selected text appears in panel
✓ Panel looks decent (not broken CSS)
```

**Success Criteria:**
- [ ] Side panel opens on context menu click
- [ ] Selected text is displayed
- [ ] Basic styling looks professional

---

## Phase 5: Connect Extension to API (Days 17-20)
### Goal: Real analysis results in side panel

**This is the first "wow" moment!**

**Tasks:**
- [ ] Add API call from side panel to backend
- [ ] Show loading state while analyzing
- [ ] Display fit score prominently
- [ ] Display strengths/challenges
- [ ] Display generated responses
- [ ] Handle errors gracefully

**Test as User:**
```
1. Go to LinkedIn Jobs
2. Click on a job posting
3. Select the full job description
4. Right-click → "Analyze with NSPRNPR"
5. Side panel opens, shows "Analyzing..."
6. 5-10 seconds later, see:
   - "87% FIT - Strong Match!"
   - Your strengths for this role
   - Potential challenges
   - 4 tailored response suggestions

✓ Real analysis appears
✓ Feels personalized to the job
✓ Responses are copy-worthy
```

**Success Criteria:**
- [ ] End-to-end flow works
- [ ] Analysis quality matches CLI tests
- [ ] Loading state is clear
- [ ] Errors don't crash the panel

---

## Phase 6: Copy to Clipboard (Days 21-22)
### Goal: One-click copy responses

**Tasks:**
- [ ] Add "Copy" button next to each response
- [ ] Implement clipboard API
- [ ] Show "Copied!" feedback
- [ ] Add "Copy All" button

**Test as User:**
```
1. Analyze a job (previous flow)
2. See response for "Why this company?"
3. Click "Copy" button
4. Button shows "Copied! ✓"
5. Paste into any text field → response appears

✓ Copy works
✓ Feedback is clear
✓ Can paste into LinkedIn application
```

**Success Criteria:**
- [ ] Copy works reliably
- [ ] Visual feedback on copy
- [ ] Works across different pages

---

## Phase 7: Polish Analysis UI (Days 23-26)
### Goal: Professional-looking analysis panel

**Tasks:**
- [ ] Design proper UI components
- [ ] Color-coded fit score (green/yellow/red)
- [ ] Expandable response cards
- [ ] Quality score per response
- [ ] Word count display
- [ ] Regenerate button (calls API again)
- [ ] "Analyze Another" button

**Test as User:**
```
1. Analyze a job
2. See beautiful UI:
   - Big green badge "87% FIT"
   - Strengths with checkmarks
   - Challenges with warning icons
   - Response cards with quality stars
3. Click "Regenerate" on a response
4. New response appears
5. Click "Analyze Another" → panel resets

✓ Looks professional
✓ Easy to scan quickly
✓ Regenerate works
```

**Success Criteria:**
- [ ] UI looks polished (not prototype-y)
- [ ] Information hierarchy is clear
- [ ] Regeneration works
- [ ] Reset flow works

---

## Phase 8: User Profile Setup (Days 27-32)
### Goal: Store user's resume/experience for better analysis

**Tasks:**
- [ ] Create Supabase database tables (users, profiles)
- [ ] Add authentication (Supabase Auth)
- [ ] Create profile setup page in extension popup
- [ ] Store: name, email, resume text, skills, experience
- [ ] Send profile to API for better analysis
- [ ] Analysis now references YOUR actual experience

**File Structure:**
```
extension/
├── popup/
│   ├── popup.html
│   ├── popup.js
│   └── popup.css
├── sidepanel/
│   └── ...
└── lib/
    ├── auth.js
    └── storage.js
```

**Test as User:**
```
1. Click extension icon → popup opens
2. "Set up your profile" form
3. Paste resume, add skills, set preferences
4. Save profile
5. Now analyze a job
6. Responses reference YOUR actual experience:
   "In my 8 years at [Your Company], I led..."
   instead of generic placeholders

✓ Profile saves
✓ Analysis uses your real background
✓ Responses feel personal
```

**Success Criteria:**
- [ ] Profile persists across sessions
- [ ] Analysis quality improves with profile
- [ ] Responses use real experience

---

## Phase 9: Form Detection (Days 33-38)
### Goal: Detect job application forms on company sites

**Tasks:**
- [ ] Create content script for form detection
- [ ] Build domain whitelist/blacklist
- [ ] Detect application form indicators
- [ ] Show banner: "Application detected - Auto-fill?"
- [ ] "No thanks" dismisses banner

**Test as User:**
```
1. Go to a Greenhouse job page (boards.greenhouse.io/...)
2. Click "Apply"
3. Application form loads
4. Banner appears at top:
   "NSPRNPR: Job Application Detected
    Auto-fill with your tailored responses?
    [Auto-Fill] [No Thanks]"
5. Click "No Thanks" → banner disappears

✓ Banner appears on real application forms
✓ Does NOT appear on LinkedIn (blocked domain)
✓ Does NOT appear on random contact forms
✓ Dismiss works
```

**Success Criteria:**
- [ ] Detects Greenhouse forms
- [ ] Detects Lever forms
- [ ] Does NOT trigger on job boards
- [ ] Does NOT trigger on non-application forms
- [ ] Banner is non-intrusive

---

## Phase 10: Form Field Extraction (Days 39-42)
### Goal: Identify all fields in an application form

**Tasks:**
- [ ] Extract all input fields (text, textarea, select)
- [ ] Find labels for each field
- [ ] Identify field types (name, email, essay, etc.)
- [ ] Log extracted fields to console
- [ ] Show field count in banner

**Test as User:**
```
1. Go to Greenhouse application
2. Banner appears: "12 fields detected"
3. Open console (F12)
4. See logged fields:
   - First Name (text, required)
   - Last Name (text, required)
   - Email (email, required)
   - Why do you want to work here? (textarea, 500 chars)
   - etc.

✓ All visible fields detected
✓ Labels correctly identified
✓ Field types correct
✓ Character limits captured
```

**Success Criteria:**
- [ ] Extracts 90%+ of fields correctly
- [ ] Labels are accurate
- [ ] Works on Greenhouse, Lever, Workday

---

## Phase 11: Auto-Fill Basic (Days 43-48)
### Goal: Fill standard fields automatically

**Tasks:**
- [ ] Match fields to user profile (name, email, phone, etc.)
- [ ] Fill standard fields on button click
- [ ] Show progress indicator
- [ ] Highlight filled fields (green border)
- [ ] Skip essay questions for now

**Test as User:**
```
1. Go to application form
2. Click "Auto-Fill"
3. Watch fields fill one by one:
   ✓ First Name: Thomas
   ✓ Last Name: [Your name]
   ✓ Email: [your email]
   ✓ Phone: [your phone]
   ✓ LinkedIn: [your URL]
   ⏳ "Why this company?" (skipped - essay)
4. Fields have green borders

✓ Standard fields fill correctly
✓ Progress is visible
✓ Essays skipped (for now)
```

**Success Criteria:**
- [ ] Name/email/phone fill correctly
- [ ] Links (LinkedIn, GitHub) fill correctly
- [ ] Visual feedback works
- [ ] Doesn't break the form

---

## Phase 12: Auto-Fill Essays (Days 49-54)
### Goal: Generate and fill essay responses

**Tasks:**
- [ ] Send form questions to API
- [ ] Generate tailored responses for each essay
- [ ] Fill essay fields with generated text
- [ ] Respect character limits
- [ ] Show quality scores in banner

**Test as User:**
```
1. Go to application form
2. Click "Auto-Fill"
3. Standard fields fill (as before)
4. Essay fields fill with tailored responses:
   "Why do you want to work here?"
   → "Having followed [Company]'s growth in the
      payments space, particularly your recent
      expansion into APAC markets..."
5. Character counts respected
6. Banner shows: "10/12 fields filled"

✓ Essays are tailored to THIS company
✓ Character limits respected
✓ Quality feels good
```

**Success Criteria:**
- [ ] Essay responses are job-specific
- [ ] Character limits honored
- [ ] All fillable fields completed
- [ ] Quality matches analysis mode

---

## Phase 13: Review & Submit Flow (Days 55-58)
### Goal: User reviews before form submission

**Tasks:**
- [ ] Success banner with review checklist
- [ ] Warn about manual fields (file uploads)
- [ ] "Track Application" button
- [ ] Store application in database
- [ ] Minimize banner after acknowledgment

**Test as User:**
```
1. Auto-fill completes
2. Banner transforms:
   "✅ Application Auto-Filled!
    10 of 12 fields completed

    📋 Still Need Your Action:
    • Upload resume (required)

    ⚠️ Before Submitting:
    • Review salary expectations
    • Verify responses sound like you

    [Got it!] [Track Application]"
3. Click "Track Application"
4. Click "Got it!" → banner minimizes
5. Manually upload resume
6. Review and submit form

✓ Clear about what's done vs manual
✓ Application tracked in database
✓ Banner doesn't block the form
```

**Success Criteria:**
- [ ] Clear review checklist
- [ ] Manual actions highlighted
- [ ] Application saved to tracking
- [ ] User feels in control

---

## Phase 14: Application Tracker (Days 59-62)
### Goal: Dashboard to track all applications

**Tasks:**
- [ ] Create dashboard page in extension
- [ ] List all tracked applications
- [ ] Show: company, role, date, fit score, status
- [ ] Allow status updates (submitted → interview → offer)
- [ ] Basic statistics (total, avg fit score, success rate)

**Test as User:**
```
1. Click extension icon
2. Click "Dashboard" tab
3. See list of applications:
   | Company   | Role          | Fit  | Status    | Date     |
   | Stripe    | PM            | 87%  | Submitted | Dec 18   |
   | Notion    | Operations    | 72%  | Interview | Dec 15   |
   | Figma     | Design Lead   | 91%  | Offer!    | Dec 10   |
4. Click status dropdown → update to "Interview"
5. See stats: "3 applications, 67% interview rate"

✓ All applications visible
✓ Can update status
✓ Stats are motivating
```

**Success Criteria:**
- [ ] All applications listed
- [ ] Status updates work
- [ ] Data persists
- [ ] Stats calculate correctly

---

## Phase 15: Answer Bank (Days 63-66)
### Goal: Save and reuse great responses

**Tasks:**
- [ ] "Save to Answer Bank" button on responses
- [ ] Answer bank view in dashboard
- [ ] When generating new responses, check bank first
- [ ] Adapt saved answers to new job context
- [ ] Track usage count per answer

**Test as User:**
```
1. Analyze a job, get great "biggest achievement" response
2. Click "Save to Answer Bank"
3. Go to Dashboard → Answer Bank tab
4. See saved answer with tags
5. Analyze different job
6. "Biggest achievement" response adapts your saved answer
   to reference THIS company

✓ Answers save
✓ Answers reused (adapted, not verbatim)
✓ Quality stays high
```

**Success Criteria:**
- [ ] Save works
- [ ] Answers appear in bank
- [ ] Reused answers are adapted
- [ ] Not just copy-paste

---

## Phase 16: Polish & Edge Cases (Days 67-72)
### Goal: Production-ready quality

**Tasks:**
- [ ] Handle network errors gracefully
- [ ] Handle API rate limits
- [ ] Add loading states everywhere
- [ ] Fix UI bugs
- [ ] Test on 10+ different job sites
- [ ] Add keyboard shortcuts (Ctrl+Shift+A to analyze)
- [ ] Add onboarding flow for new users
- [ ] Write help documentation

**Test as User:**
```
1. Turn off internet → analyze job
   → Helpful error: "No connection. Please try again."
2. Rapid-fire 50 analyses
   → Rate limit message, not crash
3. Try on unusual sites (Notion careers, Stripe jobs)
   → Works or graceful degradation
4. Press Ctrl+Shift+A with text selected
   → Analysis starts

✓ Errors are helpful
✓ Edge cases handled
✓ Feels polished
```

**Success Criteria:**
- [ ] No crashes on errors
- [ ] Works on major ATS platforms
- [ ] Onboarding is clear
- [ ] Feels like a real product

---

## Phase 17: Payment & Limits (Days 73-76)
### Goal: Free tier limits + Pro upgrade

**Tasks:**
- [ ] Track monthly usage per user
- [ ] Enforce free tier limit (20 analyses)
- [ ] Show usage in popup ("5/20 analyses used")
- [ ] Integrate Stripe for payments
- [ ] Pro upgrade flow
- [ ] Unlock unlimited for Pro users

**Test as User:**
```
1. Use 19 analyses
2. Popup shows: "19/20 analyses this month"
3. Use 20th analysis → works
4. Try 21st → "Limit reached. Upgrade to Pro for unlimited."
5. Click upgrade → Stripe checkout
6. Pay $25 → now unlimited

✓ Limits enforced
✓ Upgrade works
✓ Pro unlocks everything
```

**Success Criteria:**
- [ ] Limits enforced correctly
- [ ] Payment flow works
- [ ] Pro users unlimited
- [ ] Usage tracking accurate

---

## Phase 18: Launch Prep (Days 77-80)
### Goal: Ready for Chrome Web Store

**Tasks:**
- [ ] Create Chrome Web Store listing
  - [ ] Screenshots (5-6)
  - [ ] Description (compelling copy)
  - [ ] Privacy policy
  - [ ] Demo video (2 min)
- [ ] Final security review
- [ ] Submit to Chrome Web Store
- [ ] Prepare launch announcement
- [ ] Set up support email

**Test as User:**
```
1. Install from Chrome Web Store (after approval)
2. Full flow works as expected
3. Can contact support if issues

✓ Listed in Chrome Web Store
✓ Screenshots look professional
✓ Description is compelling
```

**Success Criteria:**
- [ ] Approved by Chrome Web Store
- [ ] 4+ star initial rating
- [ ] No critical bugs reported

---

## Quick Reference: What You Can Test When

| Phase | Day | What You Can Test |
|-------|-----|-------------------|
| 1 | 4 | CLI analysis works |
| 2 | 8 | API responds to curl |
| 3 | 12 | Context menu appears |
| 4 | 16 | Side panel opens |
| 5 | 20 | **Real analysis in browser!** |
| 6 | 22 | Copy responses |
| 7 | 26 | Beautiful UI |
| 8 | 32 | Personalized analysis |
| 9 | 38 | Form detection banner |
| 10 | 42 | Field extraction |
| 11 | 48 | Basic auto-fill |
| 12 | 54 | **Full auto-fill!** |
| 13 | 58 | Review flow |
| 14 | 62 | Application tracker |
| 15 | 66 | Answer bank |
| 16 | 72 | Polished product |
| 17 | 76 | Payments work |
| 18 | 80 | **Live on Chrome Store!** |

---

## Next Step

**Start with Phase 0 (Environment Setup) today.**

Then move to Phase 1 tomorrow - the CLI proof-of-concept that validates Claude can actually produce good analysis.

Ready to begin?
