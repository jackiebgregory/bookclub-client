# Book Club (frontend)

The React frontend for my 2022 capstone at Nashville Software School: an app for organizing book club meetings. The API is in [bookclub](https://github.com/jackiebgregory/bookclub).

> A class concept imagined for Parnassus Books, where I worked as a bookseller. Not affiliated with or endorsed by the store.

**Built with:** React, React Router, the Context API, JavaScript, HTML, CSS

## Run it locally

Start the [API](https://github.com/jackiebgregory/bookclub) first, then:

```bash
npm install
npm start
```

The app opens at http://localhost:3000.

## What I'd do differently now

- **Tests.** There aren't any beyond the generated placeholder.
- **Configuration.** The API address is hard-coded as `localhost:8000` in every provider. I'd move it to one environment variable.
- **Store branding.** The header and footer use Parnassus's real links and details. In a real product, the store's name and info would come from settings, so any bookstore could use it.
- **Accessibility.** Several images have placeholder alt text. I'd write real alt text and check each page with automated accessibility tests.
