# Project Structure

```
/
├── _config.yml          # Site config: title, nav links, theme, analytics, footer
├── index.md             # Homepage (layout: default)
├── about.md             # About page (layout: default)
├── blogs.md             # Blog listing page — iterates site.posts
├── courses.md           # /courses/ overview — iterates site.courses sorted by `order`
│
├── _courses/            # One file per course, each its own page at /courses/<file-name>/
├── _data/
│   └── course_info.yml  # Batch format + FAQ shown on every course page
├── _includes/
│   ├── course-meta.html    # "Level · duration · sessions · schedule · price" line
│   └── whatsapp-link.html  # Builds the prefilled wa.me booking link
│
├── _posts/              # Blog posts — filename format: YYYY-MM-DD-slug.md
├── _layouts/
│   ├── default.html     # Base page layout
│   ├── course.html      # Course page layout (default for _courses/)
│   └── post.html        # Blog post layout
│
├── _sass/               # SCSS partials
│   ├── vars.scss        # Color and width variables
│   ├── _style.scss      # Main styles (imports vars, rouge-github)
│   ├── typography.scss
│   ├── tables.scss
│   └── rouge-github.scss
│
├── css/
│   └── main.scss        # SCSS entry point (Jekyll processes this)
│
├── imgs/                # Images organized by YYYYMM subdirectory
├── flockr/              # App-specific pages (privacy policy, T&C)
└── shahid_raza_resume.pdf
```

## Conventions

### Blog Posts
- Filename: `YYYY-MM-DD-kebab-case-title.md` inside `_posts/`
- Required front matter:
  ```yaml
  ---
  layout: post
  author: Shahid Raza
  title: Post Title Here
  tags: Tag1 Tag2 Tag3
  ---
  ```
- Use `<!--more-->` after the opening paragraph to define the excerpt shown on the blog listing
- Optional: `math: true` for posts using MathJax (LaTeX math rendering)

### Homepage
- "Recent Blog" shows the newest post automatically (`site.posts limit:1`), so publishing a post updates it
- "Live Courses" lists every course in `_courses/`, sorted by `order`, each linking to its page

### Courses
- Each `_courses/<slug>.md` holds everything in front matter: title, tagline, level, duration, sessions, schedule, price, next_batch, status (open | upcoming), for_you, prerequisites, outcomes, project, syllabus (weeks with title + topics), blog_posts (post slugs, i.e. the filename without the date)
- Add a course by copying a file and changing `order`; it appears on the homepage, /courses/ and gets its own page

### Pages
- Root-level `.md` files with `layout: default` front matter
- Navigation links are configured in `_config.yml` under `nav:`

### Images
- Store in `imgs/YYYYMM/` subdirectory matching the post date
- Reference with relative paths in markdown

### Styling
- Customize accent color in `_sass/vars.scss` (`$accent`)
- Max content width is `700px` (`$max-width` in vars.scss)
- Responsive breakpoints: 800px, 650px, 500px
