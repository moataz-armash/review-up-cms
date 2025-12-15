# Strapi CMS - Data Flow Guide for Beginners

## 🎯 What is Strapi?

Strapi is a **Headless CMS** (Content Management System). Think of it as:

- **Backend**: Stores and manages your content
- **API**: Provides data to your frontend via REST or GraphQL APIs
- **Admin Panel**: A user-friendly interface to manage content (no coding needed)

## 📊 The Complete Data Flow

```
┌─────────────────┐
│  Content Editor │  (Non-technical user)
│  (Admin Panel)  │
└────────┬────────┘
         │ Creates/Edits Content
         ▼
┌─────────────────┐
│   Strapi CMS    │  (Your backend)
│   - Database    │  (Stores content)
│   - API Server  │  (Serves content)
└────────┬────────┘
         │ HTTP Requests (GET /api/...)
         ▼
┌─────────────────┐
│  Your Frontend  │  (Next.js, React, etc.)
│  Application    │
└─────────────────┘
```

## 🔄 Step-by-Step Data Flow

### Step 1: Define Your Content Structure (Schema)

**What we did:**

- Created **Content Types** (Banner, Hero, Service, Product, etc.)
- Created **Components** (reusable pieces like Contact Form, Service Item, etc.)

**Where:** `src/api/{content-type}/content-types/{content-type}/schema.json`

**Example - Hero Content Type:**

```json
{
  "kind": "singleType", // Only one entry exists (not a collection)
  "attributes": {
    "title": { "type": "string" },
    "description": { "type": "richtext" },
    "cta": { "type": "string" }
  }
}
```

**What this means:**

- Defines WHAT data can be stored
- Like creating a database table structure
- Once defined, Strapi creates the database tables automatically

---

### Step 2: Create Content (Admin Panel)

**How:**

1. Start Strapi: `npm run develop`
2. Go to `http://localhost:1337/admin`
3. Navigate to **Content Manager**
4. Select a content type (e.g., "Hero")
5. Click **Create new entry**
6. Fill in the fields:
   - Title: "Welcome to Review Hub"
   - Description: "Your trusted partner..."
   - CTA: "Get Started"
7. Click **Save** then **Publish**

**What happens:**

- Content is saved to the database
- Strapi creates database records
- Content becomes available via API

---

### Step 3: Strapi Generates API Endpoints

**Automatically created endpoints:**

For **Single Types** (one entry):

- `GET /api/hero` - Get the hero content
- `PUT /api/hero` - Update hero content
- `DELETE /api/hero` - Delete hero content

For **Collection Types** (multiple entries):

- `GET /api/articles` - Get all articles
- `GET /api/articles/1` - Get article with ID 1
- `POST /api/articles` - Create new article
- `PUT /api/articles/1` - Update article 1
- `DELETE /api/articles/1` - Delete article 1

**With i18n (Internationalization):**

- `GET /api/hero?locale=en` - English version
- `GET /api/hero?locale=ar` - Arabic version

**With Populate (Get related data):**

- `GET /api/service?populate=items` - Include component data
- `GET /api/product?populate=items` - Include product items

---

### Step 4: Frontend Requests Data

**How your frontend gets data:**

```javascript
// In your Next.js frontend
const response = await fetch('http://localhost:1337/api/hero?locale=en');
const data = await response.json();

// Response structure:
{
  "data": {
    "id": 1,
    "attributes": {
      "title": "Welcome to Review Hub",
      "description": "Your trusted partner...",
      "cta": "Get Started",
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z",
      "publishedAt": "2024-01-01T00:00:00.000Z",
      "locale": "en"
    }
  },
  "meta": {}
}
```

---

## 🏗️ Understanding Your Project Structure

### Content Types (Main Data Structures)

Located in: `src/api/{content-type}/content-types/{content-type}/schema.json`

**Your Content Types:**

1. **Banner** - Site-wide banner messages
2. **Hero** - Main hero section
3. **Service** - Services section (uses Service Item component)
4. **Product** - Products section (uses Product Item component)
5. **Success Partner** - Statistics section (uses Count component)
6. **Testimonial** - Reviews section (uses Review component)
7. **Contact** - Contact information (uses Contact Form component)
8. **Footer** - Footer content (uses Footer Link component)
9. **Navbar** - Navigation (uses Navbar Titles & Slugs components)
10. **Meta** - SEO metadata

**All are Single Types** = Only one entry per locale (English & Arabic)

### Components (Reusable Pieces)

Located in: `src/components/shared/{component-name}/schema.json`

**Your Components:**

1. **Service Item** - Individual service card
2. **Product Item** - Individual product card
3. **Count** - Statistics (clients, branches)
4. **Review** - Customer testimonial
5. **Contact Form** - Form labels and messages
6. **Footer Link** - Footer navigation link
7. **Navbar Titles** - Navigation labels
8. **Navbar Slugs** - Navigation URLs

**Why Components?**

- Reusable across multiple content types
- Consistent structure
- Easier to maintain

---

## 🎨 How Content Types Use Components

**Example: Service Content Type**

```json
{
  "attributes": {
    "title": "Our Services",
    "description": "We offer...",
    "items": {
      "type": "component",
      "repeatable": true, // Can have multiple items
      "component": "shared.service-item"
    }
  }
}
```

**In Admin Panel:**

- You create ONE Service entry
- You can add MULTIPLE Service Items (components)
- Each Service Item has: title, subTitle, new (boolean)

**API Response:**

```json
{
  "data": {
    "attributes": {
      "title": "Our Services",
      "items": [
        {
          "id": 1,
          "title": "Service 1",
          "subTitle": "Description 1",
          "new": true
        },
        {
          "id": 2,
          "title": "Service 2",
          "subTitle": "Description 2",
          "new": false
        }
      ]
    }
  }
}
```

---

## 🔐 Permissions & Security

### API Permissions

**Location:** Settings → Users & Permissions → Roles → Public

**What to enable:**

- ✅ `find` - Allow reading content
- ✅ `findOne` - Allow reading single entry
- ❌ `create`, `update`, `delete` - Usually disabled for public

**Why:**

- Public API should be read-only
- Only authenticated admins can create/edit content

### API Tokens (Optional)

**Location:** Settings → API Tokens

**Use case:**

- If you want to restrict API access
- Or if you need authenticated requests
- Add token to request headers: `Authorization: Bearer {token}`

---

## 🌍 Internationalization (i18n)

### How It Works

1. **Configure locales** in `config/plugins.ts`:

   ```typescript
   locales: ["en", "ar"]; // English and Arabic
   ```

2. **Create content for each locale:**

   - Go to Content Manager
   - Select locale (English or Arabic)
   - Create/Edit content
   - Each locale has its own entry

3. **Frontend requests specific locale:**
   ```javascript
   fetch("/api/hero?locale=en"); // English
   fetch("/api/hero?locale=ar"); // Arabic
   ```

---

## 📝 Complete Workflow Example

### Scenario: Adding a New Service

1. **Admin opens Strapi:**

   - Goes to `http://localhost:1337/admin`
   - Logs in

2. **Navigates to Content Manager:**

   - Clicks "Service" (your content type)

3. **Edits Service:**

   - Updates title: "Our Amazing Services"
   - Updates description
   - Adds new Service Item:
     - Title: "New Service"
     - SubTitle: "Description"
     - New: ✅ (checked)
   - Clicks **Save** then **Publish**

4. **Strapi updates database:**

   - Saves changes to SQLite/PostgreSQL/MySQL
   - Updates API endpoint

5. **Frontend fetches data:**

   ```javascript
   const response = await fetch(
     "http://localhost:1337/api/service?populate=items&locale=en"
   );
   const service = await response.json();
   ```

6. **Frontend displays:**
   ```jsx
   <h1>{service.data.attributes.title}</h1>;
   {
     service.data.attributes.items.map((item) => (
       <ServiceCard key={item.id} {...item} />
     ));
   }
   ```

---

## 🗄️ Database Structure

Strapi automatically creates database tables:

**For Content Types:**

- `banners` table
- `heroes` table
- `services` table
- etc.

**For Components:**

- `components_service_items` table
- `components_product_items` table
- etc.

**Relationships:**

- Strapi manages relationships automatically
- When you add a component to a content type, it creates the relationship

---

## 🚀 Common Operations

### Creating Content

1. Content Manager → Select Content Type
2. Create new entry
3. Fill fields
4. Save → Publish

### Updating Content

1. Content Manager → Select Content Type
2. Click on existing entry
3. Edit fields
4. Save → Publish

### Deleting Content

1. Content Manager → Select Content Type
2. Click on entry
3. Click Delete
4. Confirm

### Viewing API Data

- Direct URL: `http://localhost:1337/api/hero`
- With locale: `http://localhost:1337/api/hero?locale=en`
- With populate: `http://localhost:1337/api/service?populate=items`

---

## 🔍 Understanding API Responses

### Single Type Response

```json
{
  "data": {
    "id": 1,
    "attributes": {
      "title": "...",
      "description": "..."
    }
  },
  "meta": {}
}
```

### With Components (Populate)

```json
{
  "data": {
    "attributes": {
      "title": "Services",
      "items": [
        {
          "id": 1,
          "title": "Service 1",
          "subTitle": "..."
        }
      ]
    }
  }
}
```

### With i18n

```json
{
  "data": {
    "attributes": {
      "title": "Welcome", // English version
      "locale": "en"
    }
  }
}
```

---

## 💡 Key Concepts Summary

1. **Content Types** = Main data structures (like database tables)
2. **Components** = Reusable pieces used within content types
3. **Single Type** = Only one entry exists (like site settings)
4. **Collection Type** = Multiple entries (like blog posts)
5. **i18n** = Multiple language support
6. **Populate** = Include related/component data in API response
7. **Publish** = Make content available via API (draft vs published)

---

## 🎓 Next Steps

1. **Start Strapi:** `npm run develop`
2. **Open Admin Panel:** `http://localhost:1337/admin`
3. **Explore Content Manager:** See all your content types
4. **Create Test Content:** Add some sample data
5. **Test API:** Visit `http://localhost:1337/api/hero` in browser
6. **Connect Frontend:** Use the API endpoints in your frontend

---

## 📚 Additional Resources

- **Strapi Docs:** https://docs.strapi.io
- **API Documentation:** https://docs.strapi.io/dev-docs/api/rest
- **Content-Type Builder:** https://docs.strapi.io/user-docs/content-type-builder

---

## ❓ Common Questions

**Q: Do I need to write database queries?**
A: No! Strapi handles all database operations. You just use the API.

**Q: Can I change the schema after creating content?**
A: Yes, but be careful. Adding fields is safe. Removing fields might cause data loss.

**Q: How do I add images?**
A: Use the Media Library in admin panel, then reference images in your content.

**Q: Can non-technical users edit content?**
A: Yes! That's the whole point. They use the admin panel, no coding needed.

**Q: How does the frontend know what data is available?**
A: The frontend developer uses the API endpoints. The schema defines what's available.
