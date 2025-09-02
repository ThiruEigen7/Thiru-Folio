<!-- src/lib/components/Experience.svelte -->
<script>
  const experiences = [
    {
      company: 'Galone',
      position: 'SDE',
      date: 'March - August 2025',
      description: 'Cross platform development for web and mobile applications. Built scalable solutions with modern frameworks and technologies.'
    },
    {
      company: 'Malcom',
      position: 'Machine Learning Intern',
      date: '2024',
      description: 'Worked on machine learning models and data analysis projects. Gained experience in AI/ML implementation and data processing.'
    }
  ];
</script>

<section class="bg-black text-white px-4 py-8">
  <div class="max-w-2xl mx-auto">
    <h2 class="text-2xl font-bold mb-8">Experience</h2>
    
    <div class="relative">
      <!-- Vertical line -->
      <div class="absolute left-1.5 top-0 bottom-0 w-px bg-gray-700"></div>
      
      <div class="space-y-6">
        {#each experiences as exp}
          <div class="relative pl-6">
            <!-- Timeline dot -->
            <div class="absolute -left-1.5 top-1 w-3 h-3 bg-white rounded-full border-2 border-gray-700"></div>
            
            <!-- Content -->
            <div class="bg-gray-900 border border-gray-700 hover:border-gray-600 transition-all duration-300 rounded-lg p-6">
              <!-- Header -->
              <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-3">
                <h3 class="text-lg font-bold text-white">{exp.company}</h3>
                <span class="text-gray-400 text-sm">{exp.date}</span>
              </div>
              
              <!-- Position -->
              <p class="text-gray-300 font-medium text-sm mb-3">{exp.position}</p>
              
              <!-- Description -->
              <p class="text-gray-400 text-sm leading-relaxed">
                {exp.description}
              </p>
            </div>
          </div>
        {/each}
      </div>
    </div>
  </div>
</section>