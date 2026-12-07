# Menu Import Workflow

The menu import flow lets organization members turn an uploaded menu file into
editable catalog products. Pro organizations can also generate a complete draft
menu with an AI-selected visual style.

## Entry Points

- UI route: `src/app/dashboard/menu-items/menu-import/page.tsx`
  (`/dashboard/menu-items/menu-import`)
- Client workflow: `src/app/dashboard/menu-items/menu-import/menu-import-form.tsx`
- Product extraction action: `parseMenuFile` in
  `src/server/actions/item/mutations.ts`
- Full menu generation action: `createMenuFromImport` in
  `src/server/actions/menu-import/mutations.ts`
- AI helpers and prompts: `src/server/actions/menu-import/ai.ts`
- Import schemas and output contracts: `src/lib/types/menu-import.ts`

Both server actions use `authMemberActionClient`, so callers must be signed in
and have an active organization membership.

## Supported Files and Limits

The import input schema accepts these MIME types from
`SUPPORTED_UPLOAD_MIME_TYPES`:

- `application/pdf`
- `image/png`
- `image/jpeg`
- `image/webp`

The form also falls back to file extensions when the browser does not provide a
MIME type. The current client-side size limit is 5 MB
(`MAX_PDF_FILE_SIZE_MB`). The server schema validates type and base64 presence,
but not file size, so keep the client limit in sync if adding other upload
surfaces.

## Modes

### Solo productos

1. The user uploads a PDF or image.
2. `parseMenuFile` calls `extractMenuItemsFromFile`.
3. The AI returns rows with product name, variant, description, price,
   category, currency, reliability score, review reasons, and OCR corrections.
4. The user reviews the editable grid.
5. `bulkCreateItems` saves products and creates missing categories.

Rows with the same normalized name are grouped into one menu item with multiple
variants. Duplicate names already in the organization are renamed with
`(copia)`, `(copia 2)`, and so on by `createImportNameAllocator`.

Basic organizations can import only up to `appConfig.itemLimit` products in
total. The UI shows the upgrade dialog before saving, and `bulkCreateItems`
enforces the limit server-side.

### Menú completo Pro

1. The user selects **Menú completo Pro** and uploads the source file.
2. The same product extraction step populates the review grid.
3. `createMenuFromImport` reruns visual analysis against the original file with
   `analyzeMenuVisualPackage`.
4. The action creates any missing categories and imported items.
5. It builds compressed Craft.js serial data with
   `buildGeneratedMenuSerialData`.
6. It creates a draft `Menu` and redirects the user to `/menu-editor/{menuId}`.

The full-menu path is Pro-only in both the UI and the server action. It also
requires the original file base64 to still be available in the form state; if
the user edits rows after parsing, the visual analysis still uses the original
file while the saved product data comes from the edited grid.

## AI Gateway and Simulation

Real AI calls require `AI_GATEWAY_API_KEY`. Without it:

- `parseMenuFile` returns a user-facing configuration error.
- `createMenuFromImport` returns a visual design configuration error.

The AI model is selected in `src/server/actions/menu-import/ai.ts` as
`google/gemini-3.1-flash-lite` through the Vercel AI SDK Gateway.

For local development and tests, the page reads the `simulatePdfAi` flag from
`src/flags.ts`. Set `FLAGS_SIMULATE_PDF_AI=1` to enable mock responses in the
UI. The mock path still exercises the same schemas and client review flow, but
uses `MockLanguageModelV3` instead of the gateway. The form exposes two mock
scenarios:

- `default` - simple products.
- `variants` - repeated product names that become variants.

## Visual Menu Generation

`analyzeMenuVisualPackage` asks the model to choose from the app's existing
visual catalog:

- font themes
- color themes
- theme presets
- image presets

The visual package is normalized before saving:

- invalid font themes fall back to `DEFAULT`
- image presets can require dark or light tone compatibility
- built-in color themes are preferred when they satisfy the requested tone
- custom color themes are allowed only through the generated schema

If the generated package references an unknown font theme after normalization,
`createMenuFromImport` throws and reports the error to Sentry with
`section=menu-import-visual-design`.

## Generated Data

`buildGeneratedMenuSerialData` creates the initial editor tree:

- `ROOT` container with generated surface color and optional background image
- one `HeaderBlock` using organization and default location data
- one `CategoryBlock` per imported category

The tree is JSON-stringified, compressed with `lzutf8`, and stored on the menu's
`serialData` field. Imported full menus are created as `DRAFT`.

Cache tags updated after full-menu creation:

- `menus-{organizationId}`
- `menu-{menu.id}`
- `menu-items-{organizationId}`
- `categories-{organizationId}`

## Troubleshooting

| Symptom                                                                                     | Likely cause                                                                                | What to check                                                                                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| "La funcionalidad de importar archivos requiere configurar una clave de API del AI Gateway" | Real extraction is enabled without `AI_GATEWAY_API_KEY`.                                    | Add the env var or enable `FLAGS_SIMULATE_PDF_AI=1` locally.                                                      |
| "Formato no soportado"                                                                      | The uploaded file is not PDF, PNG, JPG/JPEG, or WEBP.                                       | Confirm the browser-provided MIME type or file extension.                                                         |
| "El archivo es demasiado grande"                                                            | Client-side file size is above 5 MB.                                                        | Compress or split the source menu before upload.                                                                  |
| Extracted rows are flagged "Revisar"                                                        | The model detected low confidence, OCR corrections, inferred prices, or ambiguous branding. | Review the row tooltip, corrections, and price/category before saving.                                            |
| Basic plan cannot save all imported rows                                                    | `itemCount + groupedItems.length` exceeds `appConfig.itemLimit`.                            | Upgrade to Pro or reduce imported products.                                                                       |
| Full-menu generation fails after extraction                                                 | Missing AI Gateway key, invalid generated visual package, or transaction failure.           | Check Sentry tags `menu-import-visual-design` and `menu-import-full-menu`, then retry with a clearer source file. |

## Common Pitfalls

- Do not add a new upload route without reusing
  `menuImportFileInputSchema`; otherwise file support can drift.
- Keep any new import mode gated server-side. UI Pro checks are only UX.
- Preserve `reset()` calls in the client action hooks after success and
  handled failures to avoid stale safe-action state on navigation.
- Do not trust AI extraction blindly. The review grid is part of the workflow,
  especially for inferred prices, OCR corrections, and brand-like names.
