<!-- src/lib/components/Projects.svelte -->
<script>  
  const projects = [
    {
      title: 'Dataplexer',
      description: 'Everything you need for data analysis. From data ingestion to visualization, DataPlexer provides a complete platform for your analytical needs.',
      tech: ['Remix', 'TypeScript', 'Kotlin', 'SQLite'],
      link: 'https://dataplexer.galone.org/',
      image: '/assets/Dataplexer.png'
    },
    {
      title: 'Tapzx',
      description: 'Profile sharing application via NFC',
      tech: ['React Native', 'JavaScript', 'TypeScript'],
      link: 'https://github.com/ThiruEigen7',
      image: '/assets/Tapzx.png'
    }
  ];
</script>

<section class="bg-black text-white px-4 py-8">
  <div class="max-w-2xl mx-auto">
    <h2 class="text-2xl font-bold mb-8">My work</h2>
    
    <div class="space-y-6">
      {#each projects as project}
        <a 
          href={project.link}
          target="_blank"
          class="block group cursor-pointer"
        >
          <div class="relative rounded-lg border border-gray-700 hover:border-gray-600 transition-all duration-300 overflow-hidden group">
            <!-- Background Image -->
            <img 
              src={project.image} 
              alt="{project.title} screenshot"
              class="absolute inset-0 w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-300"
            />
            
            <!-- Dark overlay for text readability -->
            <div class="absolute inset-0 bg-black/70 group-hover:bg-black/60 transition-all duration-300"></div>
            
            <!-- Browser UI overlay -->
            <div class="absolute top-4 left-4 right-4 h-8 bg-gray-800/90 rounded-t-lg flex items-center px-3 z-20">
              <div class="flex gap-1.5">
                <div class="w-3 h-3 bg-gray-400 rounded-full"></div>
                <div class="w-3 h-3 bg-gray-500 rounded-full"></div>
                <div class="w-3 h-3 bg-gray-600 rounded-full"></div>
              </div>
              
            </div>
            
            <!-- All content overlaid on image -->
            <div class="relative z-10 p-6 min-h-[400px] flex flex-col justify-between">
              <!-- Top section with title -->
              <div class="pt-12">
                <h3 class="text-3xl font-bold text-white mb-4 group-hover:text-gray-200 transition-colors">
                  {project.title}
                </h3>
                
                <!-- Tech Stack -->
                <div class="flex flex-wrap gap-2 mb-4">
                  {#each project.tech as tech}
                    <div class="flex items-center gap-1 px-3 py-1 bg-gray-800/80 rounded-full border border-gray-600/50">
                      <div class="w-2 h-2 bg-white rounded-full"></div>
                      <span class="text-xs text-gray-200">{tech}</span>
                    </div>
                  {/each}
                </div>
              </div>
              
              <!-- Bottom section with description and link -->
              <div>
                <p class="text-gray-200 text-sm leading-relaxed mb-4">
                  {project.description}
                </p>
                
                <div class="flex items-center gap-2 text-white text-sm group-hover:text-gray-200 transition-colors">
                  <span>Learn more</span>
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                  </svg>
                </div>
              </div>
            </div>
          </div>
        </a>
      {/each}
    </div>
  </div>
</section>