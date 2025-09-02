<!-- src/routes/+layout.svelte -->
<script>
  import '../app.css';
  import { page } from '$app/stores';
  
  const navItems = [
    { label: 'About', href: '/about' },
    { label: 'My Work', href: '/my_work' },
    { label: 'Projects', href: '/projects' },
    { label: 'Posts', href: '/posts' },
    { label: 'Resume', href: '/resume' },
    { label: 'Contact Me', href: '/contact' }
  ];
</script>

<div class="min-h-screen bg-black">
  <nav class="fixed top-0 w-full z-50 bg-black/90 backdrop-blur-sm">
    <div class="max-w-7xl mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <!-- Changed from gradient to white -->
        <a href="/" class="text-xl font-bold text-white hover:text-gray-300 transition-colors">
          Thirupathi
        </a>
        
        <!-- Centered navigation -->
        <div class="flex-1 flex justify-center">
          <div class="hidden md:flex space-x-8">
            {#each navItems as item}
              <a 
                href={item.href}
                class="text-sm text-gray-300 hover:text-white transition-colors {$page.url.pathname === item.href ? 'text-white' : ''}"
              >
                {item.label}
              </a>
            {/each}
          </div>
        </div>
        
        <!-- Empty div to balance the layout -->
        <div class="w-[100px]"></div>
      </div>
    </div>
  </nav>

  <main>
    <slot />
  </main>
</div>