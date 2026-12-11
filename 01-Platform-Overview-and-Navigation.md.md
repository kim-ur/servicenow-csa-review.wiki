# 01 – Platform Overview & Navigation

## 1. What is ServiceNow?

ServiceNow is a cloud-based digital workflow platform. It provides a shared data model and platform capabilities used to build and operate workflows across IT, employee, customer, and other business functions.

Common platform capabilities include:
- A relational data model built from tables, records, and fields.
- Forms and lists for viewing and maintaining records.
- Workflow automation and business logic.
- Role-based security and Access Control Lists (ACLs).
- Reporting, dashboards, integrations, and application development.

**Example:** An employee submits an access request through the Service Catalog. The request is stored as records, routed for approval, fulfilled by an assignment group, and tracked through its lifecycle.

## 2. Instance fundamentals

An **instance** is an organization's ServiceNow environment, with its own URL, data, configuration, users, and enabled applications.

Typical environments:
- **Development:** Build and test configuration.
- **Test/QA:** Validate changes and integrations.
- **Production:** Live business operations.

Best practice:
- Keep development, test, and production separated.
- Promote reviewed changes through a controlled deployment process.
- Avoid direct experimentation in production.
- Protect credentials and sensitive data.

An instance is not the same thing as an application. An instance hosts applications and platform data.

## 3. Applications, modules, and navigation

- **Application:** A logical grouping of related functionality.
- **Module:** A navigational entry within an application, often opening a list, form, report, or page.
- **Application Navigator:** The navigation area used to find applications and modules.
- **All:** The area/search experience used to locate available applications and modules; exact UI varies by experience and release.
- **Favorites:** Shortcuts to frequently used modules or records.
- **History:** Recently visited destinations, where supported.

**Practical exercise**
1. Open the Application Navigator.
2. Search for `Incidents`.
3. Open the incident list.
4. Add the module to Favorites.
5. Open an incident and identify its form sections and related lists.

## 4. User interfaces and experiences

ServiceNow offers multiple user experiences. The interface available depends on the instance, release, plugins, roles, and organizational configuration.

- **Platform UI / classic interface:** Traditional forms, lists, and navigation.
- **Service Portal:** Configurable portal experience commonly used for employee self-service.
- **Employee Center:** Employee-facing experience for finding services, help, and content.
- **Workspaces:** Role-focused interfaces that bring related records and tools together.
- **Mobile experiences:** Access to supported workflows from mobile devices.

Do not assume every user sees the same interface. Roles, configuration, and application access can change what is visible.

## 5. Forms, lists, and records

A **record** is one row in a table. A **field** stores one attribute of that record. A **form** displays one record; a **list** displays multiple records.

Examples:
- Incident form: one incident record.
- Incident list: many incident records.
- Number: human-readable identifier.
- State: lifecycle status.
- Assigned to: reference to a user record.
- Assignment group: reference to a group record.

### Form anatomy
- Header/form context menu: record actions and form options.
- Fields: editable or read-only data.
- Sections: organize fields.
- Related lists: show associated records, such as tasks, approvals, or attachments.
- Activity stream: may display comments and work notes.

### List anatomy
- Column headers: sort records.
- Filter/breadcrumb: define the record query.
- Search: search a selected field or configured search scope.
- Personalize list: select visible columns, where permitted.
- Context menu: access list and record actions.

## 6. Search and filtering

A filter is a condition used to return a subset of records.

Example: Find active incidents assigned to the Network team:
- Active is true
- Assignment group is Network
- Optionally, State is not Closed

Conditions can be combined using AND/OR logic. Confirm the filter's logic before saving or sharing it.

**Exam reminder:** A filter changes which records are displayed; it does not automatically change the records themselves.

## 7. Configuration versus customization

- **Configuration:** Uses supported platform settings and tools to adapt behavior.
- **Customization:** Adds or changes behavior beyond baseline platform functionality, potentially increasing maintenance effort.

Prefer supported configuration and out-of-box capabilities when they meet requirements. Avoid unnecessary customizations because they can complicate upgrades and support.

## 8. Quick knowledge check

1. What is the difference between an instance and an application?
2. How does a form differ from a list?
3. What is a module?
4. Why should configuration be tested outside production?
5. Does applying a list filter update the underlying records?

**Answers:** An instance is an environment; an application groups functionality. A form displays one record; a list displays multiple records. A module is a navigation entry. Non-production testing reduces operational risk. A filter only changes the displayed result set.
