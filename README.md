# Golden Fork Restaurant Website

A modern, responsive restaurant website built for Golden Fork Restaurant in Dar es Salaam, Tanzania. The project presents the restaurant's identity, menu offerings, services, customer testimonials, and location through a polished digital experience.

## 1. Overview

Golden Fork is a restaurant website designed to provide visitors with an accessible way to explore the restaurant, discover featured dishes, browse the complete menu, and find essential contact and location information.

The application uses a component-based React architecture with TypeScript, allowing the website to be organized into reusable sections and maintainable UI components.

**Project Type:** Restaurant Website  
**Application:** Frontend Web Application  
**Location:** Dar es Salaam, Tanzania

## 2. Core Features

- **Restaurant Landing Page:** A full-screen hero section introducing the restaurant and its dining experience.
- **Restaurant Information:** Displays the restaurant's story, background, and key information.
- **Featured Menu:** Highlights selected dishes with descriptions, categories, images, and prices.
- **Complete Menu:** Provides a separate menu view organized into food and beverage categories.
- **Service Information:** Presents dine-in, drive-through, and delivery service descriptions.
- **Customer Testimonials:** Displays sample customer reviews and restaurant rating information.
- **Location Information:** Shows the restaurant's address, telephone number, opening hours, and an embedded Google Map.
- **Responsive Navigation:** Includes desktop navigation and a mobile navigation menu.
- **Contact Shortcuts:** Provides a telephone link that allows visitors to initiate a call from supported devices.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| TypeScript 5 | Static typing and maintainable application code |
| Vite 6 | Development server and production build tooling |
| Lucide React | Interface icons |
| Tailwind CSS CDN | Utility-based styling |
| Google Maps Embed | Embedded restaurant location |
| Google Fonts | Typography using Playfair Display and Inter |

## 4. System Architecture

The application follows a component-based frontend architecture.

The main `App.tsx` component manages the current page view and renders the appropriate components.

The website has two primary views:

1. **Home View:** Displays the landing page and its restaurant information sections.
2. **Full Menu View:** Displays the complete menu, grouped by category.

React state is used to switch between these views. Navigation and individual sections are separated into reusable components to keep the application organized.

## 5. Component Architecture

The application is organized into the following major components:

| Component | Responsibility |
|---|---|
| `App.tsx` | Main application component and view management |
| `Navbar.tsx` | Navigation, mobile menu, and scroll-based styling |
| `Hero.tsx` | Landing page introduction and primary navigation link |
| `About.tsx` | Restaurant background and information |
| `Menu.tsx` | Featured dishes and full-menu navigation |
| `FullMenu.tsx` | Complete categorized restaurant menu |
| `Services.tsx` | Restaurant service descriptions |
| `Reviews.tsx` | Customer testimonial presentation |
| `Location.tsx` | Contact information, opening hours, and embedded map |
| `Footer.tsx` | Footer navigation, contact information, and social links |

## 6. Menu Data Management

Menu content is maintained in a centralized `constants.tsx` file.

The application uses two main data collections:

- `FEATURED_MENU`: Contains selected dishes displayed on the homepage, including names, descriptions, prices, categories, and image URLs.
- `FULL_MENU_DATA`: Contains the complete menu organized into categories such as starters, BBQ and grills, Tanzanian specials, international favorites, and beverages.

TypeScript interfaces defined in `types.ts` provide structures for menu items, reviews, and navigation links.

This approach separates content from presentation and makes menu updates easier to manage.

## 7. Navigation and State Management

The application uses React's `useState` hook to manage the active website view.

The main view state supports:

- `home`
- `full-menu`

The navigation component also manages:

- Mobile navigation visibility.
- Scroll position detection.
- Navigation behavior when switching between the homepage and full menu.

The application uses React component state rather than an external state-management library.

## 8. UI and Design Architecture

The visual design focuses on a modern restaurant identity using a gold, dark, and light color palette.

Key design elements include:

- Playfair Display and Inter typography.
- Responsive grid layouts.
- Restaurant and food imagery.
- Hover transitions and interactive visual feedback.
- Full-screen hero presentation.
- Mobile navigation layout.
- Embedded Google Maps location display.

Tailwind utility classes are used throughout the components, with the Tailwind configuration defined in the HTML document and loaded through the CDN.

## 9. External Resources and Integrations

The current application uses external resources for selected website content and presentation.

| Resource | Usage |
|---|---|
| Google Maps Embed | Restaurant location display |
| Google Fonts | Website typography |
| Unsplash | Food imagery |
| External image URL | Hero background image |
| Lucide React | Interface icons |

These resources are loaded by the frontend. The application does not currently implement a backend service or database integration.

## 10. Project Structure

```text
Golden-Fork/
│
├── components/
│   ├── About.tsx
│   ├── Footer.tsx
│   ├── FullMenu.tsx
│   ├── Hero.tsx
│   ├── Location.tsx
│   ├── Menu.tsx
│   ├── Navbar.tsx
│   ├── Reviews.tsx
│   └── Services.tsx
│
├── App.tsx
├── constants.tsx
├── types.ts
├── index.html
├── index.tsx
├── metadata.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── .gitignore
└── README.md
```

## 11. Local Development Setup

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ibrahgraphix/Golden-Fork.git
```

### 2. Navigate into the project

```bash
cd Golden-Fork
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The Vite development server is configured to run on port `3000`.

### 5. Create a production build

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

## 12. Engineering Considerations and Future Improvements

The current implementation provides a frontend foundation for a restaurant's digital presence. The following improvements could extend its functionality:

- **Online Ordering:** Implement a functional ordering workflow with cart management and order submission.
- **Reservation Management:** Add table reservations with date, time, and customer information.
- **Backend Integration:** Introduce APIs and server-side functionality for managing restaurant data and customer requests.
- **Database Integration:** Store menu items, orders, reservations, and customer information persistently.
- **Payment Integration:** Support secure online payment processing.
- **Content Management:** Allow authorized restaurant staff to update menu items, prices, and other website content.
- **Newsletter Functionality:** Connect the newsletter form to a mailing-list service.
- **Functional Navigation Actions:** Connect the directions and menu action buttons to their intended destinations.
- **Styling Improvements:** Move styling configuration into a maintainable local setup rather than relying on the Tailwind CDN.

**Current Scope:** The repository implements the frontend presentation and navigation experience. It does not currently include backend APIs, database persistence, authentication, online ordering, payment processing, or reservation management.

## 15. Author

**Ibrahim Suphian Shelukindo**

Full-Stack Developer

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [@ibrahim-shelukindo](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/)
