---
title: "Welcome to Idan Tankel's Academic Portfolio"
summary: "Researcher and Data Scientist - Academic Portfolio"
aliases:
  - /about/
  - /about.html
type: landing
sections:
  - block: resume-biography-3
    content:
      username: idan
      text: ""
      headings:
        about: About Me
        education: Education
        interests: Research interests
    design:
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: markdown
    content:
      title: About Me
      text: |-
        First of all, welcome!

        I am an AI researcher at GE Research, based in Tel Aviv, working on computer vision and deep learning. My research interests include MLLMs and multimodal learning, explainable object and action classification, and part-attribute recognition, as well as applications of LLMs and VLMs to medical imaging and other industries.

        You can find my published scientific work under [Publications](/publications/).

        For me, being a scientist is about thinking. I research, examine data, think, and draw reasoned conclusions as a way of life.
  - block: markdown
    content:
      title: About You
      text: |-
        If you made it up trhough here, you probably like one of these too.

        💻 AI Research

        🎹 Piano

        🎓 Math

        🔭 Physics

        🏃 Trail running

        🧗‍♂️ Rock climbing

        🥾 Hiking

        🌻 Or maybe other things
  - block: collection
    id: papers
    content:
      title: Publications
      filters:
        folders:
          - publications
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: Talks and presentations
      filters:
        folders:
          - events
    design:
      view: card
  - block: collection
    content:
      title: Teaching
      filters:
        folders:
          - courses
    design:
      view: card
---
