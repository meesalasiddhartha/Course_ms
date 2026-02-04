# Testing Guide - URL-Driven Registration Flow

## Quick Test URLs

Test these URLs directly in your browser to verify the implementation:

### 1. Start Registration Flow
```
http://localhost:5173/registration
```
**Expected**: Program selection page (Cohort/Workshop/On-Demand)

### 2. Program Type Selection
```
http://localhost:5173/registration/cohort
```
**Expected**: Specific course selection page for cohort programs

### 3. Course Registration Form (Direct Link)
```
http://localhost:5173/registration/cohort/ai-in-web-development
```
**Expected**: 
- Personal details form
- Course title auto-populated
- Data persists if you refresh the page

### 4. Assessment Page (Direct Link)
```
http://localhost:5173/registration/cohort/ai-in-web-development/assessment
```
**Expected**: Assessment questions page

### 5. Success Page
```
http://localhost:5173/registration/cohort/ai-in-web-development/success
```
**Expected**: Registration success confirmation

## Complete Flow Test

1. **Navigate to**: `http://localhost:5173/registration`
2. **Click**: "Cohort Program"
3. **Verify URL changes to**: `/registration/cohort`
4. **Select a course** and click "Continue to Registration"
5. **Verify URL changes to**: `/registration/cohort/{course-slug}`
6. **Fill in personal details** and submit
7. **Verify URL changes to**: `/registration/cohort/{course-slug}/assessment`
8. **Complete assessment** and submit
9. **Verify URL changes to**: `/registration/cohort/{course-slug}/success`

## Data Persistence Test

1. Navigate to `/registration/cohort/ai-in-web-development`
2. Fill in some form fields (name, email, etc.)
3. **Refresh the page** (F5)
4. **Verify**: All filled data is still present
5. **Open DevTools** → Application → Local Storage
6. **Find key**: `ottolearn_reg_draft`
7. **Verify**: Contains your registration data

## Direct Link Test (QR Code Simulation)

1. **Clear localStorage**: DevTools → Application → Local Storage → Clear All
2. **Navigate directly to**: `http://localhost:5173/registration/cohort/ai-in-web-development`
3. **Verify**: 
   - Course title appears in the form
   - Form is ready to fill
   - No errors in console

## Back Navigation Test

1. Navigate through the full flow to the assessment page
2. **Click browser back button**
3. **Verify**: Returns to registration form with data intact
4. **Click back again**
5. **Verify**: Returns to course selection
6. **Click back again**
7. **Verify**: Returns to program selection

## Course Details Page Test

1. Navigate to a course details page (e.g., `/course/ai-in-web-development`)
2. **Find**: "Register Now" button (white button with red border)
3. **Click**: "Register Now"
4. **Verify**: Navigates to `/registration/cohort/ai-in-web-development`

## Scroll Behavior Test

1. Navigate through the registration flow
2. **Verify**: Page automatically scrolls to top on each URL change
3. **No "jumping" or "shaking"** should occur

## localStorage Cleanup Test

1. Complete the entire registration flow
2. Reach the success page
3. **Open DevTools** → Application → Local Storage
4. **Verify**: `ottolearn_reg_draft` key is **removed**

## Edge Cases to Test

### Invalid Slug
```
http://localhost:5173/registration/cohort/invalid-course-slug-123
```
**Expected**: Form loads but course data may not populate (check console for errors)

### Invalid Program Type
```
http://localhost:5173/registration/invalid-program
```
**Expected**: Should default to cohort or show course selection

### Missing Slug
```
http://localhost:5173/registration/cohort/
```
**Expected**: Should redirect or show course selection

## Browser Console Checks

Throughout testing, monitor the browser console for:
- ❌ No TypeScript errors
- ❌ No React warnings
- ❌ No API errors (except for intentionally invalid slugs)
- ✅ Successful API calls to `/api/registrations/offerings`

## Mobile Responsiveness Test

1. Open DevTools → Toggle device toolbar (Ctrl+Shift+M)
2. Test on different screen sizes:
   - Mobile (375px)
   - Tablet (768px)
   - Desktop (1920px)
3. **Verify**: All pages are responsive and usable

## Success Criteria

✅ All URLs are semantic and shareable
✅ Data persists across page refreshes
✅ Direct links work correctly
✅ Back/forward navigation works
✅ No manual scroll issues
✅ Build completes without errors
✅ No console errors during normal flow
✅ localStorage is cleaned up on success
