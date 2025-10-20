# Laravel Inertia Organization - Claude Code Plugin

> **Professional development standards for Laravel + Inertia.js (React/TypeScript) projects**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 Features

- 🏗️ **Backend/Frontend Separation** - Strict organizational patterns for controllers, routes, and components
- 🎨 **Tailwind CSS + shadcn/ui** - Modern styling with component library integration
- 🌍 **Multi-Language System** - Arabic/English translation support with best practices
- 📦 **Package Integration** - Intervention Image, Spatie Laravel Permission, Pest testing
- ✅ **Testing Standards** - Comprehensive Pest testing patterns
- 🔧 **Code Examples** - Real-world implementation examples and migration guides

## 🚀 Quick Install

### From GitHub (Recommended)

```bash
# Install directly from GitHub
claude plugin marketplace add uusa35/claude-laravel-inertia-instructions-plugin

# Then install the plugin
claude plugin install laravel-inertia-organization
```

### Alternative: Single Command Install

```bash
# Install marketplace and plugin in one step
claude plugin install laravel-inertia-organization@uusa35/claude-laravel-inertia-instructions-plugin
```

## 📋 What's Included

This plugin provides comprehensive guidance for:

### Backend Development
- Controller organization and naming conventions
- Route grouping and middleware patterns
- Model relationships and database design
- API resource structuring

### Frontend Development
- React component architecture
- TypeScript interface definitions
- Inertia.js page component patterns
- Props and data flow best practices

### Styling & UI
- Tailwind CSS utility patterns
- shadcn/ui component integration
- Responsive design strategies
- Theme customization

### Translation System
- Multi-language file organization
- Translation key management
- Language switching implementation
- RTL/LTR support for Arabic/English

### Package Best Practices
- **Intervention Image** - Image upload, resize, optimize
- **Spatie Laravel Permission** - Roles and permissions
- **Pest** - Testing patterns and examples

## 💡 Usage

Once installed, Claude will automatically use this plugin when you:

- Ask about Laravel + Inertia + React/TypeScript project structure
- Request help with controllers, routes, or components
- Need translation system guidance
- Want shadcn/ui component integration
- Are implementing Pest tests

### Example Prompts

```
"Create a User CRUD module with Laravel Inertia React following best practices"

"Help me structure a multi-language blog system with Arabic and English support"

"Show me how to integrate Spatie Laravel Permission with Inertia React"

"Generate a Product management interface with image uploads using Intervention Image"
```

## 📖 Documentation Structure

```
laravel-inertia-plugin/
├── SKILL.md                    # Main development standards (15KB)
├── references/
│   ├── examples.md            # Code examples (24KB)
│   ├── migration-guide.md     # Migration strategies (11KB)
│   ├── packages.md            # Package documentation (28KB)
│   └── translation.md         # Translation system (84KB)
└── .claude-plugin/
    └── plugin.json            # Plugin manifest
```

## 🔧 Managing the Plugin

### View Installed Plugins
```bash
claude plugin list
```

### Enable/Disable
```bash
claude plugin enable laravel-inertia-organization
claude plugin disable laravel-inertia-organization
```

### Update to Latest Version
```bash
claude plugin marketplace update uusa35/claude-laravel-inertia-instructions-plugin
claude plugin update laravel-inertia-organization
```

### Remove Plugin
```bash
claude plugin remove laravel-inertia-organization
```

## 🛠️ Tech Stack Supported

- **Backend:** Laravel 10+, PHP 8.1+
- **Frontend:** React 18+, TypeScript, Inertia.js
- **Styling:** Tailwind CSS, shadcn/ui
- **Testing:** Pest
- **Packages:** Intervention Image, Spatie Laravel Permission

## 📚 Reference Guides

The plugin includes comprehensive reference documentation:

- **examples.md** - Real-world code examples for common patterns
- **migration-guide.md** - Strategies for migrating existing projects to these standards
- **packages.md** - Detailed integration guides for Intervention Image, Spatie Permission, and Pest
- **translation.md** - Complete multi-language translation system implementation

## 🤝 Contributing

This is a living standard that evolves with Laravel and Inertia.js best practices. Contributions are welcome!

1. Fork the repository
2. Create your feature branch
3. Update documentation
4. Submit a pull request

## 🐛 Reporting Issues

Found a problem or have a suggestion? Please open an issue on GitHub with:
- Description of the issue
- Expected behavior
- Actual behavior
- Code examples (if applicable)

## 📝 License

MIT License - See [LICENSE](LICENSE) file for details

## 🎓 When Claude Uses This Plugin

Claude automatically applies this plugin's knowledge when:

✅ **WILL USE:**
- Laravel + Inertia + React/TypeScript projects
- Controller and component organization questions
- Translation system implementation
- Package integration guidance
- Testing pattern questions

❌ **WON'T USE:**
- Pure Laravel API projects
- Blade-based Laravel projects
- Vue.js + Inertia projects
- Non-Laravel frameworks

## 🔗 Links

- [GitHub Repository](https://github.com/uusa35/claude-laravel-inertia-instructions-plugin)
- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [Report Issues](https://github.com/uusa35/claude-laravel-inertia-instructions-plugin/issues)

---

**Made with ❤️ for the Laravel + Inertia.js community**
