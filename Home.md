Welcome to the CRM wiki!
<html>
<body>
<!--StartFragment--><h1 data-lfile-container="a03dc1d3-3b69-4dbf-aa62-c1f76693c9f4" data-pm-slice="1 3 []">CRM Build Plan (Windows): Prompts for Cursor / Claude Code</h1><p>A phase-by-phase plan for building a HubSpot/Salesforce-style CRM with AI-assisted coding on Windows 10/11 using PowerShell 7. Each phase has a goal, a pasteable prompt (or a few), and a checklist for what to verify before moving on.</p><h2>How to use this plan</h2><ul><li><strong>One slice per prompt.</strong> Paste one prompt, review the diff, run it, commit. Don't batch phases.</li><li><strong>Commit after every working slice</strong> so you can roll back when the AI goes sideways.</li><li><strong>Make the AI plan first.</strong> For anything non-trivial, start the prompt with "Propose a plan and the files you'll touch. Wait for my approval." (In Claude Code, use plan mode; in Cursor, use Ask or Plan before Agent.)</li><li><strong>Paste errors back verbatim.</strong> Don't paraphrase; include the full stack trace or browser console output.</li><li><strong>Keep a <code spellcheck="false" autocorrect="off" autocapitalize="off">docs/progress.md</code>.</strong> Ask the AI to update it after each slice (done, in progress, known issues). It's your memory when you start a fresh chat.</li></ul><p><strong>Naming note:</strong> the original plan uses <code spellcheck="false" autocorrect="off" autocapitalize="off">organizations</code> for customer companies. In a multi-tenant app that collides with the tenant concept, so this plan uses <strong><code spellcheck="false" autocorrect="off" autocapitalize="off">workspaces</code></strong> for tenants (your customers' teams) and <strong><code spellcheck="false" autocorrect="off" autocapitalize="off">companies</code></strong> for the accounts being sold to.</p><hr><h2>Phase 0: Project setup and AI rules</h2><p><strong>Goal:</strong> a running skeleton plus a rules file that keeps every later prompt consistent.</p><p><strong>Step 1: Install the tools (one time).</strong> Open <strong>PowerShell as Administrator</strong> and run:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">wsl --install
winget install --id Microsoft.PowerShell -e
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Docker.DockerDesktop -e
winget install --id Microsoft.VisualStudioCode -e</code></pre><p>Reboot when <code spellcheck="false" autocorrect="off" autocapitalize="off">wsl --install</code> finishes. Docker Desktop uses the WSL 2 backend, and virtualization must be enabled in your BIOS/UEFI. Then install your AI tool:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell"># Cursor
winget install --id Anysphere.Cursor -e

# Claude Code (native Windows installer; requires Git for Windows)
irm https://claude.ai/install.ps1 | iex</code></pre><p>If a winget ID or installer command has changed, run <code spellcheck="false" autocorrect="off" autocapitalize="off">winget search &lt;name&gt;</code> or check the vendor's install page.</p><p><strong>Step 2: Configure Windows (one time).</strong> In an elevated PowerShell:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell"># Allow long file paths (deep node_modules trees)
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force

# Allow local scripts to run
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned</code></pre><p>Then close it and open a normal <strong>PowerShell 7</strong> window (<code spellcheck="false" autocorrect="off" autocapitalize="off">pwsh</code>) for everything else, starting with Git settings:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">git config --global core.autocrlf input
git config --global core.longpaths true
git config --global init.defaultBranch main</code></pre><p><strong>Step 3: Create the project (PowerShell 7).</strong> Use a short path outside OneDrive-synced folders; sync can corrupt <code spellcheck="false" autocorrect="off" autocapitalize="off">node_modules</code> and lockfiles:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">mkdir C:\dev -Force; cd C:\dev
npx create-next-app@latest crm --typescript --tailwind --eslint --app --src-dir
cd crm
npx shadcn@latest init
npm install zod @supabase/supabase-js @supabase/ssr
npm install -D supabase cross-env

# The Supabase CLI is a dev dependency, so run it as: npx supabase &lt;command&gt;
npx supabase init

# Force LF line endings in the repo
"* text=auto eol=lf" | Out-File -Encoding ascii .gitattributes</code></pre><p><strong>Prompt 0.1: Rules file</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Create the project rules file for this repo (CLAUDE.md for Claude Code, or .cursor/rules/crm-architecture.mdc for Cursor). It must enforce:

Stack: Next.js App Router, TypeScript strict, Tailwind, shadcn/ui, Supabase (Postgres, Auth, RLS), Zod, Inngest for background jobs.

Architecture:
- src/db/queries/*: all database reads/writes. Components never call Supabase directly.
- src/actions/*: server actions. Each one validates input with Zod, checks auth and workspace membership, then calls a query function.
- src/components/*: UI only, no business logic.
- src/lib/validators/*: shared Zod schemas, reused by forms and actions.
- Every table has workspace_id and RLS policies. Never use the service-role key in client code.

Conventions:
- No `any`. No unused code. Small files (&lt;300 lines).
- Server components by default; 'use client' only when needed.
- After every change, run typecheck and lint and fix errors before finishing.
- Update docs/progress.md at the end of each task.

Environment: I develop on Windows 11 with PowerShell 7; production (Vercel) runs on Linux.
- Any terminal commands you give me must be PowerShell 7 syntax, one command per line. Never bash-only syntax (export, rm -rf, touch, heredocs).
- npm scripts and tooling must be cross-platform: use cross-env for environment variables and Node scripts instead of shell scripts.
- Build file paths with path.join / path.resolve in code; never hardcode path separators.
- All text files use LF line endings.
- Import paths must match file names exactly, including letter case (Linux builds are case-sensitive).

Do not build any features yet.</code></pre><p><strong>Prompt 0.2: App scaffold</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Set up the base app layout: a sidebar (Dashboard, Contacts, Companies, Deals, Tasks, Automations, Settings), a top bar with a placeholder search box, and a responsive content area using shadcn components. Add empty placeholder pages for each route. Include light/dark mode. Do not add data logic yet.</code></pre><h3>Walkthrough: doing Prompts 0.1 and 0.2 on Windows</h3><p>Run everything in PowerShell 7 from <code spellcheck="false" autocorrect="off" autocapitalize="off">C:\dev\crm</code>. Each prompt has two routes: paste the prompt into your AI tool (route A), or run the script to get the same result directly (route B). Use route B when the AI drifts, or to compare its output.</p><p><strong>Before you start: commit a clean baseline and open the project</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">cd C:\dev\crm
git add -A
git commit -m "chore: scaffold Next.js, shadcn, supabase"

# Pick one:
cursor .     # Cursor (or File &gt; Open Folder)
claude       # Claude Code, runs in this terminal</code></pre><p><strong>Prompt 0.1: rules file</strong></p><p><em>Step 1. Create the folders the rules describe, a typecheck script, and a progress log.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">foreach ($d in "src\db\queries", "src\actions", "src\components", "src\lib\validators") {
  New-Item -ItemType Directory -Force $d | Out-Null
  New-Item -ItemType File -Force "$d\.gitkeep" | Out-Null
}
New-Item -ItemType Directory -Force docs | Out-Null
Set-Content docs\progress.md "# Progress`n" -Encoding utf8
npm pkg set 'scripts.typecheck=tsc --noEmit'</code></pre><p><em>Step 2, route A (the AI writes it).</em> In Claude Code, paste Prompt 0.1 and approve the file write; it creates <code spellcheck="false" autocorrect="off" autocapitalize="off">CLAUDE.md</code>. In Cursor, open Agent chat (Ctrl+L), paste Prompt 0.1 and accept; it creates <code spellcheck="false" autocorrect="off" autocapitalize="off">.cursor\rules\crm-architecture.mdc</code>. Check that the Environment section is in the file.</p><p><em>Step 2, route B (a script writes both files).</em> One shared rules text feeds both tools. Cursor needs the extra header so the rule always applies.</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">$rules = @'
# CRM project rules

## Stack
Next.js App Router, TypeScript strict, Tailwind, shadcn/ui, Supabase (Postgres, Auth, RLS), Zod, Inngest for background jobs.

## Architecture
- src/db/queries/*: all database reads and writes. Components never call Supabase directly.
- src/actions/*: server actions. Each one validates input with Zod, checks auth and workspace membership, then calls a query function.
- src/components/*: UI only, no business logic.
- src/lib/validators/*: shared Zod schemas, reused by forms and actions.
- Every table has workspace_id and RLS policies. Never use the service-role key in client code.

## Conventions
- No `any`. No unused code. Small files (under 300 lines).
- Server components by default; add 'use client' only when needed.
- After every change, run `npm run typecheck` and `npm run lint` and fix errors before finishing.
- Update docs/progress.md at the end of each task.

## Environment
I develop on Windows 11 with PowerShell 7; production (Vercel) runs on Linux.
- Give terminal commands in PowerShell 7 syntax, one command per line. Never bash-only syntax (export, rm -rf, touch, heredocs).
- npm scripts and tooling must be cross-platform: use cross-env for environment variables and Node scripts instead of shell scripts.
- Build file paths with path.join / path.resolve in code; never hardcode path separators.
- All text files use LF line endings.
- Import paths must match file names exactly, including letter case (Linux builds are case-sensitive).
'@

$rules | Set-Content -Encoding utf8 CLAUDE.md

New-Item -ItemType Directory -Force .cursor\rules | Out-Null
"---`ndescription: CRM architecture and Windows environment rules`nalwaysApply: true`n---`n`n$rules" |
  Set-Content -Encoding utf8 .cursor\rules\crm-architecture.mdc</code></pre><p><em>Step 3. Verify and commit.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">Get-Content CLAUDE.md -TotalCount 8
npm run typecheck
git add -A
git commit -m "chore: add AI rules and folder structure"</code></pre><p>Start a new chat afterwards so the tool loads the rules. In Claude Code, <code spellcheck="false" autocorrect="off" autocapitalize="off">/memory</code> lists the loaded files; in Cursor, Settings &gt; Rules should show the rule as always applied.</p><p><strong>Prompt 0.2: app shell</strong></p><p><em>Route A (the AI builds it).</em> In a fresh chat, paste Prompt 0.2 and add: "Propose a plan and the files you'll touch first." Approve it, then run <code spellcheck="false" autocorrect="off" autocapitalize="off">npm run dev</code> and open http://localhost:3000.</p><p><em>Route B (script).</em> Three parts.</p><p><em>Part 1. Add the shadcn components and libraries the shell uses.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">npx shadcn@latest add button input sheet
npm install next-themes lucide-react</code></pre><p><em>Part 2. Write the shell: navigation list, sidebar, top bar, theme toggle, and layouts.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">New-Item -ItemType Directory -Force "src\app\(app)" | Out-Null

@'
import {
  BarChart3,
  Building2,
  Handshake,
  ListChecks,
  Settings,
  Users,
  Workflow,
  type LucideIcon,
} from "lucide-react";

export type NavItem = { label: string; href: string; icon: LucideIcon };

export const navItems: NavItem[] = [
  { label: "Dashboard", href: "/dashboard", icon: BarChart3 },
  { label: "Contacts", href: "/contacts", icon: Users },
  { label: "Companies", href: "/companies", icon: Building2 },
  { label: "Deals", href: "/deals", icon: Handshake },
  { label: "Tasks", href: "/tasks", icon: ListChecks },
  { label: "Automations", href: "/automations", icon: Workflow },
  { label: "Settings", href: "/settings", icon: Settings },
];
'@ | Set-Content -Encoding utf8 src\lib\nav.ts

@'
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { cn } from "@/lib/utils";
import { navItems } from "@/lib/nav";

export function SidebarNav({ onNavigate }: { onNavigate?: () =&gt; void }) {
  const pathname = usePathname();
  return (
    &lt;nav className="flex flex-col gap-1 p-3"&gt;
      {navItems.map(({ label, href, icon: Icon }) =&gt; {
        const active = pathname === href || pathname.startsWith(`${href}/`);
        return (
          &lt;Link
            key={href}
            href={href}
            onClick={onNavigate}
            className={cn(
              "flex items-center gap-3 rounded-md px-3 py-2 text-sm font-medium transition-colors",
              active
                ? "bg-accent text-accent-foreground"
                : "text-muted-foreground hover:bg-accent/60 hover:text-foreground"
            )}
          &gt;
            &lt;Icon className="h-4 w-4" /&gt;
            {label}
          &lt;/Link&gt;
        );
      })}
    &lt;/nav&gt;
  );
}
'@ | Set-Content -Encoding utf8 src\components\sidebar-nav.tsx

@'
"use client";

import { Moon, Sun } from "lucide-react";
import { useTheme } from "next-themes";
import { Button } from "@/components/ui/button";

export function ThemeToggle() {
  const { resolvedTheme, setTheme } = useTheme();
  return (
    &lt;Button
      variant="ghost"
      size="icon"
      aria-label="Toggle theme"
      onClick={() =&gt; setTheme(resolvedTheme === "dark" ? "light" : "dark")}
    &gt;
      &lt;Sun className="h-4 w-4 dark:hidden" /&gt;
      &lt;Moon className="hidden h-4 w-4 dark:block" /&gt;
    &lt;/Button&gt;
  );
}
'@ | Set-Content -Encoding utf8 src\components\theme-toggle.tsx

@'
"use client";

import { ThemeProvider as NextThemesProvider } from "next-themes";
import type { ComponentProps } from "react";

export function ThemeProvider(props: ComponentProps&lt;typeof NextThemesProvider&gt;) {
  return &lt;NextThemesProvider {...props} /&gt;;
}
'@ | Set-Content -Encoding utf8 src\components\theme-provider.tsx

@'
"use client";

import { useState } from "react";
import { Menu, Search } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import {
  Sheet,
  SheetContent,
  SheetHeader,
  SheetTitle,
  SheetTrigger,
} from "@/components/ui/sheet";
import { SidebarNav } from "@/components/sidebar-nav";
import { ThemeToggle } from "@/components/theme-toggle";

export function Topbar() {
  const [open, setOpen] = useState(false);
  return (
    &lt;header className="flex h-14 items-center gap-3 border-b bg-background px-4"&gt;
      &lt;Sheet open={open} onOpenChange={setOpen}&gt;
        &lt;SheetTrigger asChild&gt;
          &lt;Button variant="ghost" size="icon" className="md:hidden" aria-label="Open menu"&gt;
            &lt;Menu className="h-5 w-5" /&gt;
          &lt;/Button&gt;
        &lt;/SheetTrigger&gt;
        &lt;SheetContent side="left" className="w-64 p-0"&gt;
          &lt;SheetHeader className="border-b p-4"&gt;
            &lt;SheetTitle&gt;CRM&lt;/SheetTitle&gt;
          &lt;/SheetHeader&gt;
          &lt;SidebarNav onNavigate={() =&gt; setOpen(false)} /&gt;
        &lt;/SheetContent&gt;
      &lt;/Sheet&gt;
      &lt;div className="relative max-w-md flex-1"&gt;
        &lt;Search className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" /&gt;
        &lt;Input placeholder="Search (Ctrl+K coming later)" className="pl-9" disabled /&gt;
      &lt;/div&gt;
      &lt;div className="ml-auto"&gt;
        &lt;ThemeToggle /&gt;
      &lt;/div&gt;
    &lt;/header&gt;
  );
}
'@ | Set-Content -Encoding utf8 src\components\topbar.tsx

@'
import type { ReactNode } from "react";
import { SidebarNav } from "@/components/sidebar-nav";
import { Topbar } from "@/components/topbar";

export default function AppLayout({ children }: { children: ReactNode }) {
  return (
    &lt;div className="flex min-h-screen"&gt;
      &lt;aside className="hidden w-60 shrink-0 border-r bg-muted/30 md:block"&gt;
        &lt;div className="flex h-14 items-center border-b px-4 text-lg font-semibold"&gt;CRM&lt;/div&gt;
        &lt;SidebarNav /&gt;
      &lt;/aside&gt;
      &lt;div className="flex min-w-0 flex-1 flex-col"&gt;
        &lt;Topbar /&gt;
        &lt;main className="flex-1 p-6"&gt;{children}&lt;/main&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
}
'@ | Set-Content -Encoding utf8 "src\app\(app)\layout.tsx"

@'
import type { Metadata } from "next";
import type { ReactNode } from "react";
import { ThemeProvider } from "@/components/theme-provider";
import "./globals.css";

export const metadata: Metadata = {
  title: "CRM",
  description: "Customer relationship management",
};

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    &lt;html lang="en" suppressHydrationWarning&gt;
      &lt;body className="antialiased"&gt;
        &lt;ThemeProvider attribute="class" defaultTheme="system" enableSystem&gt;
          {children}
        &lt;/ThemeProvider&gt;
      &lt;/body&gt;
    &lt;/html&gt;
  );
}
'@ | Set-Content -Encoding utf8 src\app\layout.tsx

@'
import { redirect } from "next/navigation";

export default function Home() {
  redirect("/dashboard");
}
'@ | Set-Content -Encoding utf8 src\app\page.tsx</code></pre><p><em>Part 3. Create the empty placeholder pages.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">$pages = [ordered]@{
  dashboard   = "Dashboard"
  contacts    = "Contacts"
  companies   = "Companies"
  deals       = "Deals"
  tasks       = "Tasks"
  automations = "Automations"
  settings    = "Settings"
}

foreach ($slug in $pages.Keys) {
  $dir = "src\app\(app)\$slug"
  New-Item -ItemType Directory -Force $dir | Out-Null
  $title = $pages[$slug]
  @"
export default function Page() {
  return (
    &lt;div&gt;
      &lt;h1 className="text-2xl font-semibold"&gt;$title&lt;/h1&gt;
      &lt;p className="mt-2 text-muted-foreground"&gt;Coming soon.&lt;/p&gt;
    &lt;/div&gt;
  );
}
"@ | Set-Content -Encoding utf8 "$dir\page.tsx"
}</code></pre><p><em>Step 3. Run, check, and commit.</em></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">npm run dev      # open http://localhost:3000
npm run typecheck
npm run lint
npm run build
git add -A
git commit -m "feat: app shell with sidebar, top bar and placeholder pages"</code></pre><p>In the browser, click every sidebar link, toggle dark mode, and shrink the window to confirm the sidebar turns into a menu button. If your shadcn version generates a different <code spellcheck="false" autocorrect="off" autocapitalize="off">Sheet</code> API, paste the error into your AI tool and ask it to fix only <code spellcheck="false" autocorrect="off" autocapitalize="off">topbar.tsx</code>.</p><p><strong>Verify:</strong> <code spellcheck="false" autocorrect="off" autocapitalize="off">npm run build</code> passes; every sidebar link loads a page; rules file exists and is picked up by your tool; docker run hello-world succeeds; git status shows no mass line-ending changes.</p><hr><h2>Phase 1: Database schema and security foundation</h2><p><strong>Goal:</strong> a relational model with multi-tenancy and RLS in place <em>before</em> any UI depends on it.</p><p><strong>Prompt 1.1: Schema migration</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Propose, then (after I approve) write a Supabase SQL migration for these tables. Use uuid primary keys, created_at/updated_at timestamps, and an updated_at trigger.

- workspaces (id, name, slug)
- workspace_members (workspace_id, user_id, role: owner|admin|member)
- companies (workspace_id, name, domain, industry, annual_revenue, employee_count, owner_id)
- contacts (workspace_id, company_id nullable, first_name, last_name, email, phone, title, linkedin_url, owner_id, source, lifecycle_stage)
- pipelines (workspace_id, name) and pipeline_stages (pipeline_id, name, position, default_probability, is_won, is_lost)
- deals (workspace_id, pipeline_id, stage_id, company_id, primary_contact_id, name, amount, currency, probability, expected_close_date, owner_id, position)
- activities (workspace_id, type: note|call|meeting|email|task, subject, body, due_at, completed_at, created_by, plus nullable contact_id, company_id, deal_id)
- tags and taggings (polymorphic via entity_type + entity_id)
- automation_workflows (workspace_id, name, status, definition jsonb, version) and workflow_runs (workflow_id, status, trigger_payload jsonb, started_at, finished_at, error)
- workflow_run_steps (run_id, node_id, status, input jsonb, output jsonb, error, attempt)

Rules: foreign keys with sensible ON DELETE behavior (cascade for children, set null for optional links), indexes on every foreign key and on (workspace_id, email), a unique constraint on (workspace_id, email) for contacts, and CHECK constraints on enums. Explain any tradeoff you make.</code></pre><p><strong>Prompt 1.2: Row Level Security</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Write RLS policies for every table. Enable RLS on all of them. A user can only read/write rows where workspace_id is in the set of workspaces they belong to (via workspace_members). Create a SQL helper function is_workspace_member(workspace_id uuid) marked STABLE and use it in the policies. Only owners/admins can modify workspace_members and delete workspaces. Then write a SQL test script that proves user A cannot read, insert, update, or delete user B's workspace rows.</code></pre><p><strong>Prompt 1.3: Types and seed data</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Generate TypeScript types from the Supabase schema and wire them into a typed Supabase client (server and browser variants using @supabase/ssr). Then write a seed script that creates 2 workspaces, 3 users, 30 companies, 150 contacts, one default pipeline (Prospecting, Demo, Proposal, Negotiation, Closed Won, Closed Lost), 60 deals, and 300 activities with realistic fake data.</code></pre><p><strong>Run it locally (Docker Desktop must be running):</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">npx supabase start
npx supabase db reset
npx supabase gen types typescript --local &gt; src/types/database.types.ts</code></pre><p>Use PowerShell 7 for the last command: Windows PowerShell 5.1 writes <code spellcheck="false" autocorrect="off" autocapitalize="off">&gt;</code> output as UTF-16, which breaks the generated types file.</p><p><strong>Verify:</strong> migrations apply cleanly on a fresh database; the RLS test script passes; seed data appears in the Supabase dashboard.</p><hr><h2>Phase 2: Auth and workspace onboarding</h2><p><strong>Prompt 2.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Implement Supabase Auth with email/password and Google OAuth. Add login, signup, and logout flows, middleware that protects all app routes, and an onboarding step that creates a workspace and an owner membership for a new user. Store the active workspace in a cookie and expose a getCurrentWorkspace() server helper. Add a workspace switcher in the sidebar. Validate all inputs with Zod.</code></pre><p><strong>Prompt 2.2: Invites</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add team invites: an admin enters an email and role, an invite row is created with an expiring token, and accepting the invite adds the user to workspace_members. Include role-based UI gating and matching server-side checks.</code></pre><p><strong>Verify:</strong> a second user cannot see the first user's data; unauthenticated requests are redirected; role checks are enforced on the server, not just hidden in the UI.</p><hr><h2>Phase 3: Contacts and companies (CRUD and the 360 view)</h2><p><strong>Prompt 3.1: List views</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build the Contacts list page using a shadcn data table: server-side pagination, sorting, text search, filters (owner, lifecycle stage, tag, company), column visibility toggles, and bulk select with bulk tag/delete. Put queries in src/db/queries/contacts.ts and mutations in server actions with Zod validation. Include loading skeletons and an empty state. Repeat the same pattern for Companies.</code></pre><p><strong>Prompt 3.2: Create/edit</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add create and edit flows for contacts and companies in a side sheet using react-hook-form with the shared Zod schemas. Include duplicate detection on email (warn and link to the existing record) and a company picker with inline create.</code></pre><p><strong>Prompt 3.3: The 360 view</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build the contact detail page as a three-column layout. Left: profile fields with inline editing, tags, owner, and lifecycle stage. Middle: a chronological activity timeline (notes, calls, meetings, emails, tasks) with a composer to log a note, log a call, or create a task, and filters by type. Right: associated company, open and closed deals, and upcoming tasks. Make it collapse to tabs on mobile. Build the same layout for company pages (showing all its contacts and deals) and deal pages.</code></pre><p><strong>Verify:</strong> you can create, edit, and delete records; the timeline updates after logging an activity; filters and pagination persist in the URL.</p><hr><h2>Phase 4: Pipeline board (Kanban)</h2><p><strong>Prompt 4.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build the Deals page as a Kanban board with one column per pipeline stage, using @hello-pangea/dnd. Cards show deal name, company, amount, owner avatar, and days in stage. Column headers show count and total value (weighted and unweighted). Dragging a card updates stage_id and position via a server action with optimistic UI and rollback on error. Use fractional indexing (or gaps in position values) so reordering doesn't rewrite the whole column. Add a pipeline switcher, filters (owner, close date), and a toggle between board and table views.</code></pre><p><strong>Prompt 4.2: Stage change side effects</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">When a deal's stage changes, automatically: create a system activity recording the change (from/to, who, when), update probability to the stage default unless manually overridden, and set closed_at if the stage is won or lost. Emit an event 'deal.stage_changed' (we'll consume it in the automation phase). Implement this in a single server-side function so every code path that moves a deal goes through it.</code></pre><p><strong>Verify:</strong> drag-and-drop persists after refresh; failed updates roll back visibly; two browser tabs don't corrupt ordering.</p><hr><h2>Phase 5: Command palette and global search</h2><p><strong>Prompt 5.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build a global command palette using cmdk, opened with Cmd/Ctrl+K from anywhere. Sections: Quick actions (new contact, new deal, log note, new task), Navigate (all main pages), and Search results (contacts, companies, deals). Search should be debounced, hit a single server action, and use Postgres full-text search (tsvector columns with GIN indexes) with trigram fallback for typos. Show recent items when the input is empty. Keyboard-first: arrow keys, enter, escape, and visible shortcut hints.</code></pre><p><strong>Verify:</strong> search returns results in under ~200ms on seed data; results respect workspace boundaries.</p><hr><h2>Phase 6: Tasks and notifications</h2><p><strong>Prompt 6.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build a Tasks page (My tasks, Team tasks) with due date grouping (Overdue, Today, This week, Later), quick complete, and links to the related contact/company/deal. Add in-app notifications (a notifications table plus a bell menu with unread count, using Supabase Realtime) for task assignments, due-today reminders, and @mentions in notes.</code></pre><hr><h2>Phase 7: Background jobs and email</h2><p><strong>Goal:</strong> reliable async processing. Everything in this phase and the next runs in jobs, not in request handlers.</p><p><strong>Prompt 7.1: Job infrastructure</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Set up Inngest in this Next.js app: the serve route, a typed event catalog (deal.stage_changed, contact.created, email.received, email.opened, form.submitted), local dev instructions, and one sample function with retries and idempotency keys. Document how to add a new function in docs/jobs.md.</code></pre><p><strong>Local dev on Windows:</strong> run the Inngest dev server in a second terminal. When a vendor must call your webhooks (Nylas, tracking links), expose your local app with a tunnel:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-powershell">npx inngest-cli@latest dev

winget install --id Cloudflare.cloudflared -e
cloudflared tunnel --url http://localhost:3000</code></pre><p>Paste the tunnel's <code spellcheck="false" autocorrect="off" autocapitalize="off">https://</code> address into the vendor's webhook settings. A quick tunnel gets a new address each time you restart it.</p><p><strong>Prompt 7.2: Email connection (pick one path)</strong></p><p><em>Path A, aggregator (faster):</em> use Nylas or a similar unified email API.</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Implement connecting a user's Google or Microsoft mailbox through Nylas: an OAuth connect flow, encrypted storage of grant IDs, and a webhook endpoint (signature verified) that receives new/sent message events. A background function should match each message's participants to contacts by email address, create an 'email' activity on the matching contacts/deals timelines, and ignore messages with no match. Add a disconnect button that revokes the grant and deletes stored credentials.</code></pre><p><em>Path B, direct (more control, more work):</em> Gmail API with push notifications via Pub/Sub, or Microsoft Graph subscriptions. Ask the AI for a plan first; token refresh, history sync, and subscription renewal are the hard parts.</p><p><strong>Prompt 7.3: Sending and tracking</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add an email composer on the contact page that sends through the connected mailbox, supports templates with merge fields ({{contact.first_name}}), and logs the sent email on the timeline. Add open/click tracking through a tracking-pixel and link-redirect endpoint that emits email.opened / email.clicked events. Add an unsubscribe link and a suppression list that is checked before every send.</code></pre><p><strong>Verify:</strong> a real test email in and out appears on the right timeline once (no duplicates); webhook signatures are verified; disconnecting really removes tokens.</p><hr><h2>Phase 8: LinkedIn and data enrichment</h2><p><strong>Read this first.</strong> LinkedIn does not offer a public API for messaging or full profile data to general third-party apps, and its terms restrict scraping and automated access. Treat anything below as a lower-risk, user-driven approach, and review LinkedIn's current terms and your local privacy law (GDPR/CCPA) before shipping. Also confirm any enrichment vendor is still operating and has compliant data sourcing; at least one popular provider, Proxycurl, reportedly shut down in 2025.</p><p><strong>Prompt 8.1: Enrichment</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add an 'Enrich' button on contact and company pages. Create a provider interface (EnrichmentProvider) with one implementation for Apollo's API (keys from env vars), so vendors can be swapped later. Enrichment runs in a background job, writes proposed changes to an enrichment_suggestions table, and shows a diff the user approves before fields are overwritten. Record the source and timestamp of each enriched field. Never overwrite manually edited fields without approval.</code></pre><p><strong>Prompt 8.2: Browser extension (user-initiated capture)</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build a Manifest V3 Chrome extension in /extension (separate package, TypeScript, Vite). When the user is viewing a LinkedIn profile and clicks the extension button, read only the visible profile fields (name, headline, company, location, profile URL), show a preview popup, and on confirm POST to /api/extension/leads with a per-user API token. The endpoint validates the token and payload with Zod, upserts the contact (dedupe by linkedin_url, then email), and logs the source as 'linkedin_extension'. No background scraping, no auto-navigation, no bulk capture. Add a token management page in Settings.</code></pre><p><strong>Load it in Chrome on Windows:</strong> run <code spellcheck="false" autocorrect="off" autocapitalize="off">npm run build</code> inside the <code spellcheck="false" autocorrect="off" autocapitalize="off">extension</code> folder, open <code spellcheck="false" autocorrect="off" autocapitalize="off">chrome://extensions</code>, turn on Developer mode, choose <strong>Load unpacked</strong>, and select the <code spellcheck="false" autocorrect="off" autocapitalize="off">extension\dist</code> folder. Reload the extension after every build.</p><p><strong>Verify:</strong> capture works only on explicit click; tokens can be revoked; duplicates are merged rather than created.</p><hr><h2>Phase 9: Visual automation builder</h2><p><strong>Prompt 9.1: Workflow definition</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Define the workflow JSON schema (Zod) stored in automation_workflows.definition: nodes (id, type: trigger|condition|action|delay, config) and edges (source, target, optional branch label). Triggers: deal.stage_changed, contact.created, form.submitted, email.opened. Conditions: field comparisons with AND/OR groups. Actions: send_email, update_field, create_task, add_tag, notify_user, webhook. Delay: wait N minutes/hours/days. Write validation that rejects cycles, orphan nodes, and missing config. Add unit tests.</code></pre><p><strong>Prompt 9.2: Canvas</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build the automation builder page with React Flow (@xyflow/react): a node palette, drag to add, connect handles, a side panel to configure the selected node with a form generated from its Zod config schema, validation errors shown on nodes, autosave drafts, and publish/unpublish with versioning. Include a 'test with sample data' action.</code></pre><p><strong>Prompt 9.3: Execution engine</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Implement the engine as an Inngest function that listens to all trigger events, finds published workflows in the same workspace whose trigger matches, and executes the graph: each node is a step.run (so retries are per-node), conditions choose branches, delay nodes use step.sleep, and every step writes a workflow_run_steps row with input, output, and error. Make actions idempotent, cap max steps per run to prevent infinite loops, and add per-workspace rate limits. Implement action handlers as separate modules in src/automation/actions/*, each with a Zod config schema and a pure execute(config, context) function.</code></pre><p><strong>Prompt 9.4: Run history</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add a Runs tab per workflow showing each run's status, trigger payload, and a step-by-step trace with inputs/outputs and errors, plus a retry-from-failed-step button.</code></pre><p><strong>Verify:</strong> moving a deal triggers the workflow once; a failing email action retries and then surfaces in run history; a deleted workflow stops firing.</p><hr><h2>Phase 10: Reporting dashboard</h2><p><strong>Prompt 10.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Build the Dashboard with: pipeline value by stage, deals won this quarter vs. target, win rate, average sales cycle length, activities per rep this week, and a forecast (weighted pipeline by expected close month). Use Postgres views or SQL functions for aggregations (not client-side math), shadcn charts (Recharts), date range and owner filters, and CSV export.</code></pre><hr><h2>Phase 11: Testing and security hardening</h2><p><strong>Prompt 11.1: Security review</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Act as a security reviewer. Audit the entire codebase for: server actions or route handlers missing authentication or workspace-membership checks; missing Zod validation; IDOR (using an ID from the client without verifying it belongs to the workspace); service-role key used outside server-only code; secrets in client bundles; webhook endpoints without signature verification; SQL built with string concatenation; missing rate limiting on public endpoints (login, tracking pixel, extension API); and tables without RLS. Produce a prioritized findings list with file paths and proposed fixes. Do not change code yet.</code></pre><p>Then: "Fix the critical and high findings one at a time, with a test for each."</p><p><strong>Prompt 11.2: Tests</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add Vitest unit tests for validators, the stage-change function, and automation graph validation; integration tests for server actions against a local Supabase instance (including cross-workspace access attempts that must fail); and Playwright end-to-end tests for signup → create contact → create deal → drag to Won → see activity on timeline. Run them in GitHub Actions on every PR.</code></pre><p><strong>Prompt 11.3: Operational basics</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Add audit logging for sensitive actions (role changes, deletions, exports, mailbox connect/disconnect), Sentry error tracking, structured logs, a data export and account deletion flow (for privacy compliance), and daily database backup verification notes in docs/ops.md.</code></pre><hr><h2>Phase 12: Deploy</h2><ul><li><strong>Frontend:</strong> Vercel, with separate Preview and Production environments and env vars set per environment.</li><li><strong>Database:</strong> a separate Supabase project for production; apply migrations through CI, never by hand.</li><li><strong>Jobs:</strong> connect Inngest to the production app URL and verify signing keys.</li><li><strong>Domains and email:</strong> custom domain, SPF/DKIM/DMARC for any email you send directly.</li></ul><p><strong>Prompt 12.1</strong></p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-text">Write a deployment checklist and the GitHub Actions workflow that, on merge to main, runs typecheck, lint, tests, applies Supabase migrations to production, and triggers the Vercel deploy. List every environment variable the app needs with where each one is set and whether it is secret.</code></pre><hr><h2>Suggested build order and milestones</h2>
Milestone | Phases | Result
-- | -- | --
1. Usable contact manager | 0–3 | Multi-user app with contacts, companies, timeline
2. Sales pipeline | 4–6 | Kanban deals, search, tasks
3. Communications | 7–8 | Email sync and sending, enrichment, capture
4. Automation | 9–10 | Workflow builder, reports
5. Production-ready | 11–12 | Hardened, tested, deployed

<p>If you are solo, ship milestone 1 internally before touching email or automation; most of the real-world feedback comes from there.</p><h2>Prompts for when things go wrong</h2><ul><li><strong>Stuck in a loop:</strong> "Stop. Summarize what you've tried, what failed, and your top two hypotheses for the root cause. Don't edit any files until I pick one."</li><li><strong>Scope creep from the AI:</strong> "Only change the files you listed in your plan. If you need another file, ask first."</li><li><strong>Messy code:</strong> "Refactor this feature to follow our architecture rules (queries, actions, components). Behavior must not change; run the tests before and after."</li><li><strong>Before a big change:</strong> "List every place that will be affected by this change, then wait."</li></ul><h2>Windows gotchas</h2><ul><li><strong>Use PowerShell 7 (<code spellcheck="false" autocorrect="off" autocapitalize="off">pwsh</code>), not Windows PowerShell 5.1.</strong> It handles <code spellcheck="false" autocorrect="off" autocapitalize="off">&amp;&amp;</code>, UTF-8 redirection, and most modern tooling correctly.</li><li><strong>Line endings: LF everywhere.</strong> The <code spellcheck="false" autocorrect="off" autocapitalize="off">.gitattributes</code> file and <code spellcheck="false" autocorrect="off" autocapitalize="off">core.autocrlf input</code> setting prevent CRLF from sneaking into SQL migrations and scripts, which causes confusing errors.</li><li><strong>Case sensitivity.</strong> Windows ignores letter case in file names, but Vercel's Linux build does not. An import like <code spellcheck="false" autocorrect="off" autocapitalize="off">./Contactlist</code> for <code spellcheck="false" autocorrect="off" autocapitalize="off">ContactList.tsx</code> works locally and fails in production.</li><li><strong>Keep the repo out of OneDrive.</strong> Use a short path such as <code spellcheck="false" autocorrect="off" autocapitalize="off">C:\dev\crm</code>, not Desktop or Documents, which OneDrive may sync.</li><li><strong>Environment variables.</strong> Put them in <code spellcheck="false" autocorrect="off" autocapitalize="off">.env.local</code>. To set one for a single terminal session, use <code spellcheck="false" autocorrect="off" autocapitalize="off">$env:NAME = "value"</code> instead of <code spellcheck="false" autocorrect="off" autocapitalize="off">export NAME=value</code>.</li><li><strong>Shell scripts.</strong> If the AI writes a <code spellcheck="false" autocorrect="off" autocapitalize="off">.sh</code> file or bash syntax in <code spellcheck="false" autocorrect="off" autocapitalize="off">package.json</code>, ask it to rewrite it as a Node script or use <code spellcheck="false" autocorrect="off" autocapitalize="off">cross-env</code>.</li><li><strong>A port is already in use.</strong> Find the process with <code spellcheck="false" autocorrect="off" autocapitalize="off">Get-NetTCPConnection -LocalPort 3000</code>, then stop it with <code spellcheck="false" autocorrect="off" autocapitalize="off">Stop-Process -Id &lt;pid&gt;</code>.</li><li><strong>Supabase won't start.</strong> Make sure Docker Desktop is running, WSL 2 is enabled, and virtualization is on in your BIOS/UEFI. If Docker eats too much RAM, cap it in <code spellcheck="false" autocorrect="off" autocapitalize="off">%UserProfile%\.wslconfig</code>.</li><li><strong>Claude Code needs Git for Windows.</strong> Run it from PowerShell or Git Bash in the project root, where <code spellcheck="false" autocorrect="off" autocapitalize="off">CLAUDE.md</code> lives.</li><li><strong>Fallback:</strong> if a tool keeps misbehaving natively, WSL 2 with the repo inside the Linux filesystem (<code spellcheck="false" autocorrect="off" autocapitalize="off">~/crm</code>, not <code spellcheck="false" autocorrect="off" autocapitalize="off">/mnt/c</code>) is a reliable alternative, but then follow the Linux commands instead of this guide.</li></ul><h2>Honest caveats</h2><ul><li>"Enterprise-grade" here means a solid, secure foundation, not feature parity with Salesforce or HubSpot. Expect gaps in permissions granularity, reporting depth, and data migration tools.</li><li>AI-written code needs human review at the security-sensitive seams: auth, RLS, webhooks, token storage, and anything touching email or personal data.</li><li>Library versions and vendor APIs change quickly; when a prompt produces code against an outdated API, tell the AI to check the current docs and paste the relevant section.</li></ul><!--EndFragment-->
</body>
</html>