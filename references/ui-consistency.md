# UI Consistency Guidelines

## Purpose
Ensures consistent user interface patterns, interactions, and visual design across the entire project.

## Design Tokens

### Color Palette
- Primary color: [Brand primary, used for actions and highlights]
- Secondary color: [Used for secondary actions]
- Success state: [Green variants]
- Error state: [Red variants]
- Warning state: [Orange/Yellow variants]
- Neutral grays: [Full spectrum for text and backgrounds]

### Typography
- **Font family**: [Primary font, fallback stack]
- **Heading scale**: h1-h6 with sizes and line heights
- **Body text**: Base size, line height, and max width
- **Code font**: Monospace for code snippets

### Spacing System
- Base unit: 4px or 8px scale
- Margin/padding values follow consistent multiples
- Section spacing between major components

## Component Patterns

### Buttons
- **Primary button**: Solid primary color, white text
- **Secondary button**: Outlined or text-only
- **Ghost button**: Transparent with hover state
- **Disabled state**: 50% opacity, non-interactive
- **Loading state**: Spinner or disabled styling

### Forms
- **Input fields**: Consistent width, labels positioned above or inline
- **Error messaging**: Red text below field with icon
- **Success state**: Green border or checkmark
- **Validation**: Real-time feedback on blur or input

### Navigation
- **Header**: Consistent logo placement, search, and actions
- **Footer**: Links, copyright, and social icons
- **Breadcrumbs**: Show current location in hierarchy

## Interaction Patterns

### Hover States
- All interactive elements have visible hover states
- Color change or subtle lift effect
- No hover states on non-interactive elements

### Focus States
- Clear focus outline (minimum 3px contrast)
- Keyboard navigable order
- Focus visible on all interactive elements

### Loading and Empty States
- **Loading**: Spinner or skeleton animation
- **Empty state**: Illustrative image + CTA button
- **Error state**: Clear message + retry action

## Implementation Guidelines

### CSS/Style Patterns
- Use design tokens from the project's token system
- Follow BEM or similar naming convention
- Maintain consistent breakpoints

### Accessibility
- Color contrast ratio of at least 4.5:1 for normal text
- Focus indicators must be visible
- Alt text for all informative images

### Responsive Behavior
- Mobile-first approach
- Components adapt gracefully at breakpoints
- Test at 320px, 768px, 1440px widths

## Audit Process

1. **Monthly review** of new and existing components
2. **Cross-page consistency check** for common patterns
3. **Accessibility scan** with automated tools
4. **Design hand-off review** before implementation

## Update Workflow

1. Identify inconsistency or request new pattern
2. Propose solution in design system channel
3. Implement update across affected components
4. Document the change in this guide
5. Notify the team of the update