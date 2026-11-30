# Archana Prakrutik Farm

A responsive, multilingual React + Vite website starter for a farm brand based in Untada, Porbandar, Gujarat.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build for deployment

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/`.

## Included

- Gujarati, Hindi and English language switcher
- Responsive premium organic-farm landing page
- Product categories and product enquiry basket
- WhatsApp click-to-enquire flow for +91 96249 49787
- Custom Archana Prakrutik Farm SVG logo
- Framer Motion reveal animations
- Basic product management modal
- Product changes saved to browser localStorage

## Product management and important limitations

Use the **Manage site** link in the footer to add, edit or remove products. This first version stores edits in the current browser only. It is a convenient prototype, not a secure multi-user CMS. Changes made on one device do not automatically appear on another device.

For a real production admin panel, connect a backend (Laravel + MySQL is a good fit), add authenticated admin access, and store product images in persistent storage. Add proper translations for each product before publishing; the starter form currently copies the English product text into all language slots.

## Before public launch

1. Confirm the actual product photos, prices, pack sizes and availability.
2. Confirm whether the farm uses any certifications or specific farming claims. Do not publish claims such as certified organic or chemical-free unless verified.
3. Confirm delivery areas, delivery charges and order fulfilment details.
4. Replace sample product photos with owned farm/product photographs.
5. Connect a persistent backend and admin login if products must be edited from multiple devices.

## WhatsApp

The configured WhatsApp number is `+91 96249 49787`. Product enquiry text is prefilled and the customer sends it after WhatsApp opens.

## Image credits

The desi ghee product image at `public/products/archana-desi-ghee.png` was generated for Archana Prakrutik Farm.
