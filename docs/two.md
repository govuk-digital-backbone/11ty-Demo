---
layout: sub-navigation
title: two
sectionKey: foo
eleventyNavigation:
  parent: foo
  key: page 2
related:
  sections:
    - title: Other example layouts
      items:
        - text: Collection
          href: /collection
        - text: Page
          href: /page
        - text: Post
          href: /post
        - text: Product page
          href: /
eleventyComputed:
  aside:
    title: Example layout
    content: |
      This is an example page using the `sub-navigation` layout. You can [view the source used to create this page on GitHub]({{ viewSource }}).

---

hello world