# Domaine Storefront

Shopify theme built with Liquid, JavaScript, and Tailwind CSS.

## Demo
[Live Demo](https://domaine-tech-km-wmx6kldt.myshopify.com/)

_Password: 120202037c_

[Video demonstration ](https://jam.dev/c/052c2c7b-658e-4973-bf6b-b44d1bb053bf)

## User Stories
[Figma design](https://www.figma.com/design/8OoguRzaKPQU6AxxyjNDrQ/FE-Technical-Assessment?node-id=0-1&p=f&t=f3v2pkQp8VAUkiec-0)

- As a customer, I can see when a product is on sale by viewing the product badge and markdown pricing.
- As a customer, I can see alternate color imagery by clicking through variant swatches.
- As a customer, I can see a secondary image for my selected variant by hovering over the product card.
- As a customer, I can see the product title, brand name, and pricing information.

## What Was Added

- Product cards with variant color swatches.
- Color swatches switch the product card image to the selected variant image.
- Product card hover image from the variant metafield `custom.secondary_image`.
- Product card vendor, title, price, compare-at price, and sale badge.
Additionally:
- Product page gallery that shows only photos for the selected variant.
- Product page variant selector that updates the `?variant=` URL.
- Product page vendor text, selected variant price, and compare-at sale display.
- Cart page styled to match the product card visual direction.
- Cart quantity changes auto-update the subtotal.



## Shopify Data Setup

For best results, each product should use one option for color variants.

Each variant should have:

- A variant image.
- Optional compare-at price higher than price to show sale UI.
- Optional variant metafield:

```text
Namespace and key: custom.secondary_image
Type: File
```

The `custom.secondary_image` metafield is used as the hover/secondary image.

Color swatches read from Shopify option value swatches when configured:

```liquid
option_value.swatch.color
option_value.swatch.image
```

## Local Setup

Install dependencies:

```bash
npm install
```

Create an `.env` file:

```bash
cp .env.example .env
```

Set your Shopify store handle:

```env
SHOPIFY_STORE=your-store-name
```

Login to Shopify:

```bash
npm run shopify:login
```

Run local development:

```bash
npm run dev
```

Build Tailwind CSS:

```bash
npm run build
```

## Useful URLs

Local Shopify theme preview usually runs at:

```text
http://127.0.0.1:9292
```
