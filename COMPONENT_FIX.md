# Component Registration Fix

## Issue

Strapi v5 requires components to be registered before they can be referenced in content types. When manually creating component schemas, they need to be discovered/registered first.

## Solution Options

### Option 1: Create Components via Content-Type Builder (Recommended)

1. **Temporarily remove component references** from content types
2. **Start Strapi**: `npm run develop`
3. **Create components through admin panel**:
   - Go to Content-Type Builder
   - Create each component manually
   - Strapi will use the existing schema.json files
4. **Add component references back** to content types
5. **Restart Strapi**

### Option 2: Use Strapi CLI (If Available)

Some versions of Strapi allow creating components via CLI.

### Option 3: Bootstrap Script

Create a bootstrap script that registers components programmatically.

## Temporary Workaround

To get Strapi running, you can temporarily comment out component references in content types, start Strapi, create the components through the admin panel, then uncomment the references.

## Component List to Create

1. **shared.contact-form** - Contact Form component
2. **shared.service-item** - Service Item component
3. **shared.product-item** - Product Item component
4. **shared.count** - Count component
5. **shared.review** - Review component
6. **shared.footer-link** - Footer Link component
7. **shared.navbar-titles** - Navbar Titles component
8. **shared.navbar-slugs** - Navbar Slugs component

All component schemas are already created in `src/components/shared/{component-name}/schema.json`
