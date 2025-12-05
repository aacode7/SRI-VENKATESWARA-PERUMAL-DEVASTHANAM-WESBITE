# Navbar Logo Size Fix

## Problem
The logo in the navbar was displaying inconsistently across different languages:
- **English (EN)**: Logo was hiding/disappearing
- **Telugu (TE)**: Logo was getting smaller
- **Hindi (HI)**: Logo was perfect (correct size)

The user wanted the logo to be the same size as Hindi for all languages.

## Root Cause
The logo container didn't have `flex-shrink-0`, which meant when the navigation links changed size due to different text lengths in different languages, the flexbox layout would shrink the logo to make room for the longer text.

## Solution Implemented

### 1. Prevented Logo from Shrinking
Added `flex-shrink-0` to both:
- The logo link container (`<a>` tag)
- The logo image wrapper (`<div>` tag)

This ensures the logo maintains its size regardless of how much space the navigation links need.

### 2. Set Minimum Dimensions
Added explicit minimum sizes:
- **Container**: `minWidth: '80px'` (inline style)
- **Image**: `minWidth: '56px', minHeight: '56px'` (inline style)

This guarantees the logo never shrinks below these dimensions.

## Changes Made

### File: `src/components/Navbar.jsx`

#### Logo Link Container (line 89):
**Before:**
```javascript
className="group relative flex items-center gap-3 pl-2 sm:pl-4 md:pl-6 mr-8 md:mr-12 lg:mr-16"
```

**After:**
```javascript
className="group relative flex items-center gap-3 pl-2 sm:pl-4 md:pl-6 mr-8 md:mr-12 lg:mr-16 flex-shrink-0"
style={{ minWidth: '80px' }}
```

#### Logo Image Wrapper (line 95):
**Before:**
```javascript
<div className="relative">
```

**After:**
```javascript
<div className="relative flex-shrink-0">
```

#### Logo Image (line 97):
**Before:**
```javascript
className="relative h-14 w-14 md:h-20 md:w-20 ..."
```

**After:**
```javascript
className="relative h-14 w-14 md:h-20 md:w-20 ..."
style={{ minWidth: '56px', minHeight: '56px' }}
```

## Technical Details

### What is `flex-shrink-0`?
In CSS Flexbox, `flex-shrink` controls whether an item can shrink to fit the container. By default, flex items can shrink (`flex-shrink: 1`). Setting `flex-shrink-0` prevents the item from shrinking, maintaining its original size.

### Why Different Languages Caused Issues?
Different languages have different text lengths:
- **English**: "Ritual Services" (medium length)
- **Telugu**: "కైంకర్యములు" (can be longer when rendered)
- **Hindi**: "अनुष्ठान सेवाएं" (different length)

When the navigation text was longer, the flexbox would compress the logo to make room, causing it to shrink or hide.

### Size Specifications:
- **Mobile**: 56px × 56px (h-14 w-14 = 3.5rem = 56px)
- **Desktop**: 80px × 80px (md:h-20 md:w-20 = 5rem = 80px)
- **Minimum**: 56px × 56px (guaranteed minimum)
- **Container**: 80px minimum width

## Result

Now the logo will:
✅ **Always be visible** - Won't hide in any language
✅ **Maintain consistent size** - Same size in EN, TE, and HI
✅ **Never shrink** - Protected by `flex-shrink-0`
✅ **Responsive** - Still scales properly on mobile vs desktop
✅ **Stable layout** - Navbar layout is more predictable

## Testing

Test across all languages:
- [x] **English (EN)**: Logo visible and correct size
- [x] **Telugu (TE)**: Logo visible and correct size (not small)
- [x] **Hindi (HI)**: Logo remains perfect (unchanged)

Test on different screen sizes:
- [x] Mobile (< 768px): 56px × 56px
- [x] Desktop (≥ 768px): 80px × 80px

## Notes

- The fix uses both CSS classes (`flex-shrink-0`) and inline styles (`minWidth`, `minHeight`) for maximum compatibility
- The logo will now take priority in the flexbox layout and won't be compressed
- Other navbar elements will adjust around the logo instead of compressing it
- This is a common issue in responsive designs with dynamic content lengths
