<!-- src/lib/components/Contact.svelte -->
<script>
  let formData = {
    name: '',
    email: '',
    message: ''
  };

  let isSubmitting = false;
  let submitStatus = null;

  async function handleSubmit(event) {
    event.preventDefault();
    isSubmitting = true;
    submitStatus = null;

    try {
      // Using Formspree (you need to sign up and get your form ID)
      const response = await fetch('https://formspree.io/f/xkgvrjaq', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          name: formData.name,
          email: formData.email,
          message: formData.message
        })
      });

      if (response.ok) {
        formData = { name: '', email: '', message: '' };
        submitStatus = 'success';
      } else {
        submitStatus = 'error';
      }
    } catch (error) {
      submitStatus = 'error';
    } finally {
      isSubmitting = false;
    }
  }
</script>

<section class="bg-black text-white px-4 py-8">
  <div class="max-w-2xl mx-auto">
    <h2 class="text-2xl font-bold mb-8">Contact Me</h2>
    
    <!-- Contact Form -->
    <div class="relative rounded-lg border border-gray-700 overflow-hidden">
      <!-- Background -->
      <div class="absolute inset-0 bg-gradient-to-br from-gray-900 to-gray-800"></div>
      <div class="absolute inset-0 bg-black/40"></div>
      
      <!-- Browser UI overlay -->
      <div class="absolute top-4 left-4 right-4 h-8 bg-gray-800/90 rounded-t-lg flex items-center px-3 z-20">
        <div class="flex gap-1.5">
          <div class="w-3 h-3 bg-gray-400 rounded-full"></div>
          <div class="w-3 h-3 bg-gray-500 rounded-full"></div>
          <div class="w-3 h-3 bg-gray-600 rounded-full"></div>
        </div>
      </div>
      
      <!-- Form content -->
      <div class="relative z-10 p-6 pt-10">
        <h3 class="text-2xl font-bold text-white mb-6">Send me a message</h3>
        
        <form on:submit={handleSubmit} class="space-y-4">
          <!-- Name Field -->
          <div>
            <label for="name" class="block text-sm font-medium text-gray-200 mb-2">
              Name
            </label>
            <input
              type="text"
              id="name"
              bind:value={formData.name}
              required
              class="w-full px-4 py-3 bg-gray-800/80 border border-gray-600/50 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:border-gray-500 transition-colors"
              placeholder="Your name"
            />
          </div>
          
          <!-- Email Field -->
          <div>
            <label for="email" class="block text-sm font-medium text-gray-200 mb-2">
              Email
            </label>
            <input
              type="email"
              id="email"
              bind:value={formData.email}
              required
              class="w-full px-4 py-3 bg-gray-800/80 border border-gray-600/50 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:border-gray-500 transition-colors"
              placeholder="your.email@example.com"
            />
          </div>
          
          <!-- Message Field -->
          <div>
            <label for="message" class="block text-sm font-medium text-gray-200 mb-2">
              Message
            </label>
            <textarea
              id="message"
              bind:value={formData.message}
              required
              rows="4"
              class="w-full px-4 py-3 bg-gray-800/80 border border-gray-600/50 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:border-gray-500 transition-colors resize-none"
              placeholder="Your message..."
            ></textarea>
          </div>
          
          <!-- Submit Button -->
          <button
            type="submit"
            disabled={isSubmitting}
            class="w-full px-6 py-3 bg-white text-black font-medium rounded-lg hover:bg-gray-200 disabled:bg-gray-600 disabled:text-gray-400 transition-all duration-300 flex items-center justify-center gap-2"
          >
            {#if isSubmitting}
              <svg class="w-4 h-4 animate-spin" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              Sending...
            {:else}
              Send Message
            {/if}
          </button>
          
          <!-- Status Messages -->
          {#if submitStatus === 'success'}
            <div class="p-3 bg-gray-800/80 border border-gray-600/50 rounded-lg">
              <p class="text-gray-200 text-sm">✓ Message sent successfully!</p>
            </div>
          {:else if submitStatus === 'error'}
            <div class="p-3 bg-gray-800/80 border border-gray-600/50 rounded-lg">
              <p class="text-gray-200 text-sm">✗ Failed to send message. Please try again.</p>
            </div>
          {/if}
        </form>
      </div>
    </div>
  </div>
</section>