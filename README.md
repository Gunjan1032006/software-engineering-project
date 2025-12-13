# Medical ERP System - HTML/CSS Implementation

This project contains responsive HTML and CSS implementations of 6 pages from the Medical ERP System Figma design.

## Pages Included

1. **signup.html** - User registration page
2. **login.html** - User login page
3. **admin-dashboard.html** - Admin dashboard with statistics and patient activities
4. **doctors-patient-list.html** - Doctors' view of patient list with pagination
5. **patient-profile.html** - Detailed patient profile with vitals and consultation form
6. **doctors-notes.html** - Doctor's notes form with multiple sections
7. **settings.html** - Settings page with profile, account, notifications, and preferences

## Files Structure

```
├── styles.css              # Shared CSS file with all common styles
├── signup.html            # Sign up page
├── login.html             # Login page
├── admin-dashboard.html   # Admin dashboard
├── doctors-patient-list.html  # Patient list for doctors
├── patient-profile.html   # Patient profile page
├── doctors-notes.html     # Doctor's notes page
└── README.md              # This file
```

## Features

- **Fully Responsive**: All pages are responsive and work on desktop, tablet, and mobile devices
- **Modern Design**: Clean, professional medical ERP interface
- **Reusable Components**: Shared CSS file with common components (buttons, inputs, cards, etc.)
- **Accessible**: Semantic HTML structure with proper labels and ARIA attributes
- **Cross-browser Compatible**: Works on all modern browsers

## Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## Color Scheme

The design uses a medical-themed color palette:

- **Primary**: #0E1680 (Dark Blue)
- **Primary Light**: #E5E7FB (Light Blue)
- **Success**: #C7FCD3 (Green)
- **Gray Scale**: Various shades from #101828 to #EAECF0
- **Background**: #FCFCFD (Light Gray)

## Usage

1. Open any HTML file in a web browser
2. All pages link to `styles.css` for styling
3. Images are loaded from Figma CDN (valid for 7 days)
4. For production, download and host images locally

## Navigation

All pages are now connected with proper navigation links:

### Authentication Flow
- **signup.html** → After signup, redirects to **admin-dashboard.html**
- **login.html** → After login, redirects to **admin-dashboard.html**
- Both pages have links to switch between Sign Up and Login

### Main Application Navigation
- **admin-dashboard.html** (Home/Dashboard)
  - Sidebar: Dashboard (active), Patient List, Settings, Log Out
  - "View All" link → **doctors-patient-list.html**
  - Patient names in table → **patient-profile.html**
  - Edit icons → **patient-profile.html**

- **doctors-patient-list.html** (Patient List)
  - Sidebar: Dashboard, Patient List (active), Settings, Log Out
  - Patient names → **patient-profile.html**
  - Edit icons → **patient-profile.html**

- **patient-profile.html** (Patient Profile)
  - Sidebar: Patient Overview (active), Doctor's Notes, Settings, Log Out
  - Breadcrumb: Patient list → Patients Details → Patient Name
  - "Add Medicine" button → **doctors-notes.html**

- **doctors-notes.html** (Doctor's Notes)
  - Sidebar: Patient Overview, Doctor's Notes (active), Triage, Settings, Log Out
  - "Save Notes" button → **patient-profile.html**

- **settings.html** (Settings)
  - Sidebar: Dashboard, Patient List, Settings (active), Log Out
  - Profile Settings: Change photo, name, email, phone, bio
  - Account Settings: Change password
  - Notification Settings: Toggle email, push, SMS, and patient update notifications
  - Preferences: Language, timezone, date format, theme
  - "Save Changes" button → **admin-dashboard.html**
  - "Cancel" button → **admin-dashboard.html**

### Navigation Features
- All sidebar menu items are clickable links
- Patient names in tables link to their profile pages
- Edit icons link to patient profile
- Breadcrumbs provide navigation context
- Log Out links redirect to login page
- Sidebar navigation is collapsible on mobile devices

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Notes

- Image URLs from Figma are temporary (7-day expiration)
- For production use, download all images and host them locally
- Form submissions are not functional (frontend only)
- All interactive elements are styled but may need JavaScript for full functionality

## Customization

To customize the design:

1. Modify CSS variables in `styles.css` (root section)
2. Update color values to match your brand
3. Adjust breakpoints in media queries
4. Modify component styles as needed

## Future Enhancements

- Add JavaScript for form validation
- Implement actual form submission
- Add interactive charts and graphs
- Implement sidebar collapse/expand functionality
- Add loading states and animations

