<!-- src/routes/+page.svelte -->
<script>
    import { onMount } from 'svelte';
    import Hero from '$lib/components/Hero.svelte';
    import About from '$lib/components/About.svelte';
    import Skills from '$lib/components/Skills.svelte';
    import Experience from '$lib/components/Experience.svelte';
    import Projects from '$lib/components/Projects.svelte';
    import Contacts from '$lib/components/Contact.svelte';
    import PersonalProjects from '$lib/components/PersonalProjects.svelte';
  </script>
  
  <svelte:head>
    <title>ThiruFolio</title>
    <meta name="description" content="Full-Stack Developer Portfolio" />
  </svelte:head>
  
  <div class="container mx-auto px-6">
    <Hero />
    <About />
    <Skills />
    <Experience />
    <Projects />
    <PersonalProjects/>
    <Contacts />
  </div>