# Contributing to Mappls Map Application

First off, thank you for considering contributing to this project! 🎉

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce** the behavior
- **Expected behavior** vs actual behavior
- **Screenshots** if applicable
- **Browser and OS** information

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Clear title and description** of the feature
- **Use case** - why would this be useful?
- **Possible implementation** approach (optional)

### Pull Requests

1. Fork the repo and create your branch from `main`
2. Make your changes
3. Test thoroughly in multiple browsers
4. Update documentation if needed
5. Write a clear commit message
6. Submit a pull request!

## Development Guidelines

### Code Style

- Use **clear, descriptive variable names**
- Add **comments** for complex logic
- Follow **ES6+ JavaScript** conventions
- Keep functions **small and focused**
- Use **semicolons** consistently

### Testing

Before submitting:
- Test in Chrome, Firefox, and Safari
- Check mobile responsiveness
- Verify all features work with/without geolocation
- Ensure API keys are not hardcoded

### Commit Messages

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit first line to 72 characters
- Reference issues and pull requests after the first line

Examples:
```
Add POI category filter feature

- Implement dropdown for category selection
- Add "All" option to show all POIs
- Update UI styling for consistency

Fixes #123
```

## Project Structure

```
index.html - Single-file application containing:
  - HTML structure
  - CSS styling (in <style> tag)
  - JavaScript logic (in <script> tag)
```

### Key Code Sections

1. **Setup & API Keys** (~line 120) - Configuration
2. **Map Initialization** (~line 140) - Map setup and layers
3. **Geolocation** (~line 230) - Location tracking
4. **Map Click & Saving** (~line 265) - Marker handling
5. **Search & Autocomplete** (~line 340) - Search functionality
6. **Route Finding** (~line 420) - Routing logic
7. **POI Search** (~line 550) - Points of interest
8. **Event Listeners** (~line 650) - UI interactions

## Feature Ideas

Here are some areas where contributions would be especially welcome:

- **Offline Support** - Service worker for offline map caching
- **Export Features** - Export routes/markers as GPX, KML, or GeoJSON
- **Share Functionality** - Generate shareable links with map state
- **Advanced Filters** - Filter POIs by rating, distance, open now
- **Route Options** - Alternative routes, avoid tolls/highways
- **Custom Map Styles** - Dark mode, satellite view, terrain
- **User Preferences** - Save settings (units, default zoom, etc.)
- **Mobile Optimization** - Touch gestures, better mobile UX
- **Accessibility** - ARIA labels, keyboard navigation

## Questions?

Feel free to open an issue with the "question" label if you need help!

## Code of Conduct

Be respectful, inclusive, and constructive. We're all here to learn and build something useful together.

---

Thank you for contributing! 🚀
