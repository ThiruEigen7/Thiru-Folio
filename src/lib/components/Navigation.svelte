<!-- src/routes/about/+page.svelte -->
<script>
    import { onMount } from 'svelte';
    let visible = false;
    onMount(() => { visible = true; });
  </script>
  
  <div class="container mx-auto px-6 py-20 min-h-[60vh]">
    <div class="max-w-4xl mx-auto {visible ? 'animate-fadeIn' : 'opacity-0'}">
      <h1 class="text-4xl font-bold mb-8 text-center text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">
        About Me
      </h1>
      <p class="text-gray-400 text-center">This page is under construction. Content coming soon!</p>
    </div>
  </div>
  
  <!-- src/routes/work/+page.svelte -->
  <script>
    import { onMount } from 'svelte';
    let visible = false;
    onMount(() => { visible = true; });
  </script>
  
  <div class="container mx-auto px-6 py-20 min-h-[60vh]">
    <div class="max-w-4xl mx-auto {visible ? 'animate-fadeIn' : 'opacity-0'}">
      <h1 class="text-4xl font-bold mb-8 text-center text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">
        My Work
      </h1>
      <p class="text-gray-400 text-center">Portfolio projects showcase coming soon!</p>
    </div>
  </div>
  
  <!-- src/routes/projects/+page.svelte -->
  <script>
    import { onMount } from 'svelte';
    let visible = false;
    onMount(() => { visible = true; });
  </script>
  
  <div class="container mx-auto px-6 py-20 min-h-[60vh]">
    <div class="max-w-4xl mx-auto {visible ?