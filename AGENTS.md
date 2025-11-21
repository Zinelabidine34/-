# AGENTS.md

## Repository Overview

This repository is a **GitHub Pages Skills Tutorial** that provides an interactive learning experience for creating and managing GitHub Pages sites. The project uses automated GitHub Actions workflows to guide users through a step-by-step learning path.

## Recent Changes & Updates

### December 17, 2024 - Initial Repository Setup
**Commit:** `b05c557` - Update to 1 in STEP and README.md  
**Author:** github-actions[bot]

This commit established the complete tutorial infrastructure:

#### Core Files Added
- **README.md** - Main course interface showing current step (Step 1: Enable GitHub Pages)
- **LICENSE** - MIT License for open-source distribution
- **.gitignore** - Standard ignore patterns for Jekyll sites

#### Tutorial Infrastructure
- **.github/steps/-step.txt** - Step tracker (currently at step 1)
- **.github/steps/0-welcome.md** - Welcome message
- **.github/steps/1-enable-github-pages.md** - Instructions for enabling GitHub Pages
- **.github/steps/2-configure-your-site.md** - Site configuration guide
- **.github/steps/3-customize-your-homepage.md** - Homepage customization
- **.github/steps/4-create-a-blog-post.md** - Blog post creation tutorial
- **.github/steps/5-merge-your-pull-request.md** - PR merge instructions
- **.github/steps/X-finish.md** - Course completion message

#### GitHub Actions Workflows
Six automated workflows orchestrate the learning experience:

1. **0-welcome.yml** - Triggers on repository creation
   - Creates `my-pages` branch
   - Generates initial `_config.yml` and `index.md` files
   - Creates pull request
   - Updates from step 0 to step 1

2. **1-enable-github-pages.yml** - Validates GitHub Pages activation
   - Checks for successful Pages deployment
   - Updates to step 2 when complete

3. **2-configure-your-site.yml** - Monitors site configuration
   - Verifies `_config.yml` modifications
   - Advances to step 3

4. **3-customize-your-homepage.yml** - Tracks homepage changes
   - Validates `index.md` updates
   - Progresses to step 4

5. **4-create-a-blog-post.yml** - Monitors blog post creation
   - Checks for new post in `_posts/` directory
   - Moves to step 5

6. **5-merge-your-pull-request.yml** - Finalizes the course
   - Detects PR merge to main branch
   - Updates to completion step

#### Dependency Management
- **.github/dependabot.yml** - Automated dependency updates for GitHub Actions

## Repository Structure

```
.
├── .github/
│   ├── dependabot.yml              # Dependabot configuration
│   ├── steps/                      # Step-by-step instructions
│   │   ├── -step.txt               # Current step tracker
│   │   ├── 0-welcome.md
│   │   ├── 1-enable-github-pages.md
│   │   ├── 2-configure-your-site.md
│   │   ├── 3-customize-your-homepage.md
│   │   ├── 4-create-a-blog-post.md
│   │   ├── 5-merge-your-pull-request.md
│   │   └── X-finish.md
│   └── workflows/                  # GitHub Actions workflows
│       ├── 0-welcome.yml
│       ├── 1-enable-github-pages.yml
│       ├── 2-configure-your-site.yml
│       ├── 3-customize-your-homepage.yml
│       ├── 4-create-a-blog-post.yml
│       └── 5-merge-your-pull-request.yml
├── .gitignore                      # Git ignore patterns
├── LICENSE                         # MIT License
├── README.md                       # Main course interface
└── AGENTS.md                       # This file

```

## Learning Path

The tutorial follows this progression:

1. **Step 0: Welcome** - Repository initialization
2. **Step 1: Enable GitHub Pages** - Activate Pages in repository settings (Current)
3. **Step 2: Configure Your Site** - Edit `_config.yml`
4. **Step 3: Customize Your Homepage** - Modify `index.md`
5. **Step 4: Create a Blog Post** - Add content to `_posts/`
6. **Step 5: Merge Your Pull Request** - Complete the tutorial

## Automation Architecture

### Workflow Patterns
All workflows follow a consistent pattern:
- **Trigger:** Push to specific branches or workflow_dispatch
- **Permissions:** Contents write, pull-requests write
- **Step Validation:** Check current step before executing
- **Auto-Progression:** Update step file and README on completion

### Skills Action Integration
The tutorial uses `skills/action-update-step@v2` for automated progression, which:
- Updates `.github/steps/-step.txt`
- Modifies README.md to display next step
- Manages branch references in instructions

## Technical Details

### Technologies Used
- **GitHub Pages** - Static site hosting
- **Jekyll** - Static site generator (implied)
- **GitHub Actions** - Workflow automation
- **Dependabot** - Automated dependency updates

### Branch Strategy
- `main` - Primary branch with tutorial instructions
- `my-pages` - Working branch for learner changes (created by automation)

## Future Enhancements

Potential areas for expansion:
- Custom Jekyll theme integration
- Advanced blog features (categories, tags)
- Multi-language support
- Additional steps for custom domains
- RSS feed configuration

## Maintenance Notes

- Workflows are configured to run on push to main and via manual dispatch
- Step progression is automated based on user actions
- The `-step.txt` file serves as the single source of truth for tutorial state
- All commits by automation use `github-actions[bot]` identity

---

**Last Updated:** 2025-11-21  
**Repository:** https://github.com/Zinelabidine34/-  
**Tutorial Status:** Step 1 (Enable GitHub Pages)
