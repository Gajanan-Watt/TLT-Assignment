# TLT - Create Your Profile Page

A responsive HTML/CSS implementation of the "Create Your Profile" page based on the provided Figma design specifications.

## Features

- **Responsive Design**: Optimized for both desktop (1280px) and mobile (390px) viewports
- **Semantic HTML5**: Clean, accessible markup structure
- **Modern CSS**: Flexbox-based layout with CSS Grid support
- **Typography**: Inter font family with proper font weights and sizes
- **Color Scheme**: Matches the design specifications exactly
- **Interactive Elements**: Hover effects, focus states, and smooth transitions
- **Accessibility**: Proper focus indicators and semantic markup

## File Structure

```
├── index.html          # Main HTML file
├── styles.css          # CSS styles with responsive design
├── README.md           # This file
└── FrontendAssignement.txt  # Original assignment brief
```

## Design Specifications

### Colors
- **Background**: #FFFFFF (White)
- **Form Background**: #2B414F (Dark Slate Blue)
- **Primary Button**: #295BFF (Blue)
- **Labels**: #C6B98B (Gold)
- **Input Text**: #999999 (Gray)
- **White Text**: #FFFFFF

### Typography
- **Font Family**: Inter
- **Heading**: 24px, Regular weight
- **Labels**: 14px, Semibold (600) weight
- **Input Text**: 14px, Regular weight
- **Button Text**: 14px, Medium (500) weight

### Layout
- **Desktop**: 1280px × 960px
- **Mobile**: 390px × 868px
- **Form Padding**: 24px
- **Field Spacing**: 24px vertical gaps
- **Border Radius**: 8px for inputs and buttons

## Components

### Header
- TLT Logo (centered)
- User avatar and navigation dropdown
- Moonshot logo (right side)

### Form Sections
1. **Basic Details**: First Name, Last Name
2. **Contact Information**: Email, Mobile Number
3. **Primary Role**: Role dropdown, Specialty Type dropdown
4. **Producer Checkbox**: "Is this user a producer?"
5. **Location**: Country and State dropdowns
6. **Actions**: Cancel and Submit buttons

### Responsive Behavior

#### Desktop (≥1280px)
- Horizontal layout for form fields
- Full header with all elements visible
- Maximum form width of 1256px

#### Mobile (≤768px)
- Vertical layout for all form fields
- Simplified header (logo + avatar only)
- Mobile menu button for navigation
- Form width of 342px with 24px padding

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Usage

1. Open `index.html` in a web browser
2. The page will automatically adapt to your screen size
3. Resize the browser window to see the responsive behavior
4. Use the browser's developer tools to simulate different device sizes

## Customization

### Adding New Form Fields
1. Add the HTML structure in the appropriate form group
2. Apply the `input-field` class for consistent styling
3. Use `form-input` for text inputs or `dropdown-input` for dropdowns

### Modifying Colors
Update the CSS custom properties in the `:root` selector or modify the color values directly in the CSS file.

### Adding New Breakpoints
Add new `@media` queries in the CSS file following the existing pattern.

## Accessibility Features

- Semantic HTML5 elements
- Proper heading hierarchy
- Focus indicators for interactive elements
- Alt text for images
- Keyboard navigation support
- Screen reader friendly structure

## Performance

- Optimized CSS with minimal redundancy
- Efficient flexbox layouts
- Smooth transitions and animations
- Minimal JavaScript dependencies

## License

This project is created for the TLT Frontend Assignment. Please refer to the assignment brief for usage terms.

## Contact

For questions about this implementation, please refer to the assignment requirements or contact the development team.
