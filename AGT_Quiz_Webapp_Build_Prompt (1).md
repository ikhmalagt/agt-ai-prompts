# AGT Affiliate Certification Quiz Webapp - Complete Build Specification

## Project Overview
Build a professional web application for Absolute Genetic Technologies (AGT) Affiliate Training Program certification quiz. The system allows prospective affiliates to test their knowledge, receive certification upon passing, and provides admin oversight of all attempts.

---

## 1. TECHNOLOGY STACK (Recommended)

### Frontend
- **Framework**: Next.js 14 (React with App Router)
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui (for professional components)
- **PDF Generation**: jsPDF or react-pdf
- **Charts**: Recharts (for score visualization)
- **Form Handling**: React Hook Form with Zod validation
- **Animations**: Framer Motion

### Backend
- **Framework**: Next.js API Routes (serverless functions)
- **Database**: Supabase (PostgreSQL) or Firebase Firestore
- **Authentication**: NextAuth.js (for admin login)
- **Email**: Resend or SendGrid
- **File Storage**: Cloud storage for certificates

### Deployment
- **Platform**: Vercel
- **Domain**: Custom domain (optional)

---

## 2. COLOR SCHEME & BRANDING

### Primary Colors
```css
--agt-blue: #3BA0E6 (Primary brand color)
--agt-yellow: #F1C40F (Accent color)
--dark-gray: #2C3E50 (Text primary)
--light-gray: #7F8C8D (Text secondary)
--success-green: #27AE60
--error-red: #E74C3C
--white: #FFFFFF
--background: #F8F9FA
```

### Typography
- **Font Family**: Inter or Poppins (professional sans-serif)
- **Headings**: Bold weights (600-700)
- **Body**: Regular weight (400)

### Assets to Integrate
1. AGT_LOGO.png (main logo)
2. nurture_nature.png (landing page visual)
3. learning_ability.png (quiz/results visual)
4. Untitled-1-03.png (design element)

---

## 3. DATABASE SCHEMA

### Tables/Collections

#### **users_table**
```javascript
{
  id: UUID (auto-generated),
  email: string (unique),
  company_name: string,
  created_at: timestamp,
  updated_at: timestamp
}
```

#### **quiz_attempts_table**
```javascript
{
  id: UUID (auto-generated),
  user_id: UUID (foreign key),
  email: string,
  company_name: string,
  attempt_date: timestamp,
  score: integer (0-18),
  passed: boolean,
  time_taken: string (optional),
  answers: JSON object {
    question_1: "B",
    question_2: "B",
    // ... all 18 answers
  },
  certificate_generated: boolean,
  certificate_url: string (optional)
}
```

#### **admin_users_table**
```javascript
{
  id: UUID,
  username: string,
  password_hash: string,
  created_at: timestamp
}
```

**Pre-populate admin:**
- Username: `AGT_BD`
- Password: `AGT248`

---

## 4. APPLICATION STRUCTURE

### Page Routes

1. **`/` (Landing Page)**
   - Hero section with branding
   - Call-to-action to start quiz
   
2. **`/quiz`**
   - User registration form (email, company, date)
   - One question at a time interface
   - Navigation: Previous/Next buttons
   - Progress indicator (Question X of 18)
   
3. **`/results`**
   - Score display with visual representation
   - Pass/Fail status badge
   - Certificate download (if passed)
   - Detailed breakdown
   - Retake option
   
4. **`/admin/login`**
   - Secure login form
   
5. **`/admin/dashboard`**
   - Protected route (requires authentication)
   - Data table with all attempts
   - Filters and export functionality

---

## 5. LANDING PAGE SPECIFICATIONS

### Hero Section
```
[AGT LOGO]

Asia's Leading Expert in Pediatric DNA & Child Development
Science-backed insights to personalize your child's growth journey.

[Become a Certified AGT Affiliate Partner]

Join us in empowering parents across Asia through DNA-driven insights.
Demonstrate your understanding of our products, operations, and 
compliance standards to begin your journey with AGT.

[Certification Information Card]
📋 18 Questions
✅ 10/18 Required to Pass
📜 Digital Certificate Upon Completion

[START CERTIFICATION QUIZ] (CTA Button)
```

### Images to Include
- Background: nurture_nature.png (hero section)
- Feature image: learning_ability.png
- Logo: AGT_LOGO.png (header)

---

## 6. QUIZ FUNCTIONALITY

### Registration Form (Before Quiz)
**Required Fields:**
- Company Name (text input)
- Email Address (email validation)
- Date (auto-filled with current date, can edit)

**Validation:**
- Email must be valid format
- Company name required (minimum 2 characters)
- Date in valid format

### Quiz Interface

**Layout:**
```
[Header: AGT Logo + Progress Bar]

Question X of 18

[Question Text]

○ A. [Answer option A]
○ B. [Answer option B]  
○ C. [Answer option C]
○ D. [Answer option D]
○ E. [Answer option E] (if applicable)

[← Previous]  [Next →]  [Submit Quiz] (on last question)
```

**Features:**
- Single question per page
- Radio button selection (single choice only)
- Previous button allows navigation back to change answers
- Submit button only appears on question 18
- Progress indicator: "Question 5 of 18" with progress bar
- Selected answers persist when navigating
- Warning before submit: "Are you sure you want to submit?"

### Quiz Questions (All 18 Questions - Multiple Choice)

```javascript
const quizQuestions = [
  {
    id: 1,
    question: "What is the core business or brand identity of Absolute Genetic Technologies (AGT), as primarily emphasized throughout the materials?",
    options: [
      { id: "A", text: "A general technology firm specializing in bioinformatics analysis and data security compliance." },
      { id: "B", text: "A provider of specialized, science-backed, Asian-tailored DNA tests primarily focused on improving early childhood development (talent, nutrition, health, career) and secondarily offering wellness/career DNA tests for everyone." },
      { id: "C", text: "An internationally accredited laboratory based in Singapore dedicated solely to DNA extraction and genotyping procedures." },
      { id: "D", text: "A consultation service that helps customers save money by avoiding unnecessary spending on ineffective supplements and diets." }
    ],
    correctAnswer: "B"
  },
  {
    id: 2,
    question: "What's not included inside the AGT DNA Test Kit?",
    options: [
      { id: "A", text: "Greeting Card" },
      { id: "B", text: "Gloves & facemask" },
      { id: "C", text: "Registration Guide" },
      { id: "D", text: "Buccal Swab" },
      { id: "E", text: "Biohazard Ziplock Bag" }
    ],
    correctAnswer: "B"
  },
  {
    id: 3,
    question: "The Decode Talent DNA Test [Comprehensive] unlocks children's potential by analyzing a total of how many personal traits?",
    options: [
      { id: "A", text: "26 nutritional traits" },
      { id: "B", text: "42 health risk traits" },
      { id: "C", text: "50 personal traits" },
      { id: "D", text: "15 career development traits" }
    ],
    correctAnswer: "C"
  },
  {
    id: 4,
    question: "Which DNA test is described as unlocking optimal nutrition with a comprehensive genetic assessment on 26 nutritional traits, focusing on areas like appetite, brain, bone, digestive, energy, eye, and emotional health?",
    options: [
      { id: "A", text: "Decode Talent DNA Test" },
      { id: "B", text: "Decode Health DNA Test" },
      { id: "C", text: "Decode Nutrition DNA Test" },
      { id: "D", text: "Decode Career DNA Test" }
    ],
    correctAnswer: "C"
  },
  {
    id: 5,
    question: "The Decode Health DNA Test provides a comprehensive genetic analysis of up to 42 health risk traits. Of these traits, how many are specifically focused on different types of Cancers?",
    options: [
      { id: "A", text: "8" },
      { id: "B", text: "10" },
      { id: "C", text: "19" },
      { id: "D", text: "42" }
    ],
    correctAnswer: "C"
  },
  {
    id: 6,
    question: "According to the pitching material on nurturing sports performance, which specific gene is mentioned as holding the answer for whether a child may be naturally inclined toward Sprint Sports?",
    options: [
      { id: "A", text: "R577X gene" },
      { id: "B", text: "ACTN3 gene" },
      { id: "C", text: "Neuroticism gene" },
      { id: "D", text: "ACTN4 gene" }
    ],
    correctAnswer: "B"
  },
  {
    id: 7,
    question: "According to the DNA Sampling Procedures outlined in the training, what is the method utilized for the non-invasive saliva collection?",
    options: [
      { id: "A", text: "Blood draw collection" },
      { id: "B", text: "Hair sample collection" },
      { id: "C", text: "Buccal Swab Collection" },
      { id: "D", text: "Fingerprint analysis" }
    ],
    correctAnswer: "C"
  },
  {
    id: 8,
    question: "What is the crucial element an affiliate must ensure is used by their customers to guarantee that the affiliate's commission will be issued?",
    options: [
      { id: "A", text: "The customer must purchase the Child Development Bundle." },
      { id: "B", text: "The customer must use DuitNow as the payment option." },
      { id: "C", text: "The end-user must enter the promo code assigned to the affiliate during their purchase." },
      { id: "D", text: "The affiliate must register the test kit on the web app immediately after the sale." }
    ],
    correctAnswer: "C"
  },
  {
    id: 9,
    question: "When is the estimated time that the commission will be issued?",
    options: [
      { id: "A", text: "Immediately after each sale" },
      { id: "B", text: "By the end of each month" },
      { id: "C", text: "By the 15th of each month" },
      { id: "D", text: "At the start of the next month" }
    ],
    correctAnswer: "C"
  },
  {
    id: 10,
    question: "Which Malaysian Act is cited as the basis for keeping customer data safe in AGT's database under strict security protocols, ensuring data is not shared with third parties like insurance companies or employers?",
    options: [
      { id: "A", text: "Financial Services Act 2013" },
      { id: "B", text: "Companies Act 2016" },
      { id: "C", text: "Personal Data Protection Act 2010 (PDPA)" },
      { id: "D", text: "Communications and Multimedia Act 1998" }
    ],
    correctAnswer: "C"
  },
  {
    id: 11,
    question: "At AGT, your privacy is of the utmost importance to us and we are committed to protecting the privacy of all our users. To safeguard your data, we have implemented high standards of technology and operational security except:",
    options: [
      { id: "A", text: "Anonymized Sample ID. Your sample receives a unique ID, keeping your information confidential and accessible only to authorized personnel." },
      { id: "B", text: "No Third-party Sharing. We never share, sell, or rent your data. You control how your information is used." },
      { id: "C", text: "Privacy by Design. Your genetic and personal data are stored separately in different, secure cloud systems following local and international standards for maximum protection." },
      { id: "D", text: "Affiliate Special Access. Data may be shared with affiliated companies for marketing purposes upon request." }
    ],
    correctAnswer: "D"
  },
  {
    id: 12,
    question: "The Decode Career DNA Test assesses a combination of traits focusing on Big 5 Personality traits and what other factors?",
    options: [
      { id: "A", text: "Health risk traits" },
      { id: "B", text: "10 inborn aptitudes" },
      { id: "C", text: "Overall Wellness traits" },
      { id: "D", text: "Nutritional Needs" }
    ],
    correctAnswer: "B"
  },
  {
    id: 13,
    question: "The DecodeTalent DNA Test [Basic] assesses a combination of 17 traits focusing on which area?",
    options: [
      { id: "A", text: "Talent & Learning Ability" },
      { id: "B", text: "Personality & Overall Wellness" },
      { id: "C", text: "EQ & Personality" },
      { id: "D", text: "None of the above" }
    ],
    correctAnswer: "D"
  },
  {
    id: 14,
    question: "According to the FAQs, how does the DNA test help mitigate future health risks and justify its cost as a long-term investment?",
    options: [
      { id: "A", text: "The test fee is fully covered by health insurance." },
      { id: "B", text: "The test is repeated annually to monitor changing genes." },
      { id: "C", text: "It is a once-in-a-lifetime test that helps customers avoid unnecessary spending on ineffective supplements, diets, or programs." },
      { id: "D", text: "The results automatically generate investment advice for the parents." }
    ],
    correctAnswer: "C"
  },
  {
    id: 15,
    question: "How will a customer know that their child's DNA test report is ready after the 3-4 week processing period?",
    options: [
      { id: "A", text: "The report will be automatically mailed to their physical address." },
      { id: "B", text: "The report will be posted publicly on the AGT website with the child's name." },
      { id: "C", text: "They will receive a notification via email and a WhatsApp message when the report is ready for viewing on their account." },
      { id: "D", text: "The affiliate must personally call the customer once the results are published." }
    ],
    correctAnswer: "C"
  },
  {
    id: 16,
    question: "What's included in the Affiliate Starter Pack?",
    options: [
      { id: "A", text: "5x DNA Test Kit only" },
      { id: "B", text: "3x A4 Flyers only" },
      { id: "C", text: "1x Bunting" },
      { id: "D", text: "All the above" }
    ],
    correctAnswer: "D"
  },
  {
    id: 17,
    question: "What should be avoided within 1 hour before collecting the saliva sample?",
    options: [
      { id: "A", text: "Eating or drinking (except plain water)" },
      { id: "B", text: "Smoking" },
      { id: "C", text: "Brush Teeth" },
      { id: "D", text: "Applying lipstick" },
      { id: "E", text: "All of the above" }
    ],
    correctAnswer: "E"
  },
  {
    id: 18,
    question: "Which of the following bundles are products of AGT? I. Child Bundle, II. Wellness Bundle, III. Adult Bundle, IV. Baby Bundle",
    options: [
      { id: "A", text: "I and II" },
      { id: "B", text: "I, II, and III" },
      { id: "C", text: "I, III, and IV" },
      { id: "D", text: "All of the above" }
    ],
    correctAnswer: "D"
  }
];
```

---

## 7. RESULTS PAGE SPECIFICATIONS

### Pass Scenario (Score ≥ 10)

**Layout:**
```
🎉 CONGRATULATIONS!

You've Passed the AGT Affiliate Certification!

[Circular Progress Chart showing score]
Your Score: X/18 (XX%)

[PASS Badge - Green with checkmark]

✅ You are now a Certified AGT Affiliate Partner

[DOWNLOAD CERTIFICATE] (Primary button)

[Score Breakdown Section]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Category Breakdown:
├─ Product Knowledge: X/Y correct
├─ Operations & Compliance: X/Y correct  
└─ Program Details: X/Y correct

[Bar chart visualization of breakdown]

Detailed Answers:
[Expandable accordion showing all questions with ✅/❌]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[RETAKE QUIZ] (Secondary button - if they want to improve)
```

### Fail Scenario (Score < 10)

**Layout:**
```
Keep Going! You're Almost There

[Circular Progress Chart showing score]
Your Score: X/18 (XX%)

[NEED TO PASS Badge - Orange]

📚 You need 10/18 to pass (X more correct answers needed)

Don't worry! Review the materials and try again.

[Score Breakdown Section - Same as above]

[RETAKE QUIZ] (Primary button)
[REVIEW MATERIALS] (Secondary button - optional)
```

### Visual Components

**Circular Progress Chart:**
- Use Recharts library
- Show score as percentage
- Color: Green (pass), Orange (fail)
- Display fraction in center

**Category Breakdown:**
- Product Knowledge (Questions: 1, 2, 3, 4, 5, 12, 13, 16, 18)
- Operations & Compliance (Questions: 7, 10, 11, 14, 15)
- Program Details (Questions: 6, 8, 9, 17)

**Bar Chart:**
- Horizontal bars showing correct/incorrect per category
- AGT blue for correct, light gray for incorrect

---

## 8. CERTIFICATE GENERATION

### Certificate Template Specifications

**Design Elements:**
- **Border**: Yellow outer border (8pt), Blue inner border (2pt)
- **Logo**: AGT_LOGO.png centered at top
- **Layout**: Portrait, Letter size (8.5" x 11")

**Content Structure:**
```
[AGT LOGO]

CERTIFICATE
OF COMPLETION

THIS IS TO CERTIFY THAT

[Recipient Name] (underlined in yellow)

has successfully completed the

Absolute Genetic Technologies Affiliate Training Program

and is hereby recognized as an

Authorized AGT Affiliate Partner.

This certification signifies the recipient's understanding of AGT's genetic
solutions, ethical standards, and affiliate practices.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Issued on: [Date]                    Low Hui Qi
                                     Director
```

**Implementation:**
- Generate PDF using jsPDF or react-pdf
- Include recipient's name from registration
- Include company name (smaller, below recipient name)
- Include quiz completion date
- Include score (e.g., "Score: 16/18")
- Store generated PDF in cloud storage
- Provide download link on results page

### Certificate Download
- Button: "Download Certificate" (primary blue button)
- File name format: `AGT_Certificate_[Name]_[Date].pdf`
- Auto-open in new tab + download prompt

---

## 9. ADMIN DASHBOARD

### Login Page (`/admin/login`)

**Layout:**
```
[AGT LOGO]

Admin Portal Login

Username: [_____________]
Password: [_____________]

[LOGIN] button

Forgot password? (optional)
```

**Credentials:**
- Username: `AGT_BD`
- Password: `AGT248`
- Hash password in database using bcrypt

### Dashboard (`/admin/dashboard`)

**Header:**
```
AGT Affiliate Certification - Admin Dashboard

[Logout] button (top right)
```

**Filters Section:**
```
Filter by:
[Company] [Email] [Date Range] [Pass/Fail Status] [APPLY FILTERS]

[EXPORT TO CSV] [EXPORT TO EXCEL] (buttons)
```

**Data Table:**

| # | Name | Company | Email | Date | Score | Status | Time | Actions |
|---|------|---------|-------|------|-------|--------|------|---------|
| 1 | John Doe | ABC Corp | john@abc.com | 2026-01-02 10:30 AM | 15/18 | ✅ PASS | - | View Details |
| 2 | Jane Smith | XYZ Ltd | jane@xyz.com | 2026-01-02 11:15 AM | 8/18 | ❌ FAIL | - | View Details |

**Table Features:**
- Sortable columns
- Pagination (20 entries per page)
- Search functionality
- Responsive design

**View Details Modal:**
Shows individual attempt details:
- All user information
- Question-by-question breakdown
- Timestamp
- Certificate download link (if passed)

**Export Functionality:**
- CSV export with all data
- Excel export with formatting
- Include filters in exported filename

---

## 10. EMAIL NOTIFICATIONS

### Email Template (Quiz Completion)

**To:** ikhmal@agtgenetics.com  
**Subject:** New AGT Affiliate Quiz Completion - [Name]

```
New Quiz Submission

Participant Details:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Name: [Name from Company]
Company: [Company Name]
Email: [Email]
Date: [Timestamp]

Quiz Results:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Score: X/18 (XX%)
Status: [PASS ✅ / FAIL ❌]

[View Full Details in Dashboard]
(Link to admin dashboard)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Absolute Genetic Technologies
This is an automated notification from the AGT Affiliate Certification System.
```

### Email Service Setup
- Use Resend or SendGrid
- Configure SMTP settings in environment variables
- Send email immediately after quiz submission
- Include error handling and retry logic

---

## 11. RESPONSIVE DESIGN

### Breakpoints
```css
/* Mobile First Approach */
- Mobile: < 640px
- Tablet: 640px - 1024px  
- Desktop: > 1024px
```

### Mobile Optimizations
- Stack quiz options vertically
- Simplified navigation (hamburger menu if needed)
- Touch-friendly buttons (minimum 44x44px)
- Optimized certificate viewing on mobile
- Responsive admin table (horizontal scroll or cards)

---

## 12. SECURITY & VALIDATION

### Security Measures
1. **Admin Authentication:**
   - Protected routes with NextAuth
   - Session management
   - Logout functionality
   
2. **Data Protection:**
   - Input sanitization
   - SQL injection prevention (use parameterized queries)
   - XSS protection
   - CORS configuration
   
3. **Rate Limiting:**
   - Limit quiz attempts per IP (optional)
   - API rate limiting

### Form Validation
- Email: Valid email format
- Company Name: 2-100 characters, no special chars except spaces and hyphens
- Date: Valid date format
- Quiz answers: Must select an option before proceeding

---

## 13. ENVIRONMENT VARIABLES

```env
# Database
DATABASE_URL=your_database_connection_string

# Email Service
EMAIL_SERVICE_API_KEY=your_email_api_key
ADMIN_EMAIL=ikhmal@agtgenetics.com

# NextAuth
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=https://your-domain.com

# Admin Credentials (hashed)
ADMIN_USERNAME=AGT_BD
ADMIN_PASSWORD_HASH=hashed_password_here

# Cloud Storage (for certificates)
CLOUD_STORAGE_BUCKET=your_bucket_name
CLOUD_STORAGE_KEY=your_storage_key
```

---

## 14. FOLDER STRUCTURE

```
agt-quiz-webapp/
├── app/
│   ├── (auth)/
│   │   └── admin/
│   │       ├── login/
│   │       │   └── page.tsx
│   │       └── dashboard/
│   │           └── page.tsx
│   ├── quiz/
│   │   └── page.tsx
│   ├── results/
│   │   └── page.tsx
│   ├── api/
│   │   ├── quiz/
│   │   │   ├── submit/
│   │   │   │   └── route.ts
│   │   │   └── attempts/
│   │   │       └── route.ts
│   │   ├── certificate/
│   │   │   └── generate/
│   │   │       └── route.ts
│   │   ├── auth/
│   │   │   └── [...nextauth]/
│   │   │       └── route.ts
│   │   └── email/
│   │       └── send/
│   │           └── route.ts
│   ├── layout.tsx
│   └── page.tsx (landing page)
├── components/
│   ├── ui/ (shadcn components)
│   ├── quiz/
│   │   ├── QuestionCard.tsx
│   │   ├── ProgressBar.tsx
│   │   └── NavigationButtons.tsx
│   ├── results/
│   │   ├── ScoreCircle.tsx
│   │   ├── CategoryBreakdown.tsx
│   │   └── CertificateButton.tsx
│   ├── admin/
│   │   ├── AttemptsTable.tsx
│   │   ├── Filters.tsx
│   │   └── ExportButtons.tsx
│   └── shared/
│       ├── Header.tsx
│       └── Footer.tsx
├── lib/
│   ├── db.ts (database utilities)
│   ├── auth.ts (authentication)
│   ├── certificate.ts (PDF generation)
│   ├── email.ts (email service)
│   └── utils.ts (helper functions)
├── data/
│   └── questions.ts (quiz questions data)
├── public/
│   ├── images/
│   │   ├── AGT_LOGO.png
│   │   ├── nurture_nature.png
│   │   ├── learning_ability.png
│   │   └── Untitled-1-03.png
│   └── fonts/
├── styles/
│   └── globals.css
├── types/
│   └── index.ts (TypeScript types)
├── .env.local
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## 15. IMPLEMENTATION STEPS

### Phase 1: Setup & Foundation (Day 1)
1. Initialize Next.js project with TypeScript
2. Install dependencies (Tailwind, shadcn, etc.)
3. Set up database (Supabase/Firebase)
4. Configure environment variables
5. Create folder structure
6. Set up Tailwind with AGT color scheme

### Phase 2: Landing Page (Day 1-2)
1. Build hero section with branding
2. Add certification info card
3. Integrate images (nurture_nature, logo)
4. Create responsive layout
5. Add CTA button routing

### Phase 3: Quiz Functionality (Day 2-3)
1. Create registration form with validation
2. Build question card component
3. Implement navigation (next/previous)
4. Add progress indicator
5. Create answer state management
6. Implement quiz submission logic
7. Store answers in database

### Phase 4: Results Page (Day 3-4)
1. Create score calculation logic
2. Build circular progress chart
3. Create category breakdown
4. Implement pass/fail badges
5. Add detailed answer review
6. Create retake functionality

### Phase 5: Certificate Generation (Day 4-5)
1. Implement PDF generation logic
2. Design certificate template matching provided Python code
3. Add certificate download functionality
4. Store certificates in cloud storage
5. Link certificates to quiz attempts

### Phase 6: Admin Dashboard (Day 5-6)
1. Set up NextAuth authentication
2. Create admin login page
3. Build dashboard layout
4. Implement data table with all features
5. Add filters and search
6. Create export functionality (CSV/Excel)
7. Build view details modal

### Phase 7: Email Integration (Day 6)
1. Configure email service (Resend/SendGrid)
2. Create email template
3. Implement send email on quiz completion
4. Add error handling

### Phase 8: Testing & Deployment (Day 7)
1. Test all user flows
2. Test admin functionality
3. Verify certificate generation
4. Test email notifications
5. Responsive testing (mobile/tablet/desktop)
6. Deploy to Vercel
7. Configure custom domain (if needed)

---

## 16. TESTING CHECKLIST

### User Flow Testing
- ✅ Landing page loads correctly with all images
- ✅ Registration form validates inputs
- ✅ Quiz starts after registration
- ✅ Can navigate between questions
- ✅ Answers persist when navigating
- ✅ Submit confirmation works
- ✅ Results page displays correct score
- ✅ Pass badge shows for score ≥ 10
- ✅ Fail badge shows for score < 10
- ✅ Certificate downloads (pass only)
- ✅ Retake button works
- ✅ Multiple attempts are tracked

### Admin Testing
- ✅ Admin login works with correct credentials
- ✅ Admin login rejects incorrect credentials
- ✅ Dashboard shows all attempts
- ✅ Filters work correctly
- ✅ Export to CSV works
- ✅ Export to Excel works
- ✅ View details modal displays correctly
- ✅ Logout works

### Email Testing
- ✅ Email sent on quiz completion
- ✅ Email contains correct information
- ✅ Email delivered to ikhmal@agtgenetics.com

### Security Testing
- ✅ Admin routes protected
- ✅ Input validation working
- ✅ No SQL injection vulnerabilities
- ✅ Password properly hashed

### Responsive Testing
- ✅ Mobile view (< 640px)
- ✅ Tablet view (640px - 1024px)
- ✅ Desktop view (> 1024px)

---

## 17. ADDITIONAL FEATURES (Optional/Future)

### Nice-to-Have Features
1. **Timer**: Add optional timer per question
2. **Question Shuffle**: Randomize question order
3. **Leaderboard**: Show top scorers (with permission)
4. **Email to Participants**: Send certificate to participant's email
5. **Progress Saving**: Save partial progress (auto-save)
6. **Analytics**: Track common wrong answers
7. **Multi-language**: Support for other languages
8. **Dark Mode**: Toggle for dark theme
9. **Certificate Verification**: QR code with unique ID
10. **Batch Certificate Download**: Admin downloads all certificates

---

## 18. ACCESSIBILITY (A11Y)

### Requirements
- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Screen reader friendly
- Color contrast ratio (WCAG AA minimum)
- Alt text for all images
- Focus indicators on all interactive elements

---

## 19. PERFORMANCE OPTIMIZATIONS

### Best Practices
- Image optimization (Next.js Image component)
- Code splitting and lazy loading
- Minimize bundle size
- Server-side rendering for landing page
- Client-side rendering for quiz (better UX)
- Database query optimization
- Caching strategies

---

## 20. DOCUMENTATION

### Required Documentation
1. **README.md**: Setup instructions, environment variables, deployment
2. **API Documentation**: Document all API endpoints
3. **Admin Guide**: How to use admin dashboard
4. **User Guide**: How to take the quiz (optional)

---

## 21. SUPPORT & MAINTENANCE

### Post-Launch
- Monitor email deliverability
- Check database storage limits
- Review quiz analytics
- Update questions as needed (admin feature for future)
- Regular security updates

---

## DELIVERABLES

### Final Deliverables
1. ✅ Fully functional web application
2. ✅ Deployed on Vercel with live URL
3. ✅ Admin dashboard with full functionality
4. ✅ Certificate generation system
5. ✅ Email notification system
6. ✅ Source code repository (GitHub)
7. ✅ Documentation (README + setup guide)
8. ✅ Environment variables template

---

## DEPLOYMENT COMMANDS

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Deploy to Vercel
vercel --prod
```

---

## CONTACT & SUPPORT

**Project Owner:** AGT Business Development  
**Email:** ikhmal@agtgenetics.com  
**Admin Credentials:**
- Username: AGT_BD
- Password: AGT248

---

**End of Specification Document**

This specification provides a complete blueprint for building the AGT Affiliate Certification Quiz Webapp. Follow the implementation phases sequentially for best results. Good luck! 🚀
