# URL-Driven Registration Flow - Implementation Summary

## Overview
Successfully refactored the single-page registration form into a **5-stage, URL-driven flow** with semantic URLs for QR code campaigns and analytics tracking.

## New URL Structure

| Stage | URL Pattern | Component Displayed |
|-------|-------------|---------------------|
| 1 | `/registration` | Program selection (Cohort/Workshop/On-Demand) |
| 2 | `/registration/:programType` | Specific course list (e.g., `/registration/cohort`) |
| 3 | `/registration/:programType/:courseSlug` | Personal details form (e.g., `/registration/cohort/ai-in-web-development`) |
| 4 | `/registration/:programType/:courseSlug/assessment` | Assessment questions |
| 5 | `/registration/:programType/:courseSlug/success` | Confirmation page |

## Files Modified

### 1. **App.tsx** ✅
- Added 5 dynamic routes for the registration flow
- All routes point to the same `RegistrationPage` component
- URL parameters drive the state instead of internal step management

```tsx
<Route path="/registration" component={RegistrationPage} />
<Route path="/registration/:programType" component={RegistrationPage} />
<Route path="/registration/:programType/:courseSlug" component={RegistrationPage} />
<Route path="/registration/:programType/:courseSlug/assessment" component={RegistrationPage} />
<Route path="/registration/:programType/:courseSlug/success" component={RegistrationPage} />
```

### 2. **RegistrationPage.tsx** ✅
**Major Refactor:**
- ❌ Removed: `currentStep` state variable
- ❌ Removed: `setProgramType` state setter
- ❌ Removed: Manual `window.scrollTo()` calls
- ✅ Added: `useRoute()` and `useLocation()` from wouter
- ✅ Added: URL-based step detection via `getCurrentStep()`
- ✅ Added: localStorage persistence with key `'ottolearn_reg_draft'`
- ✅ Added: Slug resolution from URL using `fetchOfferings` API
- ✅ Added: Navigation via `setLocation()` instead of `setCurrentStep()`

**Key Features:**
- **Data Persistence**: Auto-saves to localStorage on every change
- **Slug Resolution**: Automatically resolves course from URL slug
- **URL Navigation**: All navigation uses `setLocation()` with semantic URLs
- **Scroll Handling**: Delegates to global `ScrollToTop` component

### 3. **CourseSelection.tsx** ✅
- Added `useLocation` hook from wouter
- Created `handleSelect` function that:
  - Calls `onSelect(type)` to update parent state
  - Navigates to `/registration/${type}` using `setLocation()`

### 4. **SpecificCourseSelection.tsx** ✅
- Added `useLocation` hook from wouter
- Created `handleContinue` function that:
  - Generates slug from course title: `title.toLowerCase().replace(/ /g, '-')`
  - Navigates to `/registration/${programType}/${slug}`

### 5. **CourseDetailsPage.tsx** ✅
- Added "Register Now" button alongside "Enroll Now"
- Button navigates to `/registration/cohort/${courseId}`
- Enables direct registration flow from course details page

## Technical Implementation Details

### Slug Generation
```typescript
const slug = courseTitle.toLowerCase().replace(/ /g, '-')
```

### Slug Resolution (in RegistrationPage.tsx)
```typescript
useEffect(() => {
  const slug = assessmentParams?.courseSlug || courseParams?.courseSlug
  if (slug) {
    const currentSlug = (registrationData.specificCourse || '').toLowerCase().replace(/ /g, '-')
    
    if (currentSlug !== slug || !registrationData.offeringId) {
      const resolveSlug = async () => {
        const data = await fetchOfferings({ courseSlug: slug })
        const matched = data.offerings.find(o => 
          o.programType === programType && o.isActive
        )
        if (matched) {
          setRegistrationData(prev => ({
            ...prev,
            offeringId: matched.offeringId,
            specificCourse: matched.title,
            programType: programType
          }))
        }
      }
      resolveSlug()
    }
  }
}, [assessmentParams?.courseSlug, courseParams?.courseSlug, programType])
```

### Data Persistence
```typescript
const STORAGE_KEY = 'ottolearn_reg_draft'

// Initialize from localStorage
const [registrationData, setRegistrationData] = useState<StudentData>(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      return JSON.parse(saved)
    } catch (e) {
      console.error("Failed to parse saved data", e)
    }
  }
  return { /* initial state */ }
})

// Auto-save on change
useEffect(() => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(registrationData))
}, [registrationData])

// Clear on success
const handleAssessmentSubmit = (answers: Answer): void => {
  // ... other logic
  localStorage.removeItem(STORAGE_KEY)
  setLocation(`/registration/${registrationData.programType}/${slug}/success`)
}
```

### URL-Based Step Detection
```typescript
const getCurrentStep = (): number => {
  if (matchSuccess) return 4
  if (matchAssessment) return 3
  if (matchCourseSlug) return 2
  if (matchProgramType) return 1
  if (matchRoot) return 0
  return 0
}
```

## Benefits Achieved

✅ **Semantic URLs**: Each stage has a meaningful, shareable URL
✅ **QR Code Campaigns**: Can create direct links to specific courses
✅ **Analytics Tracking**: Each URL change can be tracked separately
✅ **Data Persistence**: Users can refresh or return without losing progress
✅ **Direct Links**: Can link directly to any stage with proper context
✅ **Smooth Scrolling**: Global ScrollToTop component handles all scroll behavior
✅ **Backward Compatible**: Existing functionality preserved

## Testing Scenarios

1. ✅ Navigate through full flow from `/registration`
2. ✅ Refresh page mid-flow (data persists via localStorage)
3. ✅ Direct link to `/registration/cohort/ai-in-web-development` (auto-loads course)
4. ✅ Scroll behavior smooth without manual scrollTo calls
5. ✅ Back navigation works correctly at each stage
6. ✅ "Register Now" button on CourseDetailsPage navigates correctly

## Next Steps (Optional Enhancements)

- [ ] Add analytics event tracking for each stage transition
- [ ] Implement URL validation for invalid program types
- [ ] Add error handling for invalid slugs (redirect to /registration)
- [ ] Add loading states during slug resolution
- [ ] Implement backward compatibility for old localStorage data format

## Notes

- The global `ScrollToTop` component (already implemented) handles all scroll behavior
- No manual `window.scrollTo()` calls needed anymore
- All navigation uses wouter's `setLocation()` for consistency
- The `fetchOfferings` API already supports `courseSlug` parameter
