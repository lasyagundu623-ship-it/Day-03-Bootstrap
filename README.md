# Day 03 – Bootstrap 5 Responsive Landing Page

**Apex Lark Full Stack Development Internship Program**

## Objective
Build a fully responsive SaaS landing page for **BrightFlow** (a product of BrightPath Technologies) using Bootstrap 5's grid system, utility classes and pre-built components, with minimal custom CSS.

## Page Sections
Navbar · Hero · About · Services · Features · Pricing · Testimonials · FAQ · Contact · Footer

## Bootstrap 5 Components Used (12)
| # | Component | Where it is used |
|---|-----------|------------------|
| 1 | Navbar (collapsing, sticky, scrollspy) | Top navigation |
| 2 | Grid system (12-column, `row` / `col-*`) | Every section |
| 3 | Cards | Services, Pricing, Contact details |
| 4 | Buttons | Hero, Pricing, Forms |
| 5 | Forms (with validation states) | Contact form, trial form |
| 6 | Accordion | FAQ |
| 7 | Modal | "Start free trial" dialog |
| 8 | Carousel | Testimonials |
| 9 | Alerts | Launch offer banner, form success messages |
| 10 | Badges | "New", "Popular", "Most popular" |
| 11 | Progress bars | About section statistics |
| 12 | List group / Collapse | Pricing lists, mobile menu |

## Responsive Design
- Mobile-first layout with Bootstrap breakpoints (`col-12 col-md-6 col-lg-3`)
- Responsive container, fluid images (`img-fluid`) and utility classes (`d-flex`, `gap-*`, `text-center`, `order-*`, spacing utilities)
- Tested at mobile (390px), tablet (768px), laptop and desktop (1440px) widths with no horizontal scrolling

## UI Enhancements
- Bootstrap Icons throughout the page
- Custom brand theme in `css/custom.css` (colours, gradient hero, button styling)
- Card hover lift effect
- Smooth scrolling and scrollspy navigation
- Styled forms with focus states and Bootstrap validation feedback

## Validation
- **HTML:** checked with the W3C Nu HTML Checker (the engine behind validator.w3.org) – 0 errors, 0 warnings.
- **CSS:** validate `css/custom.css` at https://jigsaw.w3.org/css-validator/

## Folder Structure
```
Day-03-Bootstrap/
├── index.html
├── css/
│   └── custom.css
├── assets/
│   ├── images/
│   └── icons/
├── desktop-screenshot.png
├── mobile-screenshot.png
└── README.md
```

## How to Run
1. Clone or download this repository.
2. Open `index.html` in Google Chrome (an internet connection is needed to load Bootstrap and Bootstrap Icons from the CDN).



## Tools Used
Visual Studio Code, HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, Google Chrome, W3C Validators, Git & GitHub

## What I Learned
- The Bootstrap 12-column grid system and responsive breakpoints
- Using ready-made components: Modal, Carousel, Accordion, Forms, Alerts, Badges and Progress bars
- Customising a framework theme with a small `custom.css` file
- Building and validating forms with Bootstrap's validation classes
- Validating HTML and publishing a project to GitHub
