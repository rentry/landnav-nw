---
# Your home page. Each item under `sections:` is one section, in order.
# Copy more from /blocks/, delete what you don't need, or add `hidden: true` to switch one off.
layout: home
title: LANDNAV NW
description: A land navigation training program designed to empower people to rediscover the joy and freedom of self-reliant wayfinding.
sections:
  - type: hero
    variant: portrait
    badge: Land Navigation Instructor
    heading: |
      Find your way home
      with LANDNAV NW.
    text: I help individuals and groups rediscover the freedom and independence of self-reliant wilderness navigation.
    action:
      label: Let's explore
      url: /contact/
    stats:
      - value: "18"
        label: Years map & compass instructor
      - value: "4"
        label: Years search & rescue volunteer
    image:
      src: /assets/img/hero/profile
      widths: [380, 560, 754]
      width: 754
      height: 764
      alt: A man stands looking up with a compass in hand
    chips:
      - image: /assets/img/hero/hand-map.svg
        at: left
        size: m
      - image: /assets/img/hero/hand-gps.svg
        at: top
        size: s
      - image: /assets/img/hero/hand-compass.svg
        at: right
        size: l
  - type: services
    variant: intro
    tone: band
    eyebrow: Your instructor
    heading: "I&#39;m Ryan."
    lead: I served as a land navigation instructor on a search and rescue team. Now I'm offering my training to you.
    text: |
      Technology has taken over so much our lives, we're more likely to <em>be</em> tracked than follow a track of our own. I want to help people change that by reconnecting with our shared, ancestral ability to navigate independently with a few simple tools. Bringing my experience as a search and rescue instructor, I'll show you how to find your way when your screen goes dark. Although my approach emphasizes the use of analog tools, I have nearly 20 years of experience teaching GPS navigation to a variety of age groups, and I hold a graduate certificate in Geographic Information Science from Oregon State University. I can help you take advantage of GPS without becoming dependent on it.
    certifications:
      - label: OSSA SAR
        name: Oregon State Sheriffs' Association Search and Rescue (Type 2)
      - label: WFR
        name: Wilderness First Responder 
      - label: FEMA ICS
        name: FEMA Incident Command System (ICS 100, 200, 700)
      - label: GIS
        name: Graduate Certificate – Geographic Information Science
    items:
      - title: Map
        text: The foundational tool of land nav. I'll show you how to read different types of maps, understand datums, coordinate systems, and topography, determine your position, interpret legends and scales, and more.
        icon: /assets/img/hero/map.svg
        count:
        highlight: false
      - title: Compass
        text: The simple, powerful, indispensable navigation tool. The compass harnesses the Earth's magnetic field to help us find our way. Used  with a map — and your own skill — you can find your way almost anywhere. I'll show you how.
        icon: /assets/img/hero/compass.svg
        count:
      - title: GPS
        text: While my program emphasizes map and compass navigation, I can show you how to get the most out of your GPS device or app, while learning to be less dependent on its precious battery life.
        icon: /assets/img/hero/gps.svg
        count:
  - type: logos
    variant: grid
    tone: band
    heading: Clients I have worked with
    hidden: true
    hide_heading: true
    items:
      - { name: Northwind Labs, image: /assets/img/clients/northwind.svg, width: 133, height: 48 }
      - { name: Kiko, image: /assets/img/clients/kiko.svg, width: 100, height: 44 }
      - { name: Atlas Travel, image: /assets/img/clients/atlas.svg, width: 120, height: 48 }
      - { name: "Quill & Co", image: /assets/img/clients/quill.svg, width: 104, height: 48 }
      - { name: Orbit, image: /assets/img/clients/orbit.svg, width: 121, height: 48 }
      - { name: Pinecone Coffee, image: /assets/img/clients/pinecone.svg, width: 123, height: 48 }
      - { name: Halo Studio, image: /assets/img/clients/halo.svg, width: 95, height: 48 }
  - type: events
    variant: grid
    tone: default
    heading: Events
    note: Upcoming and recent training events, workshops, and more
    limit: 3
    link:
      label: All events
      url: /events/
    footnote: '\* Some private events or partnerships may not be shown here. For more information about private events,  [contact me](/contact/).'
  - type: testimonials
    variant: tabs
    tone: band
    hidden: true
    heading: Testimonials
    note: What clients say about me
    items:
      - quote: Ryan was a real pleasure to work with and we look forward to working with him again. He's definitely the kind of instructor you can trust with a project from start to finish.
        name: Partner 1
        role: Land Nav 101
        company: Company 1
        company_url: https://wiser.example
        rating: 5
        avatar: { src: /assets/img/people/benjamin-73.webp, width: 73, height: 73 }
      - quote: He took a rough brief and turned it into a clear, fast site that our team can edit without calling anyone. Every deadline was met, and every question got a straight answer.
        name: Parner 2
        role: Land Nav 101
        company: Company 2
        company_url: https://pensalab.example
        rating: 5
        avatar: { src: /assets/img/people/rasid-73.webp, width: 73, height: 73 }
      - quote: Ryan cares about the small details most people skip. He has incredible attention to detail and is comprehensive in his approach and instruction.
        name: Partner 3
        role: Land Nav 101
        company: Company 3
        company_url: https://logancee.example
        rating: 5
        avatar: { src: /assets/img/people/logan-73.webp, width: 73, height: 73 }
  - type: awards
    variant: list
    hidden: true
    heading: Awards
    note: How to make my projects become valuable
    years:
      - year: "2017"
        items:
          - org: Awwwards
            award: Site of the Year
            project: Lewis
          - org: CSS Design Awards
            award: Honorable Mention
            project: Bauhaus
            url: https://bauhaus.example
          - org: Product Hunt Maker
            award: Gold in Digital Craft
            project: Biforde
      - year: "2016"
        items:
          - org: FWA
            award: Corporate Social Responsibility
            project: Arquito
          - org: Semplice
            award: Best Showcase
            project: Focus
  - type: notes
    hidden: true
    variant: list
    tone: secondary
    heading: Field notes
    note: Latest from the trail
    limit: 3
    link:
      label: All notes
      url: /notes/          
---
