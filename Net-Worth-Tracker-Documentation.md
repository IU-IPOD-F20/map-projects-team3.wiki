Welcome to Net Worth Tracker's docs page.
=======

Here's the overview of the architecture:
- **frontend**: React-based app with Typescript (Dragos and Alexey)
- **backend**: Python-based server app (Svyatoslav)

## Front End App:
- Component-based
- Main entry file: `src/App.tsx`. Routing is configured there. For now there's only one page, `/`, i.e. homepage
- Main content file: `src/pages/MainPage/MainContent`. Contains most of the main app's functionality. For now: calculating net worth and seeing values of assets and liabilities
