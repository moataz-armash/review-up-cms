# Restore Component References

## Current Status
Component references have been temporarily replaced with JSON fields so Strapi can start.

## Steps to Restore Components

### Step 1: Start Strapi
```bash
npm run develop
```

### Step 2: Verify Components are Discovered
1. Go to `http://localhost:1337/admin`
2. Navigate to **Content-Type Builder** → **Components**
3. You should see all 8 components in the `shared` category:
   - Contact Form
   - Service Item
   - Product Item
   - Count
   - Review
   - Footer Link
   - Navbar Titles
   - Navbar Slugs

### Step 3: Restore Component References

After confirming components are discovered, restore the component references in content types:

**Contact** (`src/api/contact/content-types/contact/schema.json`):
```json
"form": {
  "type": "component",
  "repeatable": false,
  "component": "shared.contact-form",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Service** (`src/api/service/content-types/service/schema.json`):
```json
"items": {
  "type": "component",
  "repeatable": true,
  "component": "shared.service-item",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Product** (`src/api/product/content-types/product/schema.json`):
```json
"items": {
  "type": "component",
  "repeatable": true,
  "component": "shared.product-item",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Success Partner** (`src/api/success-partner/content-types/success-partner/schema.json`):
```json
"clientsCount": {
  "type": "component",
  "repeatable": false,
  "component": "shared.count",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
},
"branchesCount": {
  "type": "component",
  "repeatable": false,
  "component": "shared.count",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Testimonial** (`src/api/testimonial/content-types/testimonial/schema.json`):
```json
"reviews": {
  "type": "component",
  "repeatable": true,
  "component": "shared.review",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Footer** (`src/api/footer/content-types/footer/schema.json`):
```json
"fastLinks": {
  "type": "component",
  "repeatable": true,
  "component": "shared.footer-link",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

**Navbar** (`src/api/navbar/content-types/navbar/schema.json`):
```json
"titles": {
  "type": "component",
  "repeatable": false,
  "component": "shared.navbar-titles",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
},
"slugs": {
  "type": "component",
  "repeatable": false,
  "component": "shared.navbar-slugs",
  "pluginOptions": {
    "i18n": {
      "localized": true
    }
  }
}
```

### Step 4: Restart Strapi
After restoring all component references, restart Strapi:
```bash
npm run develop
```

## Note
If components are not automatically discovered, you may need to create them through the Content-Type Builder in the admin panel. Strapi will use your existing schema.json files.

