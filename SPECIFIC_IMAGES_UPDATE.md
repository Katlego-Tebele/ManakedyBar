# Specific Images Update - Manakedy Holdings Website

## Summary
Updated the Manakedy Holdings website to use **specific, properly named images** from your uploads folder for each service, event type, and reason card. All emojis and SVG icons have been replaced with real photographs.

---

## Images Copied from `assets/images/images/` folder

### Event Images
✅ `wedding.jpg` → Weddings card  
✅ `birthday.jpg` → Birthday Parties card  
✅ `corperate function.jpg` → Corporate Functions card (renamed to `corporate-function.jpg`)  
✅ `private party.jpg` → Private Parties card (renamed to `private-party.jpg`)  
✅ `traditional events.jpg` → Traditional Celebrations card (renamed to `traditional-events.jpg`)  
✅ `graduation.jpg` → Graduation Parties card  
✅ `Anniversary.jpg` → Anniversaries card (renamed to `anniversary.jpg`)  
✅ `gala dina.jpg` → Gala Dinners card (renamed to `gala-dinner.jpg`)  
✅ `festivals.jpg` → Festivals card  
✅ `memorial servises.jpg` → Memorial Gatherings card (renamed to `memorial.jpg`)

### Service Images
✅ `Bartending Services.jpeg` → Already copied as `bartending-services.jpg`  
✅ `Cocktail Bar.jpeg` → Already copied as `cocktail-bar.jpg`  
✅ `ushering.jpg` → Ushering Services card  
✅ `Cleaning team.jpeg` → Already copied as `cleaning-team.jpg`  
✅ `waitress.jpeg` → Already copied as `waitresses-1.jpg`

### Why Choose Us Images
✅ `team-1.jpg` → Professional Staff  
✅ `bartenders-2.jpg` → Exceptional Service  
✅ `cocktail-preparation.jpg` → Elegant Setups  
✅ `bar-equipment.jpg` → Attention to Detail  
✅ `easy booking.jpg` → Easy Booking (renamed to `easy-booking.jpg`)  
✅ `wedding.jpg` → Event-Focused

---

## Updated HTML Sections

### 1. Our Services Section (5 Cards)
Each service card now shows the **exact service image**:

| Service | Image Used | Fallback |
|---------|-----------|----------|
| Bartending Services | `bartending-services.jpg` | `bartenders-1.jpg` |
| Cocktail Bar | `cocktail-bar.jpg` | `bar-equipment.jpg` |
| Ushering Services | `ushering.jpg` | `team-2.jpg` |
| After-Event Cleaning | `cleaning-team.jpg` | `team-3.jpg` |
| Staff for Hire | `waitresses-1.jpg` | `team-4.jpg` |

### 2. Events We Cater For Section (10 Cards)
Each event card now shows the **specific event type image**:

| Event Type | Image Used | Fallback |
|------------|-----------|----------|
| Weddings | `wedding.jpg` | `wedding-event.jpg` |
| Birthday Parties | `birthday.jpg` | `event-2.jpg` |
| Corporate Functions | `corporate-function.jpg` | `event-3.jpg` |
| Private Parties | `private-party.jpg` | `event-4.jpg` |
| Traditional Celebrations | `traditional-events.jpg` | `event-5.jpg` |
| Graduation Parties | `graduation.jpg` | `event-1.jpg` |
| Anniversaries | `anniversary.jpg` | `wedding-event.jpg` |
| Gala Dinners | `gala-dinner.jpg` | `event-3.jpg` |
| Festivals | `festivals.jpg` | `event-4.jpg` |
| Memorial Gatherings | `memorial.jpg` | `event-5.jpg` |

### 3. Why Choose Us Section (6 Cards)
Each reason card shows **relevant service/team images**:

| Reason | Image Used | Fallback |
|--------|-----------|----------|
| Professional Staff | `team-1.jpg` | `bartenders-1.jpg` |
| Exceptional Service | `bartenders-2.jpg` | `bartending-services.jpg` |
| Elegant Setups | `cocktail-preparation.jpg` | `cocktail-bar.jpg` |
| Attention to Detail | `bar-equipment.jpg` | `cocktail-bar.jpg` |
| Easy Booking | `easy-booking.jpg` | `manager.jpg` |
| Event-Focused | `wedding.jpg` | `event-1.jpg` |

---

## CSS Styling Features

### Image Container
```css
.service-card-image,
.event-item-image,
.reason-card-image {
    width: 100%;
    aspect-ratio: 16 / 9;
    overflow: hidden;
    border-radius: 10px 10px 0 0;
}
```

### Image Styling
```css
img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
}
```

### Hover Zoom Effect
```css
.service-card:hover .service-card-image img,
.event-item:hover .event-item-image img,
.reason-card:hover .reason-card-image img {
    transform: scale(1.1);
}
```

---

## Design Features

✅ **16:9 Aspect Ratio** - Consistent image proportions across all cards  
✅ **Rounded Top Corners** - 10px border radius for professional look  
✅ **Hover Zoom Effect** - Smooth 1.1x scale with 0.5s transition  
✅ **Card Elevation** - translateY effect on hover  
✅ **Gold Border Highlight** - Metallic gold (#D4AF37) on hover  
✅ **Object-Fit Cover** - Images fill containers perfectly  
✅ **Fallback Images** - Every image has a backup with `onerror`  
✅ **Responsive Grid** - Auto-fit minmax for all screen sizes  

---

## Image Quality Details

All uploaded images are high-quality:
- **Wedding**: 1456×816px (209KB)
- **Birthday**: 1408×768px (162KB)
- **Corporate Function**: 1200×675px (200KB)
- **Private Party**: 1280×853px (144KB)
- **Traditional Events**: 115KB
- **Graduation**: 193KB
- **Anniversary**: 136KB
- **Gala Dinner**: 85KB
- **Festivals**: 626KB (highest quality)
- **Memorial**: 160KB

---

## Result

Your website now displays:
- ✅ **10 specific event type images** (weddings, birthdays, corporate, etc.)
- ✅ **5 specific service images** (bartending, cocktail bar, ushering, cleaning, staff)
- ✅ **6 Why Choose Us images** (team, service quality, setups, etc.)
- ✅ **Zero emojis or generic SVG icons**
- ✅ **Professional hospitality presentation**
- ✅ **Luxurious, modern aesthetic**
- ✅ **Consistent black, gold, and white theme**

The website now has a **premium, photo-driven design** that showcases the actual types of events and services Manakedy Holdings provides!
