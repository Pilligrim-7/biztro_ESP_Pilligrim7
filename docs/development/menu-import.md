# AI Menu Import

Biztro can turn an uploaded menu file into structured products, and for Pro
organizations it can also generate a complete draft menu design. This document
covers the developer-facing workflow, constraints, and common failure modes.

## Entry points

| Area                    | File                                                                   | Purpose                                                                                             |
| ----------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Upload and review UI    | `src/app/dashboard/menu-items/menu-import/menu-import-form.tsx`        | Reads the file, calls extraction, lets users edit rows, then saves products or creates a full menu. |
| Import option dialog    | `src/app/dashboard/menu-items/import-options.tsx`                      | Lets users choose CSV import or AI import from the products screen and onboarding.                  |
| Item extraction action  | `src/server/actions/item/mutations.ts` (`parseMenuFile`)               | Authenticated server action that extracts menu rows from a PDF or image.                            |
| Product creation action | `src/server/actions/item/mutations.ts` (`bulkCreateItems`)             | Groups extracted rows into products and variants, creates missing categories, and saves items.      |
| Full-menu action        | `src/server/actions/menu-import/mutations.ts` (`createMenuFromImport`) | Pro-only action that creates products, a draft `Menu`, and generated editor `serialData`.           |
| AI and mock models      | `src/server/actions/menu-import/ai.ts`                                 | Runs AI SDK Gateway calls or AI SDK test mocks when simulation is enabled.                          |
| Shared schemas          | `src/lib/types/menu-import.ts`                                         | Zod schemas for extracted rows, file inputs, and generated visual packages.                         |

## Supported inputs

- File types: PDF, PNG, JPEG/JPG, and WEBP.
- Client size limit: 5 MB (`MAX_PDF_FILE_SIZE_MB` in the import form).
- Server schema: `menuImportFileInputSchema` accepts a base64 file payload plus
  one of the MIME types in `SUPPORTED_UPLOAD_MIME_TYPES`.
- Real AI extraction requires `AI_GATEWAY_API_KEY`. Without it, real extraction
  returns a user-facing failure from the server action.

## Workflow

### 1. Parse the source file

The client reads the selected file with `FileReader`, strips the data URL
prefix, and calls `parseMenuFile` with:

- `fileBase64`
- `mimeType`
- `simulateResponse`
- `simulateScenario`

`parseMenuFile` is an `authMemberActionClient` action. It rejects real AI calls
when `AI_GATEWAY_API_KEY` is missing, then calls `extractMenuItemsFromFile`.

The AI prompt asks for Spanish-facing menu fields:

- item name
- variant or size name
- description
- price
- category
- currency (`MXN` or `USD`)
- reliability score
- review flags and reasons
- OCR corrections

The returned rows are normalized for Spanish label casing and description text.
The review grid shows reliability and correction badges so the user can edit
rows before saving.

### 2. Save products only

The "Solo productos" mode sends the reviewed rows to `bulkCreateItems`.

Important behavior:

- Rows are grouped by normalized item name.
- Multiple rows with the same item name become variants of one product.
- Missing variant names default to `Regular` or `Variante N`.
- New categories are created if their names do not already exist for the
  organization.
- Existing product-name collisions are renamed with `(copia)`,
  `(copia 2)`, and so on by `createImportNameAllocator`.
- Currency falls back to the organization's default location currency, then
  `MXN`.
- Basic-plan users cannot exceed `appConfig.itemLimit`; Pro users can import
  without that limit.

After a successful save, the action updates the `menu-items-{organizationId}`
and `categories-{organizationId}` cache tags.

### 3. Create a full menu

The "Menú completo Pro" mode calls `createMenuFromImport`. This path is
server-gated with `isProMember()`, even though the client also shows an upgrade
dialog for non-Pro users.

The action:

1. Reuses the reviewed item rows and the original source file.
2. Calls `analyzeMenuVisualPackage` to choose visual settings from the source
   menu.
3. Creates missing categories and imported products in a transaction.
4. Creates a custom color `Theme` only when the AI did not choose an existing
   color theme.
5. Builds compressed editor `serialData` with `buildGeneratedMenuSerialData`.
6. Creates a draft `Menu` and redirects the client to `/menu-editor/{menuId}`.

Generated editor data currently contains:

- a root `ContainerBlock` with the selected background and colors
- a `HeaderBlock` seeded from organization and default location data
- one `CategoryBlock` per imported category

The source file itself is not stored by the import actions; it is used as input
for extraction and visual analysis.

## Simulation mode

The import page reads the `simulatePdfAi` flag from `src/flags.ts`.

When the flag resolves to `true`:

- the client sends `simulateResponse: true`
- the UI shows a scenario picker (`default` or `variants`)
- `ai.ts` uses `MockLanguageModelV3` instead of AI Gateway
- `AI_GATEWAY_API_KEY` is not required

When the flag resolves to `false`, the same UI path calls the real AI Gateway
model (`google/gemini-3.1-flash-lite`) and requires `AI_GATEWAY_API_KEY`.

## Troubleshooting

### The UI only shows "Simular extracción"

The `simulatePdfAi` flag resolved to `true`. Check the flag configuration in
`src/flags.ts` and the `FLAGS_SIMULATE_PDF_AI` environment value for the
environment you are testing.

### Real extraction fails immediately

Verify `AI_GATEWAY_API_KEY` is set in the server environment. Both
`parseMenuFile` and `createMenuFromImport` check it before making real AI calls.

### A Basic user cannot save all imported rows

`bulkCreateItems` groups rows by product name and checks the resulting product
count against `appConfig.itemLimit`. Reduce the reviewed rows, merge duplicate
names, or upgrade the organization to Pro.

### Full-menu creation is blocked

Full-menu creation is Pro-only. The client blocks non-Pro users with
`UpgradeDialog`, and the server action enforces the same rule with
`isProMember()`.

### Duplicate product names appear after import

This is expected when an imported product name already exists. The allocator
preserves the import by appending `(copia)`, `(copia 2)`, etc.

## Safe changes

- Keep client validation and server schemas aligned when adding file types or
  changing size constraints.
- Update both prompts in `ai.ts` when changing the extracted fields or visual
  package contract.
- Keep `menuImportVisualPackageSchema` synchronized with the theme catalogs in
  `src/lib/types/theme.ts`.
- Preserve server-side Pro and `AI_GATEWAY_API_KEY` checks even when the client
  already gates the UI.
