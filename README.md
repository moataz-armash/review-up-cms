# Review Hub - Strapi CMS

This is the Strapi CMS backend for Review Hub. All content types and components have been pre-configured according to the frontend requirements.

## 📋 Content Types

All content types are configured as Single Types with i18n support (English & Arabic):

- **Banner** - Site-wide banner messages
- **Hero** - Hero section content
- **Service** - Services section with service items
- **Product** - Products section with product items
- **Success Partner** - Success partners with statistics
- **Testimonial** - Customer testimonials and reviews
- **Contact** - Contact information and form labels
- **Footer** - Footer content and links
- **Navbar** - Navigation menu items
- **Meta** - SEO meta information

See [SCHEMA_SETUP.md](./SCHEMA_SETUP.md) for complete schema documentation.

## 🚀 Getting started with Strapi

Strapi comes with a full featured [Command Line Interface](https://docs.strapi.io/dev-docs/cli) (CLI) which lets you scaffold and manage your project in seconds.

### `develop`

Start your Strapi application with autoReload enabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-develop)

```bash
npm run develop
# or
yarn develop
# or
pnpm develop
```

**After starting Strapi:**

1. Go to `http://localhost:1337/admin` to access the admin panel
2. Configure API permissions in Settings → Users & Permissions → Roles → Public
3. Enable `find` and `findOne` for all content types
4. Create content for both English (`en`) and Arabic (`ar`) locales

### `start`

Start your Strapi application with autoReload disabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-start)

```
npm run start
# or
yarn start
```

### `build`

Build your admin panel. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-build)

```
npm run build
# or
yarn build
```

## ⚙️ Deployment

Strapi gives you many possible deployment options for your project including [Strapi Cloud](https://cloud.strapi.io). Browse the [deployment section of the documentation](https://docs.strapi.io/dev-docs/deployment) to find the best solution for your use case.

```
yarn strapi deploy
```

## 📚 Learn more

- [Resource center](https://strapi.io/resource-center) - Strapi resource center.
- [Strapi documentation](https://docs.strapi.io) - Official Strapi documentation.
- [Strapi tutorials](https://strapi.io/tutorials) - List of tutorials made by the core team and the community.
- [Strapi blog](https://strapi.io/blog) - Official Strapi blog containing articles made by the Strapi team and the community.
- [Changelog](https://strapi.io/changelog) - Find out about the Strapi product updates, new features and general improvements.

Feel free to check out the [Strapi GitHub repository](https://github.com/strapi/strapi). Your feedback and contributions are welcome!

## ✨ Community

- [Discord](https://discord.strapi.io) - Come chat with the Strapi community including the core team.
- [Forum](https://forum.strapi.io/) - Place to discuss, ask questions and find answers, show your Strapi project and get feedback or just talk with other Community members.
- [Awesome Strapi](https://github.com/strapi/awesome-strapi) - A curated list of awesome things related to Strapi.

---

<sub>🤫 Psst! [Strapi is hiring](https://strapi.io/careers).</sub>
