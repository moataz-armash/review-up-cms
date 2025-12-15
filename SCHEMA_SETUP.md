# Strapi Schema Setup Complete

All content types and components have been created according to your frontend requirements.

## ✅ Components Created

1. **Service Item** (`src/components/service-item/schema.json`)

   - `title` (string, required)
   - `subTitle` (string, required)
   - `new` (boolean, optional)

2. **Product Item** (`src/components/product-item/schema.json`)

   - `img` (media/image, required)
   - `alt` (string, required)
   - `title` (string, required)
   - `price` (string, required)
   - `oldPrice` (string, optional)

3. **Count** (`src/components/count/schema.json`)

   - `label` (string, required)
   - `value` (string, required)

4. **Review** (`src/components/review/schema.json`)

   - `review` (text, required)
   - `companyName` (string, required)
   - `logo` (media/image, required)

5. **Contact Form** (`src/components/contact-form/schema.json`)

   - `title` (string, required)
   - `name` (string, required)
   - `company` (string, optional)
   - `email` (string, required)
   - `phone` (string, required)
   - `message` (string, required)
   - `send` (string, required)
   - `successMessage` (string, required)
   - `errorMessage` (string, required)

6. **Footer Link** (`src/components/footer-link/schema.json`)

   - `label` (string, required)
   - `href` (string, required)

7. **Navbar Titles** (`src/components/navbar-titles/schema.json`)

   - `ourServices` (string, required)
   - `ourProducts` (string, required)
   - `ourClients` (string, required)

8. **Navbar Slugs** (`src/components/navbar-slugs/schema.json`)
   - `ourServices` (string, required)
   - `ourProducts` (string, required)
   - `ourClients` (string, required)

## ✅ Content Types Created

All content types are configured as **Single Types** (one entry per locale) with **i18n enabled**:

1. **Banner** (`src/api/banner/content-types/banner/schema.json`)

   - `title` (string, required, localized)
   - `description` (text, required, localized)
   - `isVisible` (boolean, default: true)

2. **Hero** (`src/api/hero/content-types/hero/schema.json`)

   - `title` (string, required, localized)
   - `description` (richtext, required, localized)
   - `cta` (string, required, localized)

3. **Service** (`src/api/service/content-types/service/schema.json`)

   - `title` (string, required, localized)
   - `description` (richtext, required, localized)
   - `cta` (string, required, localized)
   - `items` (component: Service Item, repeatable, localized)

4. **Product** (`src/api/product/content-types/product/schema.json`)

   - `title` (string, required, localized)
   - `description` (json, required, localized) - Store as: `{"part1": "...", "highlight": "...", "part2": "..."}`
   - `items` (component: Product Item, repeatable, localized)

5. **Success Partner** (`src/api/success-partner/content-types/success-partner/schema.json`)

   - `title` (string, required, localized)
   - `description` (richtext, required, localized)
   - `clientsCount` (component: Count, single, localized)
   - `branchesCount` (component: Count, single, localized)

6. **Testimonial** (`src/api/testimonial/content-types/testimonial/schema.json`)

   - `title` (string, required, localized)
   - `description` (richtext, required, localized)
   - `reviews` (component: Review, repeatable, localized)

7. **Contact** (`src/api/contact/content-types/contact/schema.json`)

   - `title` (string, required, localized)
   - `subTitle` (richtext, required, localized)
   - `clickText` (string, required, localized)
   - `callUs` (string, required, localized)
   - `phone` (string, required, localized)
   - `form` (component: Contact Form, single, localized)

8. **Footer** (`src/api/footer/content-types/footer/schema.json`)

   - `slogan` (string, required, localized)
   - `downloadProfile` (string, required, localized)
   - `fastLink` (string, required, localized)
   - `fastLinks` (component: Footer Link, repeatable, localized)
   - `copyRights` (string, required, localized)

9. **Navbar** (`src/api/navbar/content-types/navbar/schema.json`)

   - `titles` (component: Navbar Titles, single, localized)
   - `slugs` (component: Navbar Slugs, single, localized)

10. **Meta** (`src/api/meta/content-types/meta/schema.json`)
    - `title` (string, required, localized)
    - `description` (richtext, required, localized)

## 🌍 Internationalization (i18n)

All content types and components are configured with i18n support for:

- `en` (English) - Default locale
- `ar` (Arabic)

**Note:** Make sure the i18n plugin is installed. If not, install it:

```bash
npm install @strapi/plugin-i18n
```

Then enable it in `config/plugins.ts`:

```typescript
export default {
  i18n: {
    enabled: true,
    config: {
      defaultLocale: "en",
      locales: ["en", "ar"],
    },
  },
};
```

## 📋 Next Steps

1. **Restart Strapi** to load the new schemas:

   ```bash
   npm run develop
   ```

2. **Configure i18n** (if not already done):

   - Go to Settings → Internationalization
   - Ensure `en` and `ar` locales are added
   - Set `en` as default

3. **Set API Permissions**:

   - Go to Settings → Users & Permissions → Roles → Public
   - Enable `find` and `findOne` for all content types:
     - Banner
     - Hero
     - Service
     - Product
     - Success Partner
     - Testimonial
     - Contact
     - Footer
     - Navbar
     - Meta

4. **Create Content**:

   - Navigate to Content Manager
   - Create entries for each content type
   - Add content for both English and Arabic locales
   - Publish all entries

5. **Create API Token** (optional but recommended):
   - Go to Settings → API Tokens
   - Create a read-only token for your frontend

## 🔗 API Endpoints

Once content is created and published, your frontend can access:

- `GET /api/banner?locale=en`
- `GET /api/hero?locale=en`
- `GET /api/service?locale=en&populate=items`
- `GET /api/product?locale=en&populate=items`
- `GET /api/success-partner?locale=en&populate=clientsCount,branchesCount`
- `GET /api/testimonial?locale=en&populate=reviews`
- `GET /api/contact?locale=en&populate=form`
- `GET /api/footer?locale=en&populate=fastLinks`
- `GET /api/navbar?locale=en`
- `GET /api/meta?locale=en`

Replace `en` with `ar` for Arabic content.

## ✅ Schema Verification

After restarting Strapi, you should see all content types in the Content Manager sidebar. If any are missing, check the console for errors and verify the schema files are in the correct locations.
