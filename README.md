# BackgroundRemover AI — AI Image & Design Tools

A browser-based image background-removal studio built as a Web Technology and Internet Programming capstone project. The application combines an in-browser BRIA RMBG-1.4 neural segmentation model with a local edge-aware fallback, interactive mask refinement, backdrop replacement, and PNG export.

> **Implementation note:** The supplied project is currently a static frontend. The uploaded `index.html` does not contain a custom backend server, Supabase integration, database tables, user authentication, or custom API endpoints. The README documents the working frontend as it exists and labels proposed backend/database additions as future architecture—not as features that are already connected.

## 1. Project Description

BackgroundRemover AI helps users isolate the foreground subject in an image and remove or replace its background. Users can choose a built-in sample or upload a PNG, JPG, or WEBP image. The studio creates an initial cutout, displays different views of the result, and provides controls to refine the alpha mask and export the edited image.

The main segmentation path loads the Transformers.js runtime in the browser and uses the `briaai/RMBG-1.4` model hosted on Hugging Face. If the neural runtime or model cannot be loaded, the application falls back to its locally implemented border-colour clustering and edge-aware segmentation routine.

The page also contains educational sections explaining a five-stage segmentation pipeline, a static model benchmark chart, code integration examples, and a curated directory of background-removal tools and research resources.

## 2. Problem Statement

Removing an image background manually can take time and requires image-editing skills. Automatic tools may also produce rough edges or remove parts of the subject. This project demonstrates an accessible browser-based workflow for generating a foreground cutout and allowing the user to inspect and refine the result before downloading it.

## 3. Objectives

- Provide an easy-to-use interface for uploading an image or selecting a sample.
- Demonstrate browser-based AI image segmentation using BRIA RMBG-1.4 and Transformers.js.
- Provide a local fallback when the neural model cannot be downloaded or initialized.
- Allow users to inspect the original image, cutout, and alpha mask.
- Support manual background removal and foreground restoration.
- Offer adjustable segmentation, edge, and colour-decontamination parameters.
- Allow transparent or coloured/gradient backgrounds and PNG export.
- Explain the main ideas behind image segmentation and background-removal models.

## 4. Project Features

### Image studio

- Three built-in samples: headphones, sneaker, and camera.
- Upload through the file picker or drag-and-drop.
- Supported upload formats are PNG, JPG/JPEG, and WEBP (subject to browser decoding support).
- Compare Split, Cutout, and Alpha Mask viewing modes.
- Split comparison overlay for inspecting the original and processed image.
- Wand BG mode to remove a clicked connected background region.
- Erase BG and Restore FG brush modes for manual mask editing.
- Undo the most recent brush/wand edits and reset the mask to the latest segmentation result.

### Segmentation and refinement

- Neural segmentation using BRIA RMBG-1.4 in the browser.
- Local fallback based on border-colour palette estimation, multi-cluster colour distance, Sobel edge detection, and border-seeded flood fill.
- Adjustable background sensitivity, edge feathering, colour decontamination, and brush radius.
- Option to remove interior background holes.
- Processing progress indicator and image telemetry for resolution, foreground percentage, background percentage, and processing time.

### Background and export

- Transparent, white, ice-blue, dark-slate, and gradient backdrop choices.
- Custom backdrop colour picker.
- Download the composited cutout as a PNG.
- Download the grayscale alpha mask as a PNG.

### Learning and reference content

- Interactive five-stage ML pipeline explainer.
- Chart.js chart showing the page's published U²-Net and U²-Net† model-size and speed figures. These are static reference values, not measurements taken from the visitor's device.
- Copyable example snippets for Python `rembg`, browser-side `@imgly/background-removal`, and the remove.bg REST API. These are educational examples; they are not connected as application API services.
- Filterable reference directory for models, SDKs, and online tools.
- Responsive navigation and animated background effects, including a shimmer toggle.

## 5. Technology Stack

| Area | Technology | Usage in this project |
|---|---|---|
| Markup | HTML5 | Page structure, controls, and canvas elements |
| Styling | CSS3 | Custom styles, animations, glassmorphism, responsive layout |
| Utility CSS | Tailwind CSS CDN 3.4.17 | Layout and utility classes |
| Programming | Vanilla JavaScript (ES6+) | UI events, image processing, model loading, and rendering |
| Image processing | HTML Canvas API | Pixel access, alpha-mask generation, compositing, and PNG export |
| Browser file access | File API / FileReader | Read local image files in the browser |
| AI runtime | Hugging Face Transformers.js 3.4.2 | Load and execute the image segmentation model in the browser |
| AI model | BRIA RMBG-1.4 | Neural foreground/background segmentation |
| Model execution | ONNX Runtime WebAssembly backend through Transformers.js | Browser-side model execution configuration |
| Charts | Chart.js 4.4.1 | Static model benchmark visualisation |
| Icons | Lucide 0.460.0 | Interface icons |
| Fonts | Inter and JetBrains Mono via Google Fonts | Interface typography and technical values |

The HTML loads Tailwind CSS, Chart.js, and Lucide from CDNs. Transformers.js is dynamically imported only when neural segmentation is requested. The neural model weights are retrieved from Hugging Face when needed.

## 6. Frontend Architecture and Technologies

The frontend is contained in `frontend/index.html`. It is a self-contained page with embedded CSS and JavaScript; there is no separate frontend build system or package manager configuration in the submitted source.

The main frontend responsibilities are:

1. **Presentation layer:** HTML sections for the live studio, controls, ML architecture explainer, benchmark chart, code examples, and reference directory.
2. **Styling layer:** Custom CSS variables and animations combined with Tailwind utility classes.
3. **Interaction layer:** Vanilla JavaScript event listeners manage uploads, sample selection, display modes, sliders, brush actions, undo/reset, and downloads.
4. **Image-processing layer:** Canvas elements hold the original image, the cutout, and the displayed output. Pixel buffers store the image and alpha mask.
5. **AI layer:** Transformers.js is loaded on demand to execute BRIA RMBG-1.4 in the browser. A local JavaScript segmentation routine is used as a fallback.

### Image-processing workflow

```text
Built-in sample / User image
            |
            v
      Browser File API
            |
            v
  Image loaded into Canvas
            |
            v
   Initial local segmentation
            |
            +------------------------------+
            |                              |
            v                              v
   BRIA RMBG-1.4 neural path       Local edge-aware fallback
   (Transformers.js in browser)    (colour clusters + Sobel + flood fill)
            |                              |
            +---------------+--------------+
                            |
                            v
                 Alpha-mask post-processing
             (threshold / feather / decontamination)
                            |
                            v
              Manual refinement and compositing
                            |
                            v
                  PNG cutout / mask export
```

Uploaded images are read into the browser and processed through Canvas. The supplied code does not send the user's image to a custom application server or store it in a database. The browser does need network access to retrieve external libraries and, on first neural use, the model runtime/weights.

## 7. Backend Architecture and Technologies

**Current status: no backend is implemented.** There is no Node.js, Express, Flask, Django, FastAPI, or other server application in the supplied project. There are no server routes, controllers, middleware, API keys, or server-side image-processing jobs.

The current app is designed to run as a static website. Its primary AI inference path runs client-side through Transformers.js, and its fallback is ordinary JavaScript running in the browser. A separate backend is therefore not required to run the current version.

### Suggested backend for a future version (not included)

If the project is extended with accounts, persistent job history, or server-side processing, a possible backend could use Node.js and Express:

- **Routes:** receive image-processing requests and return job information.
- **Controllers:** validate requests and coordinate processing.
- **Services:** call a selected image-removal provider or run a server-side model.
- **Middleware:** validate authentication, file type, file size, and request limits.
- **Storage integration:** save original/output files in object storage rather than in database rows.

This is a recommended extension only. No backend setup or commands are necessary for the current frontend.

## 8. Supabase Database Integration

**Current status: Supabase is not integrated.** The supplied HTML does not import the Supabase JavaScript client, initialize a Supabase project, read Supabase environment variables, or make database/storage/auth calls.

The current application has no persistent user profiles, saved jobs, image history, or cloud image storage. The processing state is kept in JavaScript memory while the page is open, and exported files are downloaded by the browser.

### Suggested future Supabase services (not configured)

A future multi-user version could use:

- **Supabase Auth** for account registration and sign-in.
- **Supabase Database** for processing-job metadata and ownership.
- **Supabase Storage** for optional original and processed image files.
- **Row Level Security (RLS)** so users can access only their own records.

Do not add a Supabase service-role key to frontend JavaScript. Any privileged key must remain on a trusted backend.

## 9. Database Schema / Tables

**Current database schema: none.** There are no SQL migrations or database tables included in this submission.

For a future Supabase-enabled version, the following is one possible metadata table. It is a design proposal only and has not been created or connected to the app.

### Proposed `image_jobs` table

| Column | Suggested type | Purpose |
|---|---|---|
| `id` | `uuid` (primary key) | Unique processing job identifier |
| `user_id` | `uuid` (references `auth.users.id`) | Owner of the job |
| `original_file_path` | `text` | Storage path for the optional original image |
| `output_file_path` | `text` | Storage path for the processed PNG |
| `status` | `text` | Job state such as `queued`, `processing`, `completed`, or `failed` |
| `created_at` | `timestamptz` | Job creation timestamp |
| `updated_at` | `timestamptz` | Last status update |

Recommended future access policy: enable RLS and restrict row selection, insertion, updates, and deletion to the authenticated user whose ID matches `user_id`. Store image bytes in Supabase Storage, not as large binary values in this metadata table.

## 10. Authentication and Authorization

**Current status: no authentication or authorization is implemented.** Users can open the page without an account. The code has no login/register UI, session handling, roles, protected routes, or user-specific data.

For a future cloud-backed version, Supabase Auth could provide user accounts. Authorization should be enforced with RLS policies on database records and private Storage buckets. Hiding a button in the frontend is not a substitute for server-side access control.

## 11. API Endpoints and Documentation

**Current status: no custom project API endpoints exist.** The frontend does not call a project-owned `/api/...` service. The remove.bg `curl` command and the `rembg` / `@imgly` code blocks displayed in the page are examples for developers; they are not active endpoints used by the current app.

The application does use external resources, including CDN-hosted libraries and the Hugging Face model repository. These are dependencies/model assets, not endpoints implemented by this project.

### Proposed API contract for a future backend (not implemented)

| Method | Proposed endpoint | Purpose | Suggested response |
|---|---|---|---|
| `GET` | `/api/health` | Check whether the backend is available | `{ "status": "ok" }` |
| `POST` | `/api/v1/remove-background` | Accept an image and request background removal | Job ID, status, and output URL |
| `GET` | `/api/v1/jobs/:jobId` | Retrieve processing status and result metadata | Job details and result URL |
| `DELETE` | `/api/v1/jobs/:jobId` | Delete a user's job and associated stored files | Success/error status |

These routes are planning examples only. They cannot be called in the current build because no backend server is supplied.

## 12. AI Integration Details

### Active neural model

- **Runtime:** Transformers.js, loaded dynamically from the jsDelivr CDN (`@huggingface/transformers` version `3.4.2`).
- **Model repository:** `briaai/RMBG-1.4` on Hugging Face.
- **Model loading:** `AutoModel.from_pretrained()` and `AutoProcessor.from_pretrained()` load the model and image processor the first time neural segmentation is run. The loaded model is cached in memory for subsequent runs during the same page session.
- **Input preparation:** The application limits the canvas working image to a maximum dimension of 960 pixels. The configured processor uses a 1024 × 1024 model input size.
- **Output:** The predicted mask is resized to the working image dimensions, then processed into an alpha mask for the cutout.
- **Execution:** The code configures the ONNX WebAssembly backend to use one thread. Model execution is performed in the browser.

### Local fallback

If loading or executing the neural model fails, the application catches the error and switches to its local segmentation routine. This routine estimates a background colour palette from image borders, groups border colours using a lightweight K-means-style procedure, calculates Sobel edge magnitudes, and uses a border-seeded flood-fill approach to distinguish background pixels from the subject.

### Mask post-processing

The alpha mask can be adjusted using threshold/sensitivity and feathering controls. The cutout builder also applies colour decontamination to partially transparent edge pixels. The final cutout can then be shown against a selected backdrop or exported as PNG.

### Important model-profile clarification

The selector contains profile labels referring to U²-Net, U²-Net†, and BiRefNet-style settings. In the supplied JavaScript, those profiles adjust parameters for the local fallback routine; they do **not** load U²-Net or BiRefNet model weights. The active neural model that is actually loaded is BRIA RMBG-1.4. The other model names appear in educational content, reference links, benchmark material, and code examples.

## 13. Project Folder Structure

The ZIP is organized as follows:

```text
BackgroundRemover-AI/
├── README.md
├── frontend/
│   └── index.html          # Complete current browser application
├── backend/
│   └── .gitkeep            # Reserved placeholder; no backend code yet
└── supabase/
    └── migrations/
        └── .gitkeep        # Reserved placeholder; no DB migrations yet
```

### Folder responsibilities

- `frontend/`: current working website. The supplied HTML contains the page markup, CSS, JavaScript, embedded sample images, and client-side AI integration.
- `backend/`: reserved for a future API server. It is currently empty and is not needed to run the project.
- `supabase/migrations/`: reserved for future SQL migrations. No Supabase project configuration, schema, or migration is currently present.

The backend and Supabase directories are included only to make the intended separation clear for future development; they do not imply that those components are already implemented.

## 14. Installation and Setup Instructions

### Prerequisites

- A modern browser such as a recent version of Chrome, Edge, or Firefox.
- Python 3 **or** Visual Studio Code with the Live Server extension (for a local static web server).
- Internet access to load the CDN dependencies and download the neural model the first time it is used.

No `npm install`, `pip install`, database setup, API key, or build step is required for the current version.

### Step 1 — Extract the project

Extract `BackgroundRemover-AI.zip`. Open the extracted `BackgroundRemover-AI` folder in your code editor.

### Step 2 — Start a local web server

From the project root, run:

```bash
python -m http.server 8000 --directory frontend
```

Alternatively, open `frontend/index.html` with VS Code Live Server.

### Step 3 — Open the website

Visit:

```text
http://localhost:8000
```

### Step 4 — Try the studio

1. Select one of the built-in samples or upload a local image.
2. Inspect the initial cutout in Compare Split, Cutout, or Alpha Mask mode.
3. Run neural segmentation with the BRIA RMBG-1.4 button. For an uploaded image, the page also attempts to start neural segmentation automatically.
4. Adjust sensitivity, feathering, and colour decontamination as needed.
5. Use Wand BG, Erase BG, or Restore FG to refine the result.
6. Select a backdrop and download the cutout PNG or alpha-mask PNG.

The first neural run may take longer because the runtime and model weights must be downloaded and initialized. If model loading fails (for example, due to network restrictions), the local fallback is used.

## 15. Environment Variables Configuration

**Current status: no environment variables are required.** The static frontend does not read a `.env` file and there is no backend process to configure.

| Variable | Required now? | Purpose |
|---|---:|---|
| None | No | The current browser-only version has no application secrets or runtime configuration variables. |

For a future Supabase integration, a frontend build could use public project URL and publishable/anon key values (for example, `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`) through the framework's environment configuration. Those variables are examples for a future implementation; this HTML currently does not read them. Never expose a Supabase service-role key in frontend code.

## 16. Application Screenshots

No separate application screenshots were provided with the source file, so this README does not include fabricated screenshots. The page includes three embedded sample-image thumbnails (headphones, sneaker, and camera), but these are input samples rather than screenshots of the running interface.

To add genuine screenshots after launching the app, create a `docs/screenshots/` folder and add captures such as:

- `studio-default.png` — initial studio and sample image.
- `studio-compare.png` — original/cutout split comparison.
- `studio-refinement.png` — refinement controls and brush modes.
- `studio-export.png` — selected backdrop and export controls.
- `ml-architecture.png` — architecture explainer and benchmark section.

Then embed them in this section using relative Markdown image paths.

## 17. Deployment Details

**Current status: no deployment URL or hosting configuration was included.** Since the current project is a static frontend, it can be deployed to any static web host without a server build step.

Examples include GitHub Pages, Netlify, or Vercel static hosting. Configure the published site root to the `frontend/` directory (the folder containing `index.html`). There is no build command for the current version.

Deployment considerations:

- Use HTTPS and allow the required CDN/model-host requests.
- The first neural inference needs a network connection to retrieve Transformers.js and BRIA model files.
- Some institutional networks or restrictive Content Security Policies may block external model downloads; the local fallback may still run after the page and required base libraries load.
- A future backend/Supabase-enabled version will require separate server and database configuration; the current deployment instructions do not deploy those planned components.

## 18. Future Enhancements

- Add a backend API for optional server-side processing and job management.
- Integrate Supabase Auth for accounts and Supabase Database for saved job metadata.
- Add private Supabase Storage buckets for optional image history and output files, protected with RLS.
- Add upload-size limits, clearer file-validation messages, and more robust error reporting.
- Add batch image processing and more export formats.
- Add persistent user preferences and processing history after a secure backend/database integration.
- Add automated frontend tests and performance testing on different browsers/devices.
- Add genuine application screenshots and a live deployment link to the documentation.
- Evaluate additional segmentation models as actual runtime integrations, with model licensing and performance documented individually.

## 19. References and Documentation

The project page itself includes links to several of these resources. They are listed here for developers who want to understand or extend the implementation.

### AI models and research

- [BRIA RMBG-1.4 — Hugging Face model](https://huggingface.co/briaai/RMBG-1.4)
- [U²-Net — Official GitHub repository](https://github.com/xuebinqin/u-2-net)
- [U²-Net paper (Pattern Recognition, 2020)](https://xuebinqin.github.io/U2Net_PR_2020.pdf)
- [IS-Net / DIS — Official GitHub repository](https://github.com/xuebinqin/DIS)
- [DIS5K dataset — Hugging Face](https://huggingface.co/datasets/nobg/DIS5K)
- [BiRefNet — Official GitHub repository](https://github.com/zhengpeng7/birefnet)

### Runtime, libraries, and tools

- [Hugging Face Transformers.js documentation](https://huggingface.co/docs/transformers.js/index)
- [Transformers.js on jsDelivr](https://www.jsdelivr.com/package/npm/@huggingface/transformers)
- [rembg — GitHub repository](https://github.com/danielgatis/rembg)
- [@imgly/background-removal — GitHub repository](https://github.com/imgly/background-removal-js)
- [remove.bg API documentation](https://www.remove.bg/a/api-docs)

### Frontend libraries

- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Chart.js documentation](https://www.chartjs.org/docs/latest/)
- [Lucide icons](https://lucide.dev/)
- [MDN: Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [MDN: File API](https://developer.mozilla.org/en-US/docs/Web/API/File_API)

### Optional future backend/database references

- [Supabase documentation](https://supabase.com/docs)
- [Supabase Auth documentation](https://supabase.com/docs/guides/auth)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Express documentation](https://expressjs.com/)

---

**Project:** BackgroundRemover AI  
**Project type:** Web Technology & Internet Programming capstone  
**Current implementation:** Static frontend with client-side AI and local fallback  
