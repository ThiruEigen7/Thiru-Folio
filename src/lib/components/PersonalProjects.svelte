<!-- src/lib/components/PersonalProjects.svelte -->
<script>
  // Import your project images here

  const personalProjects = [
    {
      title: 'Socially - Social Media App',
      description: 'Full-stack social media application with features like user authentication, post creation, commenting, and real-time updates.',
      tech: ['Next.js', 'Postgre', 'Prisma', 'Clerk','Typescript'],
      github: 'https://github.com/ThiruEigen7/Socially---Social-Media-Platform',
      image: '/assets/Dataplexer.png'
    },
    {
      title: 'Data Analysis and Data Viz Agents',
      description: 'AI-powered agents for data analysis and visualization, enabling users to gain insights from datasets through natural language queries.',
      tech: ['Python', 'Langchain', 'Chartjs','Gemini'],
      github: 'https://github.com/ThiruEigen7/Document-Data-Analysis-and-Data-Visualization',
      image: '/assets/Dataplexer.png'
    },
    {
      title: 'AdNovaAI - Detect Ads Scam on Social Media',
      description: 'Machine learning model to identify and flag potentially fraudulent advertisements on social media platforms, enhancing user safety and trust.',
      tech: ['Python', 'SVM', 'Pandas','Scikit-learn'],
      github: 'https://github.com/ThiruEigen7/AdNova-AI---Detect-Advertisement-Scams-on-Social-Media',
      image: '/assets/Dataplexer.png'
    }
  ];
</script>

<section class="bg-black text-white px-4 py-8">
  <div class="max-w-2xl mx-auto">
    <h2 class="text-2xl font-bold mb-8">Personal Projects</h2>
    
    <div class="space-y-6">
      {#each personalProjects as project}
        <a 
          href={project.github}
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
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                  </svg>
                  <span>View on GitHub</span>
                </div>
              </div>
            </div>
          </div>
        </a>
      {/each}
    </div>
  </div>
</section>