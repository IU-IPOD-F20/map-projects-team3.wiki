Welcome to Net Worth Tracker's docs page.
=======

Here's the overview of the architecture:
- **frontend**: React-based app with Typescript (Dragos and Alexey)
- **backend**: Python-based server app (Svyatoslav)

## Front End App:
- Component-based
- Main entry file: `src/App.tsx`. Routing is configured there. For now there's only one page, `/`, i.e. homepage
- Main content file: `src/pages/MainPage/MainContent`. Contains most of the main app's functionality. For now: calculating net worth and seeing values of assets and liabilities

### Testing and linting

Done with the help of `eslint` and `jest` testing library. 

### Commit Message Conventions

For commit messages use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Style is the following - for new features, fixes, refactors, doc changes, testing, performance changes respectively:

```
feat: <short description in present simple here>
fix: <short description in present simple here>
refactor: <short description in present simple here>
docs: <short description in present simple here>
test: <short description in present simple here>
perf: <short description in present simple here>
```

### Code Style Conventions

They are outlined in `.eslintrc` file and will be formatted automatically by [Prettier](https://prettier.io/).
