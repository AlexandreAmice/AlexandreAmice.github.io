---
title:
date: 2022-10-24
type: landing

sections:
  - block: resume-biography
    id: about
    content:
      username: me
      button:
        text: Download CV
        url: /uploads/Amice_CV.pdf
    design:
      avatar:
        size: small
        shape: circle
      spacing:
        padding: ["0", "0", "0", "0"]

  - block: resume-experience
    id: experience
    content:
      username: me
    design:
      is_education_first: false
      spacing:
        padding: ["1rem", "0", "3rem", "0"]

  - block: portfolio
    id: projects
    content:
      title: Selected work
      filters:
        folders:
          - project
      # Use homepage_order to feature projects independently of the archive.
      sort_by: homepage_order
      sort_ascending: true
      count: 3
    design:
      columns: 3
      spacing:
        padding: ["0", "0", "0", "0"]
---
