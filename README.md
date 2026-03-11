# Project 6: Datepicker UI

## 📌 Deskripsi
Datepicker component dengan desain modern dan interactive untuk memilih tanggal. Menggunakan CSS Grid untuk calendar layout 7 kolom (days of week), dengan multiple date states (today, selected, disabled), dan UI yang clean dan user-friendly.

## 🎯 Tujuan Belajar
- Memahami CSS Grid untuk calendar layout (7 columns)
- Implementasi aspect-ratio untuk square buttons
- Multiple state styling (today, selected, disabled, weekend)
- CSS nth-child selectors untuk weekend styling
- Button focus states untuk accessibility
- Calendar component structure
- Date navigation UI (month/year header)
- Interactive hover effects untuk date selection

## 🛠️ Teknologi
- HTML5
- CSS3

## 📂 Struktur Project
```
project-datepicker/
├── index.html          # Struktur datepicker component
├── style.css           # Styling dan layout
└── README.md           # Dokumentasi project
```

## 🌟 Fitur

### Calendar Layout
- **7-Column Grid**: Calendar grid dengan 7 kolom untuk days of week
- **Day Names Header**: Sun, Mon, Tue, Wed, Thu, Fri, Sat
- **Month/Year Display**: "January 2025" di header
- **Navigation Arrows**: Previous/Next month buttons (UI only)
- **Square Date Cells**: Aspect ratio 1:1 untuk circular buttons

### Date States
- **Today**: Background biru muda dengan ring biru (#3b82f6)
- **Selected**: Background gradient purple (matching theme)
- **Disabled**: Dates dari previous/next month (gray, opacity 0.4)
- **Weekend**: Sunday & Saturday dengan warna merah
- **Hover**: Gray background dengan scale animation

### User Interface
- **Header**: Gradient purple dengan centered month/year
- **Navigation Buttons**: Circular buttons dengan hover effects
- **Footer Actions**: Cancel, Today, Confirm buttons
- **Selected Date Display**: Shows formatted date (e.g., "Friday, January 31, 2025")
- **Smooth Transitions**: All interactions animated

### Interactive Elements
- **Clickable Dates**: Setiap tanggal adalah button yang clickable
- **Hover Effects**: Scale up animation saat hover
- **Focus States**: Keyboard navigation support dengan outline
- **Responsive Design**: Adapts untuk mobile devices

## 📚 CSS Concepts yang Dipelajari

### 1. CSS Grid untuk Calendar (7 Kolom)
```css
.calendar-header {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 0.5rem;
}

.calendar-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 0.5rem;
}
```
**Konsep**:
- `repeat(7, 1fr)`: 7 kolom dengan lebar sama
- `1fr`: 1 fraction unit (equal distribution)
- Perfect untuk calendar layout (7 days per week)
- Automatic wrapping ke baris baru setelah 7 items

### 2. Aspect Ratio untuk Square Buttons
```css
.calendar-day {
    aspect-ratio: 1;  /* Width = Height */
    border-radius: 50%;  /* Perfect circle */
}
```
**Kegunaan**:
- Bikin button square tanpa set height manual
- Otomatis responsive
- Combined dengan border-radius 50% = perfect circle

### 3. nth-child untuk Weekend Styling
```css
/* Sunday: 1st, 8th, 15th, 22nd, 29th... */
.calendar-day:nth-child(7n+1) {
    color: #dc2626;
}

/* Saturday: 7th, 14th, 21st, 28th... */
.calendar-day:nth-child(7n) {
    color: #dc2626;
}
```
**Pattern**:
- `7n+1`: Setiap ke-7 dimulai dari 1 (Sunday)
- `7n`: Setiap ke-7 (Saturday)
- Automatic weekend coloring tanpa class tambahan

### 4. Multiple State Styling dengan Classes
```css
.calendar-day { }              /* Base state */
.calendar-day.today { }        /* Today state */
.calendar-day.selected { }     /* Selected state */
.calendar-day.disabled { }     /* Disabled state */
```
**State Management**:
- Base class untuk default styling
- Modifier classes untuk different states
- Can combine: `.calendar-day.selected:hover`

### 5. Flexbox untuk Header Layout
```css
.datepicker-header {
    display: flex;
    justify-content: space-between;  /* Space between elements */
    align-items: center;             /* Vertical centering */
}

.current-month {
    flex: 1;           /* Take remaining space */
    text-align: center; /* Center text */
}
```
**Layout Pattern**:
- Button (left) | Title (center) | Button (right)
- Flex untuk distribute space
- Perfect symmetry

### 6. Box Shadow untuk Visual Hierarchy
```css
.calendar-day.today {
    box-shadow: 0 0 0 2px #3b82f6;  /* Ring effect */
}

.calendar-day.selected {
    box-shadow: 0 4px 10px rgba(102, 126, 234, 0.4);  /* Depth */
}
```
**Shadow Types**:
- `0 0 0 2px`: Ring/outline effect (no blur)
- `0 4px 10px`: Elevation shadow (with blur)

### 7. CSS Transitions untuk Smooth Interactions
```css
.calendar-day {
    transition: all 0.2s ease;
}

.calendar-day:hover {
    transform: scale(1.15);  /* Grow 15% */
    background-color: #e5e7eb;
}
```

### 8. Gradient Backgrounds
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```
- Header gradient
- Selected date gradient
- 135deg diagonal direction

## 🎨 Color Scheme

### Primary Colors
- **Header Gradient**: `#667eea` to `#764ba2` (Purple)
- **Selected Date**: Same gradient
- **Today Indicator**: `#3b82f6` (Blue) with `#dbeafe` background
- **Weekend**: `#dc2626` (Red)

### Neutral Colors
- **Text Primary**: `#1f2937` (Dark gray)
- **Text Secondary**: `#6b7280` (Medium gray)
- **Disabled**: `#d1d5db` (Light gray)
- **Background**: White
- **Hover**: `#e5e7eb` (Very light gray)

### State Colors
- **Today Background**: `#dbeafe` (Light blue)
- **Today Ring**: `#3b82f6` (Blue)
- **Selected**: Purple gradient
- **Disabled**: Gray with 40% opacity

## 🏗️ Component Structure

### HTML Hierarchy
```
.datepicker-card
  ├── .datepicker-header
  │     ├── button.nav-button (Previous)
  │     ├── h2.current-month
  │     └── button.nav-button (Next)
  ├── .calendar
  │     ├── .calendar-header
  │     │     └── .day-name (x7)
  │     └── .calendar-grid
  │           └── button.calendar-day (x35-42)
  ├── .datepicker-footer
  │     ├── button.cancel
  │     ├── button.today-button
  │     └── button.confirm
  └── .selected-date-display
        ├── p.label
        └── p.selected-date
```

## 📅 Calendar Grid Logic

### Struktur Grid
- **7 columns**: Sunday - Saturday
- **5-6 rows**: Typical month needs 5-6 weeks
- **35-42 cells total**: Including previous/next month dates

### Example: January 2025
```
Sun Mon Tue Wed Thu Fri Sat
29  30  31   1   2   3   4   <- Week 1 (starts Wednesday)
 5   6   7   8   9  10  11   <- Week 2
12  13  14  15  16  17  18   <- Week 3
19  20  21  22  23  24  25   <- Week 4
26  27  28  29  30  31   1   <- Week 5
```
- Disabled: 29, 30, 31 (December)
- Disabled: 1 (February)
- Active: 1-31 (January)

## 🚀 Cara Menjalankan
1. Clone atau download repository
2. Buka file `index.html` di browser
3. Hover dates untuk melihat hover effects
4. Click navigation arrows (UI only, belum functional)

## 📱 Responsive Breakpoints

### Desktop (> 480px)
- Full calendar size
- Spacious padding
- Larger touch targets

### Mobile (≤ 480px)
- Smaller padding
- Reduced gaps
- Optimized button sizes
- Footer buttons stack vertically

## ✅ Validasi
- HTML: Divalidasi dengan [W3C Markup Validator](https://validator.w3.org/)
- CSS: Divalidasi dengan [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)

## 🎓 Key Learnings

### Calendar Design Principles
1. **7-Column Grid**: Natural fit untuk days of week
2. **Square Cells**: Visual balance dan consistency
3. **Clear States**: Today, selected, disabled harus jelas
4. **Weekend Distinction**: Red color untuk easy scanning
5. **Hover Feedback**: User tau element is clickable

### CSS Grid Mastery
1. **repeat() Function**: Efficient column definition
2. **fr Unit**: Flexible fraction-based sizing
3. **Auto Layout**: Grid automatically wraps items
4. **Gap Property**: Modern spacing (better than margins)

### State Management (CSS Only)
1. **Multiple Classes**: `.calendar-day.today.selected`
2. **State Priority**: More specific selector wins
3. **Hover States**: `:hover:not(:disabled)`
4. **Focus States**: Accessibility consideration

### Interactive Design
1. **Visual Feedback**: Scale, background changes
2. **Smooth Transitions**: Not instant, not too slow (0.2s)
3. **Touch Targets**: Minimum 40x40px for mobile
4. **Keyboard Navigation**: Focus states untuk accessibility

## 🔧 Customization Guide

### Mengganti Bulan/Tahun
Edit HTML di `.current-month`:
```html
<h2 class="current-month">February 2025</h2>
```

### Mengganti Today Date
Pindahkan class `today` ke tanggal lain:
```html
<button class="calendar-day today">15</button>
```

### Mengganti Selected Date
Pindahkan class `selected` ke tanggal lain:
```html
<button class="calendar-day selected">20</button>
```

Dan update display:
```html
<p class="selected-date">Tuesday, February 20, 2025</p>
```

### Mengganti Warna Tema
```css
/* Header & Selected */
background: linear-gradient(135deg, #your-color1 0%, #your-color2 100%);

/* Today Indicator */
.calendar-day.today {
    background-color: #your-light-color;
    box-shadow: 0 0 0 2px #your-color;
}
```

### Menambah/Mengurangi Dates
Sesuaikan jumlah `<button class="calendar-day">` di grid:
- Typical month: 35-42 buttons
- Include previous month's last days
- Include next month's first days

## 💡 Use Cases

Component ini cocok untuk:
- **Booking Systems**: Hotel, flight, appointment booking
- **Date Pickers**: Forms dengan date input
- **Event Calendars**: Schedule displays
- **Dashboard Widgets**: Date selection tools
- **Task Management**: Due date selectors

## 📝 Best Practices

### Accessibility
- **Semantic HTML**: `<button>` untuk clickable dates
- **ARIA Labels**: Navigation buttons dengan descriptive labels
- **Focus States**: Clear keyboard navigation
- **Color Contrast**: Sufficient contrast ratios

### User Experience
- **Clear States**: Obvious difference between states
- **Hover Feedback**: Immediate visual response
- **Touch Targets**: Large enough untuk mobile (aspect-ratio helps)
- **Consistent Spacing**: Uniform gaps dan padding

### Code Organization
- **Modular CSS**: Separate sections dengan comments
- **Reusable Classes**: `.calendar-day` for all dates
- **State Modifiers**: `.today`, `.selected`, `.disabled`
- **Consistent Naming**: BEM-like structure

## 🔗 Link Terkait
- [Project 1: Single Page CV](https://github.com/aguskrnwn0201-cmd/project-cv)
- [Project 2: Basic HTML Website](https://github.com/aguskrnwn0201-cmd/project-basic-website)
- [Project 3: Personal Portfolio](https://github.com/aguskrnwn0201-cmd/project-portfolio)
- [Project 4: Changelog Component](https://github.com/aguskrnwn0201-cmd/project-changelog)
- [Project 5: Testimonial Cards](https://github.com/aguskrnwn0201-cmd/project-testimonial-cards)
- Roadmap: [roadmap.sh](https://roadmap.sh)

## 📅 Timeline
- **Dimulai**: Maret 2025
- **Selesai**: Maret 2025
- **Status**: ✅ Completed

## 🚀 Next Steps
Project 7: Accessible Form UI - Fokus pada form accessibility, ARIA labels, keyboard navigation, dan form validation!

## 💡 Future Improvements
- [ ] JavaScript functionality untuk actual date selection
- [ ] Month/year navigation (clicking arrows)
- [ ] Date range selection
- [ ] Disable specific dates (e.g., past dates, holidays)
- [ ] Multi-month view
- [ ] Year/month picker dropdown
- [ ] Animation saat change month
- [ ] Touch swipe untuk mobile navigation
- [ ] Localization (different languages/date formats)
- [ ] Custom date formats
- [ ] Min/max date constraints

## 🏆 Achievements

Dengan menyelesaikan project ini, kamu telah menguasai:
- ✅ **CSS Grid Advanced**: 7-column calendar layout
- ✅ **Multiple State Styling**: today, selected, disabled, weekend
- ✅ **nth-child Selectors**: Automatic weekend coloring
- ✅ **Aspect Ratio**: Square buttons that are responsive
- ✅ **Complex Component**: Multi-part UI component
- ✅ **Accessibility Basics**: Focus states, semantic HTML

---


**Achievement Unlocked**: 📅 Calendar Component Master