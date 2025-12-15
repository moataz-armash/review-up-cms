# Bootstrap Components - Step by Step Guide

## The Problem

Strapi v5 requires components to be registered in the database before they can be referenced in content types. Manually created schema.json files need to be registered first.

## Solution: Create Components Through Admin Panel

### Step 1: Temporarily Remove Component References

I'll create a script to temporarily comment out component references so Strapi can start.

### Step 2: Start Strapi

```bash
npm run develop
```

### Step 3: Create Components via Content-Type Builder

1. Go to `http://localhost:1337/admin`
2. Navigate to **Content-Type Builder** → **Components**
3. Click **Create new component**
4. For each component:

   **Component 1: Contact Form**

   - Category: `shared`
   - Display name: `Contact Form`
   - Add fields as defined in `src/components/shared/contact-form/schema.json`

   **Component 2: Service Item**

   - Category: `shared`
   - Display name: `Service Item`
   - Add fields as defined in `src/components/shared/service-item/schema.json`

   **Component 3: Product Item**

   - Category: `shared`
   - Display name: `Product Item`
   - Add fields as defined in `src/components/shared/product-item/schema.json`

   **Component 4: Count**

   - Category: `shared`
   - Display name: `Count`
   - Add fields as defined in `src/components/shared/count/schema.json`

   **Component 5: Review**

   - Category: `shared`
   - Display name: `Review`
   - Add fields as defined in `src/components/shared/review/schema.json`

   **Component 6: Footer Link**

   - Category: `shared`
   - Display name: `Footer Link`
   - Add fields as defined in `src/components/shared/footer-link/schema.json`

   **Component 7: Navbar Titles**

   - Category: `shared`
   - Display name: `Navbar Titles`
   - Add fields as defined in `src/components/shared/navbar-titles/schema.json`

   **Component 8: Navbar Slugs**

   - Category: `shared`
   - Display name: `Navbar Slugs`
   - Add fields as defined in `src/components/shared/navbar-slugs/schema.json`

### Step 4: Restore Component References

After creating all components, the references in content types should work automatically.

## Alternative: Use Existing Schema Files

When creating components through the admin panel, Strapi will detect and use the existing `schema.json` files if they match the structure. This means you might just need to "create" them and Strapi will use your existing schemas.
