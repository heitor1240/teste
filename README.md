# Eternal Forest (Next.js)

This is your HTML -> Next.js conversion using the **App Router** (Next 14).

## How to run

```bash
npm install
npm run dev
```
Then open http://localhost:3000

## Notes
- Global styles are in `styles/globals.css`.
- The header scroll effect, testimonial slider (auto-rotate + dots), and smooth-scroll are implemented with React hooks in `components/ClientPage.tsx`.
- Font Awesome is included via CDN in `app/layout.tsx`. If you prefer React Icons or a local FA setup, we can swap later.
