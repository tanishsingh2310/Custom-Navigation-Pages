# Custom Pages

A Moodle local plugin for registering pages supplied by other local plugins and exposing them through Moodle navigation with configurable role-based access.

## Overview

Custom Pages (`local_custompages`) provides a central administration interface for managing provider-backed pages. Each registered page has its own title, URL slug, provider page identifier, visibility, sort order and allowed roles. Page content is rendered by the selected provider plugin rather than stored as HTML in Custom Pages.

## Features

- Automatically discovers compatible local page providers.
- Create, edit, view and delete page registrations from one administration screen.
- Assign a unique URL slug and a custom navigation title to each page.
- Restrict page access using one or more Moodle roles.
- Enable or disable individual pages without deleting their registrations.
- Order navigation items by sort order and then by title.
- Add permitted pages to global navigation and request placement in flat/primary navigation where supported by the active theme.
- Validate provider identifiers and prevent duplicate page slugs.
- Support additional access restrictions implemented by provider plugins.

## Requirements

| Item | Requirement |
| --- | --- |
| Plugin type | Moodle local plugin |
| Component | `local_custompages` |
| Plugin version | `2026102500` |
| Minimum Moodle core version number | `2026042000` (as declared in `version.php`) |
| Dependencies | A compatible Moodle installation; at least one compatible local provider plugin to register pages |

No separate frontend build or Composer/npm installation is required by this plugin.

## Installation

1. Back up your Moodle database and application files.
2. Extract the plugin archive into the Moodle local plugins directory so that `version.php` is located at:

   ```text
   <moodle-root>/local/custompages/version.php
   ```

3. Log in as a site administrator and open **Site administration > Notifications** to complete the installation and database setup. Alternatively, run from the Moodle application directory:

   ```bash
   php admin/cli/upgrade.php
   ```

4. Install a compatible provider plugin, such as University Dashboard (`local_universitydashboard`).
5. Purge Moodle caches if the provider or navigation changes are not immediately available:

   ```bash
   php admin/cli/purge_caches.php
   ```

## Configuration and usage

Navigate to **Site administration > Plugins > Local plugins > Manage pages**, or open:

```text
/local/custompages/index.php
```

Select **Add page** and complete the following fields:

| Field | Description |
| --- | --- |
| Page title | Text displayed as the page heading and navigation label. |
| Page URL slug | Unique identifier used in the Custom Pages URL. Use letters, digits, hyphens or underscores. |
| Provider plugin | Installed local plugin that supplies the page content. |
| Provider page identifier | Exact slug declared by the selected provider. |
| Roles allowed to view this page | One or more Moodle roles. An empty selection restricts the registration to site administrators. |
| Visible | Enables the page and its navigation entry. Uncheck to disable access. |
| Sort order | Lower numbers appear before higher numbers; ties are sorted by title. Defaults to `0`. |

Save the registration. The management table provides **View**, **Edit** and **Delete** actions. Deleting a registration also removes its role mappings; it does not uninstall the provider plugin. Deletion requires confirmation and a valid Moodle session key.

Registered pages use the following URL format:

```text
/local/custompages/view.php?slug=<page-slug>
```

### Example: University Dashboard integration

Install both plugins, then create a page with the following values:

| Field | Example value |
| --- | --- |
| Page title | LearningPlex Overview |
| Page URL slug | `universitydashboard` |
| Provider plugin | `local_universitydashboard` |
| Provider page identifier | `universitydashboard` |
| Roles allowed to view this page | Authority, Deans, HODs and PCs (select the actual roles configured on your Moodle site) |
| Visible | Yes |
| Sort order | `0` |

The resulting page URL is:

```text
/local/custompages/view.php?slug=universitydashboard
```

University Dashboard also checks that non-administrators have one of its approved roles assigned at system level. Registering a page here does not override that restriction.

## Permissions and access control

- `local/custompages:manage` is a system-context write capability granted to the manager archetype by default. The administration menu is registered when `$hassiteconfig` is true; use a site administrator to configure pages.
- For a registered page, a site administrator passes the configured role-list check. Other users must have at least one selected role assigned in any Moodle context.
- Guest and logged-out users do not receive navigation entries.
- A hidden registration or unavailable provider page cannot be opened through `view.php`.
- A provider may implement `can_view_page(string $slug): bool` to apply an additional check during navigation and page access. Providers must enforce any necessary login and authorization in their rendering code as well.
- Role matching is not limited to the system context. Do not select broadly assigned course roles unless those users are intended to have access to the page.

## Creating a provider plugin

To expose a new page, add a non-abstract provider class to an installed Moodle local plugin:

```text
local/example/classes/custompages/provider.php
```

```php
<?php
namespace local_example\custompages;

defined('MOODLE_INTERNAL') || die();

class provider implements \local_custompages\provider {
    public function get_pages(): array {
        return [
            ['slug' => 'overview', 'title' => 'Example Overview'],
        ];
    }

    public function can_view_page(string $slug): bool {
        return $slug === 'overview'
            && isloggedin()
            && !isguestuser()
            && is_siteadmin();
    }

    public function render_page(string $slug): void {
        require_login();
        if (!$this->can_view_page($slug)) {
            throw new \moodle_exception('nopermissions', 'error');
        }
        echo \html_writer::tag('p', 'Example overview content.');
    }
}
```

The interface requires `get_pages(): array` and `render_page(string $slug): void`. The optional `can_view_page()` method is discovered dynamically. Use a stable provider slug, return a nonempty title and render only the page body; Custom Pages supplies the Moodle header and footer. Replace the example's administrator-only rule with the appropriate authorization for your provider.

## Database schema

The plugin creates two tables using Moodle XMLDB (the configured database prefix is applied automatically):

| Table | Purpose |
| --- | --- |
| `local_custompages_pages` | Stores title, unique slug, provider, provider slug, visibility and sort order. |
| `local_custompages_roles` | Stores unique page-to-role mappings. |

Database creation and versioned migrations are handled by `db/install.xml` and `db/upgrade.php`.

## Directory structure

```text
custompages/
├── classes/
│   ├── form/page_form.php   # Registration form and validation
│   ├── manager.php          # Provider discovery, pages and role checks
│   └── provider.php         # Provider interface
├── db/
│   ├── access.php           # Management capability
│   ├── install.xml          # Database schema
│   └── upgrade.php          # Database migrations
├── lang/en/local_custompages.php
├── edit.php                 # Add/edit registration
├── index.php                # Management and deletion
├── lib.php                  # Navigation callback
├── settings.php             # Administration menu registration
├── version.php              # Plugin metadata
└── view.php                 # Registered-page renderer
```

## Troubleshooting

| Issue | Check |
| --- | --- |
| No compatible providers are available | Install a local provider with the expected namespace, class path and interface. Purge caches. |
| Invalid provider page identifier | Use the exact slug returned by the provider's `get_pages()` method. |
| Duplicate URL slug | Choose a different slug for the registration. |
| Page is not in navigation | Check login, visibility, assigned roles, provider access rules and theme navigation support. |
| Page does not exist or provider is unavailable | Verify the registration, provider installation and declared provider slug. |
| User can see a link but cannot open the provider page | Check provider-specific permissions in addition to the Custom Pages role selection. |

## Upgrade and removal

Back up the site before replacing plugin files. Run the Moodle upgrade process after a version change. To remove the plugin, first remove unneeded registrations and review dependent provider integrations, then uninstall via **Site administration > Plugins > Plugins overview**. Uninstalling removes plugin-owned registration data; export or back it up if it is needed later.

## Validation and licence

PHP files in the supplied archive passed PHP syntax checks. Installation and functional tests on a running Moodle site have not been performed. No standalone licence or author metadata was supplied in the archive; confirm the intended licence with the maintainers before redistribution.
