<script>
    const skillRows = [
      // Languages & Core
      [
        { name: 'JavaScript', icon: 'JS' },
        { name: 'TypeScript', icon: 'TS' },
        { name: 'Python', icon: 'PY' },
        { name: 'Golang', icon: 'GO' },
        { name: 'SQL', icon: 'SQL' },
        { name: 'C++', icon: 'C++' },
        { name: 'React', icon: '⚛️' },
        { name: 'Next.js', icon: '▲' },
        { name: 'SvelteKit', icon: 'SK' },
        { name: 'React Native', icon: 'RN' }
      ],
      // Backend & DBs
      [
        { name: 'FastAPI', icon: '⚡' },
        { name: 'Flask', icon: 'FL' },
        { name: 'Node.js', icon: 'NJ' },
        { name: 'Express', icon: 'EX' },
        { name: 'MongoDB', icon: 'MG' },
        { name: 'PostgreSQL', icon: 'PG' },
        { name: 'PowerBI', icon: 'PB' }
      ],
      // AI & ML
      [
        { name: 'PyTorch', icon: 'PT' },
        { name: 'Deep Learning', icon: 'DL' },
        { name: 'Agents', icon: 'AG' },
        { name: 'MCP', icon: 'MC' },
        { name: 'TensorFlow', icon: 'TF' }
      ]
    ];
  </script>
  
  <section class="flex items-center justify-center bg-black text-white px-4 mt-4">
    <div class="w-full max-w-[600px] mx-auto py-4">
      <div class="py-6">
        <h2 class="text-xl font-bold mb-6 text-white text-center">What I work with</h2>
        
        <div class="space-y-1">
          {#each skillRows as row, i}
            <div class="relative overflow-hidden rounded-lg">
              <div class="flex gap-3 py-2 px-3 animate-scroll-{i} hover:pause">
                {#each [...row, ...row] as skill}
                  <div class="flex-none px-2 py-1 bg-gray-800 rounded-md flex items-center gap-1">
                    <span class="font-mono text-xs text-gray-400">{skill.icon}</span>
                    <span class="text-sm text-gray-300 whitespace-nowrap">{skill.name}</span>
                  </div>
                {/each}
              </div>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </section>
  
  <style>
    @keyframes scroll-0 {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }
    
    @keyframes scroll-1 {
      from { transform: translateX(-25%); }
      to { transform: translateX(-75%); }
    }
    
    @keyframes scroll-2 {
      from { transform: translateX(-50%); }
      to { transform: translateX(0); }
    }
  
    .animate-scroll-0 {
      animation: scroll-0 30s linear infinite;
    }
    
    .animate-scroll-1 {
      animation: scroll-1 35s linear infinite;
    }
    
    .animate-scroll-2 {
      animation: scroll-2 40s linear infinite;
    }
  
    .hover\:pause:hover {
      animation-play-state: paused;
    }
  </style>