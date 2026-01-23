# Admin Dashboard - Quick Start Guide

## Accessing the Dashboard

### From File Browser
1. The **File Browser** is your default view when you open the application
2. It shows your document folder structure with category filtering
3. Click on folders to navigate through your file system

### To Open Admin Dashboard
1. Look at the **left sidebar**
2. Click the **"📊 Admin Dashboard"** button at the top
3. The dashboard will load showing:
   - Key statistics cards
   - Document distribution by category
   - Storage breakdown
   - Missing compliance documents
   - Documents expiring soon
   - System health summary

## Dashboard Sections

### 1. Statistics Cards (Top Section)
Four cards showing:
- **📄 Total Documents**: 1,243 files total
- **💾 Total Storage Used**: 25.3 GB out of 100 GB
- **⚠️ Missing Compliance Docs**: 23 documents need action
- **⏰ Expiring Documents**: 47 will expire in next 30 days

Each card shows a trend indicator to track changes.

### 2. Documents by Category (Left Column)
Shows document count and storage per category:
- **PDFs**: 345 docs, 12.5 GB
- **Documents**: 289 docs, 4.8 GB
- **Spreadsheets**: 156 docs, 3.2 GB
- **Presentations**: 203 docs, 3.1 GB
- **Images**: 250 docs, 1.7 GB

Progress bars visualize storage consumption.

### 3. Storage Distribution Chart (Right Column)
Visual breakdown showing how much storage each category uses:
- Color-coded segments (Purple, Pink, Red, Orange, Green)
- Percentage and size displayed for each
- Quick reference legend below

### 4. Missing Compliance Documents (Left Column)
Table showing compliance gaps:
- **Employment Verification**: 12 missing (Due: Jan 25)
- **Right to Work Document**: 8 missing (Due: Feb 10)
- **Background Check**: 3 missing (Due: Jan 30)
- **Confidentiality Agreement**: 15 missing (Due: Feb 5)

### 5. Expiring Documents (Right Column)
List of documents expiring within 30 days with:
- Document name and owner
- Days remaining (color-coded)
  - 🔴 **High Priority** (0-7 days): Red
  - 🟠 **Medium Priority** (8-21 days): Orange
  - 🟢 **Low Priority** (22-30 days): Green

### 6. System Health Summary (Bottom)
Three health indicators:
- **Compliance Status**: 75% compliant
- **Document Expiry Status**: 82% valid
- **Storage Utilization**: 25% used (plenty available)

## Switching Views

### File Browser → Admin Dashboard
1. Click "📊 Admin Dashboard" in sidebar
2. The dashboard loads with all analytics
3. Category filters disappear (they only apply to File Browser)

### Admin Dashboard → File Browser
1. Click "📂 File Browser" in sidebar
2. Category filter options reappear in sidebar
3. You return to your file navigation

## Sidebar Features

### Navigation Buttons (Always Visible)
- 📂 **File Browser** - Click to manage files and folders
- 📊 **Admin Dashboard** - Click to view analytics

### Category Filters (File Browser Only)
When viewing File Browser:
- 📄 All Files
- 📁 Folders
- 📃 PDFs
- 📝 Documents
- 📊 Spreadsheets
- 🎯 Presentations
- 🖼️ Images

### Storage Section (Always Visible)
- Visual storage meter showing 25.3 GB / 100 GB used
- Percentage display

### Action Buttons (Always Visible)
- **⭐ Upgrade Storage** - Purchase more storage space
- **⚙️ Settings** - Configure application settings

## Color Legend

### Severity/Status Colors
- 🟣 **Purple (#667eea)**: Primary action/highlights
- 🔴 **Red (#ff6b6b)**: High priority/urgent alerts
- 🟠 **Orange (#ffa500)**: Medium priority/warnings
- 🟢 **Green (#4caf50)**: Good/healthy status
- 💗 **Pink (#764ba2)**: Secondary highlights

### Alert Indicators
- **High** (Red): Requires immediate attention
- **Medium** (Orange): Should address soon
- **Low** (Green): Monitor but not urgent

## Tips & Tricks

1. **Quick Dashboard Check**
   - Click Admin Dashboard to see system health at a glance
   - Use the statistics cards to monitor trends

2. **Compliance Tracking**
   - Check "Missing Compliance Documents" section regularly
   - Note due dates to plan ahead

3. **Expiration Management**
   - Sort by "Days Left" mentally to prioritize renewals
   - Red items need action within a week

4. **Storage Management**
   - Use category distribution to identify which file types use most space
   - Consider archiving old documents if storage gets low

5. **Mobile Viewing**
   - Dashboard works on tablets and phones
   - Sidebar converts to horizontal tabs on small screens
   - All content remains accessible and readable

## Data Updates

**Note**: Currently showing sample/mock data. Once connected to backend API:
- Statistics will update in real-time
- Compliance status will sync with HR system
- Expiration dates will pull from document metadata
- Storage metrics will reflect actual disk usage

## Need Help?

- Click **Settings (⚙️)** for application preferences
- All dashboard data is read-only (for viewing only)
- File modifications happen in File Browser view

---

**Last Updated**: January 22, 2026
**Dashboard Status**: ✅ Fully Functional
