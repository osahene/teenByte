<template>
  <div v-cloak>
    <!-- Grain overlay -->
    <div class="grain"></div>

    <!-- NAVBAR -->
    <nav class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
      :class="scrolled ? 'bg-ink/95 backdrop-blur-xl border-b border-white/5 py-3' : 'py-5'">
      <div class="max-w-7xl mx-auto px-5 flex items-center justify-between">
        <a href="#home" class="flex items-center gap-3 group">
          <div
            class="w-10 h-10 rounded-xl bg-volt flex items-center justify-center font-syne font-black text-ink text-lg group-hover:scale-110 transition-transform">
            TB
          </div>
          <div>
            <div class="font-syne font-bold text-mist leading-tight text-sm">TeenByte</div>
            <div class="font-mono text-volt text-xs leading-tight">Tech Lab</div>
          </div>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="item in navItems" :key="item.id" :href="'#' + item.id"
            class="nav-link font-dm text-sm text-mist/70 hover:text-mist transition-colors">
            {{ item.label }}
          </a>
        </div>

        <!-- Theme toggle desktop -->
        <button @click="toggleTheme"
          class="w-8 h-8 rounded-full flex items-center justify-center text-ink bg-mist/10 hover:bg-mist/20 transition-colors">
          <svg v-if="theme === 'dark'" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <svg v-else class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>

        <div class="hidden lg:flex items-center gap-3">
          <a href="#contact" class="btn-volt px-5 py-2.5 rounded-lg text-sm">Get Started</a>
        </div>

        <!-- Mobile hamburger -->
        <button @click="menuOpen = !menuOpen"
          class="lg:hidden w-10 h-10 flex flex-col justify-center gap-1.5 items-center">
          <span class="block w-6 h-0.5 bg-mist transition-all duration-300"
            :class="menuOpen ? 'rotate-45 translate-y-2' : ''"></span>
          <span class="block w-6 h-0.5 bg-mist transition-all duration-300" :class="menuOpen ? 'opacity-0' : ''"></span>
          <span class="block w-6 h-0.5 bg-mist transition-all duration-300"
            :class="menuOpen ? '-rotate-45 -translate-y-2' : ''"></span>
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="menuOpen" class="lg:hidden mobile-menu bg-slate border-t border-white/5">
        <div class="px-5 py-6 flex flex-col gap-4">
          <a v-for="item in navItems" :key="item.id" :href="'#' + item.id" @click="menuOpen = false"
            class="font-dm text-mist/80 hover:text-volt transition-colors py-2 border-b border-white/5">
            {{ item.label }}
          </a>
          <a href="#contact" @click="menuOpen = false" class="btn-volt px-5 py-3 rounded-lg text-sm text-center mt-2">
            Get Started
          </a>
        </div>
        <!-- inside mobile menu div, before or after Get Started button -->
        <button @click="toggleTheme"
          class="flex items-center gap-2 font-dm text-mist/80 hover:text-volt transition-colors py-2 border-b border-white/5">
          <svg v-if="theme === 'dark'" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <svg v-else class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
          <span>Switch to {{ theme === 'dark' ? 'Light' : 'Dark' }} Mode</span>
        </button>
      </div>
    </nav>

    <!-- HERO -->
    <section id="home" class="relative min-h-screen flex items-center pt-24 pb-16 hero-bg dot-grid overflow-hidden">
      <div
        class="absolute top-20 right-10 w-80 h-80 rounded-full bg-volt/5 blur-3xl animate-pulse-slow pointer-events-none">
      </div>
      <div
        class="absolute bottom-20 left-10 w-60 h-60 rounded-full bg-sky/5 blur-3xl animate-pulse-slow pointer-events-none"
        style="animation-delay:2s"></div>

      <div
        class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-1/2 w-[600px] h-[600px] rounded-full border border-volt/10 animate-spin-slow pointer-events-none hidden xl:block">
      </div>
      <div
        class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-1/4 w-[400px] h-[400px] rounded-full border border-volt/5 animate-spin-slow pointer-events-none hidden xl:block"
        style="animation-direction:reverse;animation-duration:15s"></div>

      <div class="max-w-7xl mx-auto px-5 grid lg:grid-cols-2 gap-16 items-center w-full">
        <div>
          <div class="section-label mb-6 flex items-center gap-3">
            <span class="w-8 h-px bg-volt"></span>
            East Legon Hills, Accra — Ghana
          </div>

          <h1 class="font-syne font-black text-mist leading-[1.05] mb-6 hero-title"
            style="font-size:clamp(3rem,6vw,5.5rem)">
            We Build<br />
            <span class="text-gradient">Digital Solutions</span><br />
            That Matter
          </h1>

          <p class="font-dm text-mist/60 text-lg leading-relaxed mb-10 max-w-lg">
            From concept to launch, TeenByte Tech Lab crafts world-class software,
            data systems, and IT infrastructure that transform how businesses operate.
          </p>

          <div class="flex flex-wrap gap-4 mb-14">
            <a href="#projects" class="btn-volt px-7 py-4 rounded-xl text-sm inline-flex items-center gap-2">
              See Our Work
              <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
              </svg>
            </a>
            <a href="#contact" class="btn-outline px-7 py-4 rounded-xl text-sm inline-flex items-center gap-2">
              Talk to Us
            </a>
          </div>

          <div class="grid grid-cols-3 gap-6">
            <div v-for="stat in stats" :key="stat.label">
              <div class="stat-num text-volt text-3xl">{{ stat.value }}</div>
              <div class="font-dm text-mist/40 text-xs mt-1">{{ stat.label }}</div>
            </div>
          </div>
        </div>

        <!-- Hero right cards -->
        <div class="relative hidden lg:block h-[520px]">
          <div class="absolute top-0 right-8 w-64 bg-slate rounded-2xl p-5 card-glow animate-float"
            style="animation-delay:0s">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-volt/15 flex items-center justify-center text-2xl">🆘</div>
              <div>
                <div class="font-syne font-bold text-sm text-mist">Help Oo Help</div>
                <div class="font-mono text-volt text-xs">Emergency Response</div>
              </div>
            </div>
            <p class="font-dm text-mist/50 text-xs leading-relaxed">Reach loved ones in emergencies with just 3 clicks.
            </p>
            <div class="mt-3 flex items-center gap-1">
              <span class="w-2 h-2 rounded-full bg-volt animate-pulse"></span>
              <span class="font-mono text-volt text-xs">Live</span>
            </div>
          </div>

          <div class="absolute top-40 left-0 w-64 bg-slate rounded-2xl p-5 card-glow animate-float"
            style="animation-delay:1.5s">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-sky/15 flex items-center justify-center text-2xl">📱</div>
              <div>
                <div class="font-syne font-bold text-sm text-mist">PAQS</div>
                <div class="font-mono text-sky text-xs">Anti-Counterfeiting</div>
              </div>
            </div>
            <p class="font-dm text-mist/50 text-xs leading-relaxed">Unique QR codes for authentic product verification.
            </p>
          </div>

          <div class="absolute bottom-10 right-4 w-64 bg-slate rounded-2xl p-5 card-glow animate-float"
            style="animation-delay:3s">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-ember/15 flex items-center justify-center text-2xl">🏫</div>
              <div>
                <div class="font-syne font-bold text-sm text-mist">My School Mgmt</div>
                <div class="font-mono text-ember text-xs">EdTech Platform</div>
              </div>
            </div>
            <p class="font-dm text-mist/50 text-xs leading-relaxed">Complete school ops: reports, fees, attendance &
              more.</p>
          </div>

          <div class="absolute top-72 right-0 w-52 bg-volt/10 border border-volt/20 rounded-2xl p-4 animate-float"
            style="animation-delay:2s">
            <div class="font-mono text-volt text-xs mb-1">// our promise</div>
            <div class="font-syne font-bold text-mist text-sm">Start to Finish.</div>
            <div class="font-dm text-mist/50 text-xs mt-1">Full lifecycle delivery</div>
          </div>
        </div>
      </div>
    </section>

    <!-- MARQUEE STRIP -->
    <div class="bg-volt py-4 overflow-hidden">
      <div class="marquee-wrap">
        <div class="marquee-track">
          <span v-for="n in 20" :key="n"
            class="font-syne font-bold text-ink text-sm uppercase tracking-widest flex-shrink-0 flex items-center gap-8">
            <template v-if="n % 5 === 1">Web Development ★</template>
            <template v-else-if="n % 5 === 2">Data Science ★</template>
            <template v-else-if="n % 5 === 3">Mobile Apps ★</template>
            <template v-else-if="n % 5 === 4">IT Support ★</template>
            <template v-else>Video Animation ★</template>
          </span>
        </div>
      </div>
    </div>

    <!-- ABOUT -->
    <section id="about" class="py-28 relative">
      <div class="max-w-7xl mx-auto px-5">
        <div class="grid lg:grid-cols-2 gap-20 items-center">
          <div>
            <div class="section-label mb-4">About Us</div>
            <div class="line-accent mb-8"></div>
            <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist mb-8 leading-tight">
              A Lab Where<br />Ideas Become<br /><span class="text-volt">Reality</span>
            </h2>
            <p class="font-dm text-mist/60 text-lg leading-relaxed mb-6">
              TeenByte Tech Lab is a full-service digital agency based in East Legon Hills, Accra.
              We don't just write code — we engineer experiences, solve real problems, and deliver products
              that make a genuine difference.
            </p>
            <p class="font-dm text-mist/60 text-lg leading-relaxed mb-10">
              From day one to launch day and beyond, we're your dedicated technology partner —
              handling every phase with creativity, precision, and passion.
            </p>
            <div class="grid grid-cols-2 gap-4">
              <div v-for="value in values" :key="value" class="flex items-center gap-3 bg-slate rounded-xl px-4 py-3">
                <span class="text-volt">✦</span>
                <span class="font-dm text-mist/80 text-sm">{{ value }}</span>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="relative bg-slate rounded-3xl p-10 card-glow overflow-hidden">
              <div
                class="absolute -right-8 -top-8 font-syne font-black text-[160px] text-volt/5 leading-none select-none">
                TB</div>
              <div class="relative z-10 grid grid-cols-2 gap-6">
                <div v-for="about in aboutStats" :key="about.label" class="bg-ink/50 rounded-2xl p-6">
                  <div class="stat-num text-volt text-4xl mb-2">{{ about.value }}</div>
                  <div class="font-dm text-mist/50 text-sm">{{ about.label }}</div>
                </div>
              </div>
              <div class="relative z-10 mt-6 bg-ink/30 rounded-2xl p-5">
                <div class="font-mono text-volt text-xs mb-2">// Our Philosophy</div>
                <div class="font-syne font-bold text-mist text-xl leading-tight">"Start to Finish, Every Time."</div>
                <div class="font-dm text-mist/50 text-sm mt-2">We own your project from kickoff to deployment and
                  beyond.
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="py-28 bg-slate/30 relative overflow-hidden">
      <div class="absolute inset-0 dot-grid opacity-30"></div>
      <div class="max-w-7xl mx-auto px-5 relative z-10">
        <div class="text-center mb-16">
          <div class="section-label mb-4">What We Do</div>
          <div class="flex justify-center mb-8">
            <div class="line-accent"></div>
          </div>
          <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist max-w-2xl mx-auto leading-tight">
            Services Built for <span class="text-gradient">Every Scale</span>
          </h2>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="(service, i) in services" :key="service.title"
            class="service-card bg-ink rounded-2xl p-7 card-glow group cursor-default"
            :style="{ animationDelay: i * 0.1 + 's' }">
            <div class="service-icon w-14 h-14 rounded-2xl flex items-center justify-center text-3xl mb-6"
              :class="service.iconBg">
              {{ service.icon }}
            </div>
            <h3 class="font-syne font-bold text-xl text-mist mb-3">{{ service.title }}</h3>
            <p class="font-dm text-mist/50 text-sm leading-relaxed mb-5">{{ service.desc }}</p>
            <div class="flex flex-wrap gap-2">
              <span v-for="tag in service.tags" :key="tag" class="font-mono text-xs px-3 py-1 rounded-full border"
                :class="service.tagClass">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects" class="py-28 relative">
      <div class="max-w-7xl mx-auto px-5">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-16 gap-6">
          <div>
            <div class="section-label mb-4">Flagship Products</div>
            <div class="line-accent mb-8"></div>
            <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist leading-tight">
              Built by Us,<br /><span class="text-volt">Managed by Us</span>
            </h2>
          </div>
          <p class="font-dm text-mist/50 text-base max-w-sm lg:text-right">
            These are live products we created and actively maintain — proof of our end-to-end capability.
          </p>
        </div>

        <div class="grid lg:grid-cols-2 gap-8">
          <div v-for="(proj, i) in projects" :key="proj.name"
            class="project-card rounded-3xl p-8 card-glow group relative overflow-hidden">
            <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500 rounded-3xl"
              :style="{ background: proj.gradientHover }"></div>
            <div class="relative z-10">
              <div class="flex items-start justify-between mb-6">
                <div
                  class="project-icon w-16 h-16 rounded-2xl flex items-center justify-center text-4xl transition-transform duration-300"
                  :class="proj.iconBg">{{ proj.icon }}</div>
                <span class="font-mono text-xs px-3 py-1.5 rounded-full border" :class="proj.badgeClass">{{ proj.badge
                  }}</span>
              </div>
              <div class="font-mono text-xs mb-2" :class="proj.accentColor">{{ proj.shortName }}</div>
              <h3 class="font-syne font-bold text-2xl text-mist mb-4">{{ proj.name }}</h3>
              <p class="font-dm text-mist/60 text-sm leading-relaxed mb-6">{{ proj.desc }}</p>
              <div class="flex flex-wrap gap-2">
                <span v-for="feat in proj.features" :key="feat"
                  class="font-dm text-xs text-mist/50 bg-white/5 rounded-lg px-3 py-1.5">{{ feat }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- DATA SECTION -->
    <section id="data" class="py-28 bg-slate/30 relative overflow-hidden">
      <div
        class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-transparent via-volt to-transparent opacity-30">
      </div>
      <div class="max-w-7xl mx-auto px-5">
        <div class="grid lg:grid-cols-2 gap-20 items-center">
          <div class="relative order-2 lg:order-1">
            <div class="bg-ink rounded-3xl p-8 border border-white/5 relative overflow-hidden">
              <div class="absolute inset-0 bg-gradient-to-br from-sky/5 to-transparent"></div>
              <div class="relative z-10">
                <div class="font-mono text-sky text-xs mb-6">// data_pipeline.py</div>
                <div class="space-y-4">
                  <div v-for="step in dataPipeline" :key="step.name"
                    class="flex items-center gap-4 bg-slate/60 rounded-xl p-4">
                    <div class="w-10 h-10 rounded-xl flex items-center justify-center text-xl flex-shrink-0"
                      :class="step.bg">{{ step.icon }}</div>
                    <div>
                      <div class="font-syne font-semibold text-sm text-mist">{{ step.name }}</div>
                      <div class="font-dm text-mist/40 text-xs">{{ step.desc }}</div>
                    </div>
                    <svg class="ml-auto w-4 h-4 text-sky/40" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
                    </svg>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="order-1 lg:order-2">
            <div class="section-label mb-4">Data Services</div>
            <div class="line-accent mb-8"></div>
            <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist mb-8 leading-tight">
              Turn Raw Data Into<br /><span class="text-sky">Smart Decisions</span>
            </h2>
            <p class="font-dm text-mist/60 text-lg leading-relaxed mb-8">
              We design and build robust data pipelines, analytics dashboards, machine learning models,
              and data engineering systems that give you clear, actionable insights.
            </p>
            <div class="space-y-4">
              <div v-for="item in dataServices" :key="item.title" class="flex items-start gap-4">
                <div
                  class="w-8 h-8 rounded-lg bg-sky/15 flex items-center justify-center text-sky text-sm flex-shrink-0 mt-0.5">
                  {{ item.icon }}</div>
                <div>
                  <div class="font-syne font-semibold text-mist text-sm mb-1">{{ item.title }}</div>
                  <div class="font-dm text-mist/50 text-sm">{{ item.desc }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- IT SUPPORT -->
    <section id="it-support" class="py-28 relative">
      <div class="max-w-7xl mx-auto px-5">
        <div class="text-center mb-16">
          <div class="section-label mb-4">IT Support & Training</div>
          <div class="flex justify-center mb-8">
            <div class="line-accent"></div>
          </div>
          <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist leading-tight max-w-2xl mx-auto">
            Your Complete<br /><span class="text-ember">IT Partner</span>
          </h2>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
          <div v-for="it in itServices" :key="it.title" class="bg-slate rounded-2xl p-6 card-glow group text-center">
            <div
              class="w-14 h-14 rounded-2xl bg-ember/10 flex items-center justify-center text-3xl mx-auto mb-5 group-hover:scale-110 transition-transform">
              {{ it.icon }}</div>
            <h3 class="font-syne font-semibold text-mist text-base mb-2">{{ it.title }}</h3>
            <p class="font-dm text-mist/50 text-sm">{{ it.desc }}</p>
          </div>
        </div>

        <div
          class="bg-gradient-to-r from-ember/10 to-transparent rounded-3xl p-10 border border-ember/20 relative overflow-hidden">
          <div class="absolute right-0 top-0 w-64 h-64 rounded-full bg-ember/5 blur-3xl"></div>
          <div class="relative z-10 grid lg:grid-cols-2 gap-10 items-center">
            <div>
              <div class="font-mono text-ember text-xs mb-3">// learn.teenbyte</div>
              <h3 class="font-syne font-bold text-3xl text-mist mb-4">IT Training Programs</h3>
              <p class="font-dm text-mist/60 leading-relaxed mb-6">
                We empower individuals and teams with practical IT skills — from basic computer literacy
                to advanced networking, cybersecurity, and software tools.
              </p>
              <a href="#contact"
                class="inline-flex items-center gap-2 font-syne font-semibold text-ember text-sm border border-ember/30 rounded-xl px-5 py-3 hover:bg-ember/10 transition-colors">
                Enroll Now
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
                </svg>
              </a>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div v-for="course in trainingTopics" :key="course"
                class="bg-ink/50 rounded-xl p-4 flex items-center gap-3">
                <span class="text-ember text-lg">✦</span>
                <span class="font-dm text-mist/70 text-sm">{{ course }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- VIDEO ANIMATION -->
    <section class="py-28 bg-slate/30 relative overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-b from-transparent via-volt/3 to-transparent"></div>
      <div class="max-w-7xl mx-auto px-5 relative z-10">
        <div class="grid lg:grid-cols-2 gap-20 items-center">
          <div>
            <div class="section-label mb-4">Animation Studio</div>
            <div class="line-accent mb-8"></div>
            <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist mb-8 leading-tight">
              Stories That<br /><span class="text-gradient">Move People</span>
            </h2>
            <p class="font-dm text-mist/60 text-lg leading-relaxed mb-8">
              Our animation team brings brands, products, and ideas to life through compelling motion graphics
              and video content that captivates, informs, and converts.
            </p>
            <div class="flex flex-wrap gap-3">
              <span v-for="anim in animTypes" :key="anim"
                class="font-mono text-xs px-4 py-2 rounded-full border border-volt/20 text-volt/70">{{ anim }}</span>
            </div>
          </div>

          <div class="relative">
            <div
              class="bg-ink rounded-3xl aspect-video flex items-center justify-center relative overflow-hidden border border-white/5">
              <div class="absolute inset-0 bg-gradient-to-br from-volt/5 via-transparent to-sky/5"></div>
              <div class="relative z-10 text-center">
                <div
                  class="w-24 h-24 rounded-full bg-volt/15 border border-volt/30 flex items-center justify-center mx-auto mb-4 group hover:bg-volt/25 transition-all cursor-pointer animate-pulse-slow">
                  <svg class="w-10 h-10 text-volt ml-2" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M8 5v14l11-7z" />
                  </svg>
                </div>
                <div class="font-syne font-semibold text-mist">Motion & Animation Studio</div>
                <div class="font-mono text-volt/60 text-xs mt-1">Bringing Ideas to Life</div>
              </div>
              <div class="absolute top-4 left-4 w-3 h-3 rounded-full bg-volt animate-float"></div>
              <div class="absolute bottom-6 right-8 w-2 h-2 rounded-full bg-sky animate-float"
                style="animation-delay:2s">
              </div>
              <div class="absolute top-8 right-6 w-4 h-4 rounded-full bg-ember/50 animate-float"
                style="animation-delay:1s">
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PROCESS -->
    <section id="process" class="py-28">
      <div class="max-w-7xl mx-auto px-5">
        <div class="text-center mb-16">
          <div class="section-label mb-4">How We Work</div>
          <div class="flex justify-center mb-8">
            <div class="line-accent"></div>
          </div>
          <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist">Our Process</h2>
        </div>

        <div class="relative">
          <div
            class="absolute top-16 left-0 right-0 h-px bg-gradient-to-r from-transparent via-volt/30 to-transparent hidden lg:block">
          </div>
          <div class="grid lg:grid-cols-5 gap-8">
            <div v-for="(step, i) in process" :key="step.name" class="text-center relative group">
              <div
                class="w-12 h-12 rounded-2xl flex items-center justify-center text-xl mx-auto mb-6 transition-all duration-300 group-hover:scale-110"
                :class="step.bg">{{ step.icon }}</div>
              <div class="font-mono text-volt/40 text-xs mb-2">0{{ i + 1 }}</div>
              <h3 class="font-syne font-bold text-mist text-base mb-2">{{ step.name }}</h3>
              <p class="font-dm text-mist/40 text-xs leading-relaxed">{{ step.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="py-28 bg-slate/40 relative overflow-hidden">
      <div class="absolute inset-0 dot-grid opacity-20"></div>
      <div
        class="absolute top-0 left-0 right-0 h-1 bg-gradient-to-r from-transparent via-volt to-transparent opacity-50">
      </div>
      <div class="max-w-7xl mx-auto px-5 relative z-10">
        <div class="grid lg:grid-cols-2 gap-20">
          <div>
            <div class="section-label mb-4">Get In Touch</div>
            <div class="line-accent mb-8"></div>
            <h2 class="font-syne font-bold text-4xl lg:text-5xl text-mist mb-8 leading-tight">
              Ready to Build<br />Something <span class="text-volt">Great?</span>
            </h2>
            <p class="font-dm text-mist/60 text-lg leading-relaxed mb-10">
              Whether you have a full brief or just a rough idea — we're here to help
              you turn it into something real. Let's talk.
            </p>

            <div class="space-y-6">
              <div v-for="contact in contactInfo" :key="contact.label" class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-volt/10 flex items-center justify-center text-xl flex-shrink-0">{{
                  contact.icon }}</div>
                <div>
                  <div class="font-mono text-volt text-xs mb-1">{{ contact.label }}</div>
                  <div class="font-dm text-mist text-base">{{ contact.value }}</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <div class="bg-ink rounded-3xl p-8 border border-white/5">
            <div class="font-mono text-volt text-xs mb-6">// send_message()</div>
            <div class="space-y-5">
              <div class="grid grid-cols-2 gap-4">
                <div>
                  <label class="font-dm text-mist/50 text-xs mb-2 block">Name</label>
                  <input v-model="form.name" type="text" placeholder="Your name"
                    class="w-full bg-slate rounded-xl px-4 py-3 font-dm text-sm text-mist placeholder-mist/20 border border-white/5 focus:border-volt/40 focus:outline-none transition-colors" />
                </div>
                <div>
                  <label class="font-dm text-mist/50 text-xs mb-2 block">Email</label>
                  <input v-model="form.email" type="email" placeholder="your@email.com"
                    class="w-full bg-slate rounded-xl px-4 py-3 font-dm text-sm text-mist placeholder-mist/20 border border-white/5 focus:border-volt/40 focus:outline-none transition-colors" />
                </div>
              </div>
              <div>
                <label class="font-dm text-mist/50 text-xs mb-2 block">Service Interested In</label>
                <select v-model="form.service"
                  class="w-full bg-slate rounded-xl px-4 py-3 font-dm text-sm text-mist border border-white/5 focus:border-volt/40 focus:outline-none transition-colors appearance-none">
                  <option value="" disabled>Select a service...</option>
                  <option v-for="svc in serviceOptions" :key="svc" :value="svc">{{ svc }}</option>
                </select>
              </div>
              <div>
                <label class="font-dm text-mist/50 text-xs mb-2 block">Message</label>
                <textarea v-model="form.message" rows="5" placeholder="Tell us about your project..."
                  class="w-full bg-slate rounded-xl px-4 py-3 font-dm text-sm text-mist placeholder-mist/20 border border-white/5 focus:border-volt/40 focus:outline-none transition-colors resize-none"></textarea>
              </div>
              <button @click="submitForm"
                class="btn-volt w-full py-4 rounded-xl text-sm font-syne font-bold flex items-center justify-center gap-2">
                <span v-if="!formSent">Send Message</span>
                <span v-else>✓ Message Sent!</span>
                <svg v-if="!formSent" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-ink border-t border-white/5 py-16">
      <div class="max-w-7xl mx-auto px-5">
        <div class="grid lg:grid-cols-4 gap-12 mb-12">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-3 mb-6">
              <div
                class="w-10 h-10 rounded-xl bg-volt flex items-center justify-center font-syne font-black text-ink text-lg">
                TB</div>
              <div>
                <div class="font-syne font-bold text-mist">TeenByte Tech Lab</div>
                <div class="font-mono text-volt text-xs">Innovative Digital Solutions</div>
              </div>
            </div>
            <p class="font-dm text-mist/40 text-sm leading-relaxed max-w-sm">
              Building digital solutions that matter — from web and mobile to data science, IT, and animation. Based in
              Accra, serving the world.
            </p>
          </div>
          <div>
            <div class="font-syne font-semibold text-mist text-sm mb-5">Services</div>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.services" :key="link">
                <a href="#services" class="font-dm text-mist/40 text-sm hover:text-volt transition-colors">{{ link
                  }}</a>
              </li>
            </ul>
          </div>
          <div>
            <div class="font-syne font-semibold text-mist text-sm mb-5">Products</div>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.products" :key="link">
                <a href="#projects" class="font-dm text-mist/40 text-sm hover:text-volt transition-colors">{{ link
                  }}</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="border-t border-white/5 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <div class="font-mono text-mist/20 text-xs">© 2025 TeenByte Tech Lab. All rights reserved.</div>
          <div class="font-mono text-mist/20 text-xs">Police City, East Legon Hills, Ashaley Botwe, Accra, Ghana</div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// ---------- Reactive state ----------
const scrolled = ref(false)
const menuOpen = ref(false)
const formSent = ref(false)
const form = ref({ name: '', email: '', service: '', message: '' })

const theme = ref(localStorage.getItem('theme') || 'dark')
const toggleTheme = () => {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  localStorage.setItem('theme', theme.value)
  updateBodyClass()
}
const updateBodyClass = () => {
  if (theme.value === 'light') {
    document.body.classList.add('light-theme')
  } else {
    document.body.classList.remove('light-theme')
  }
}

// ---------- Scroll handler ----------
const handleScroll = () => {
  scrolled.value = window.scrollY > 50
}
onMounted(() => {
  updateBodyClass()
  window.addEventListener('scroll', handleScroll)
})
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

// ---------- Form submit ----------
const submitForm = () => {
  if (form.value.name && form.value.email) {
    formSent.value = true
    setTimeout(() => {
      formSent.value = false
      form.value = { name: '', email: '', service: '', message: '' }
    }, 3000)
  }
}

// ---------- Static data (same as original) ----------
const navItems = [
  { id: 'about', label: 'About' },
  { id: 'services', label: 'Services' },
  { id: 'projects', label: 'Projects' },
  { id: 'it-support', label: 'IT Support' },
  { id: 'process', label: 'Process' },
  { id: 'contact', label: 'Contact' },
]

const stats = [
  { value: '4+', label: 'Flagship Products' },
  { value: '100%', label: 'End-to-End' },
  { value: '∞', label: 'Possibilities' },
]

const aboutStats = [
  { value: '4+', label: 'Live Products' },
  { value: '5+', label: 'Service Areas' },
  { value: 'A↗', label: 'Growth Rate' },
  { value: 'GH', label: 'Based in Accra' },
]

const values = [
  'Innovation First', 'End-to-End Delivery', 'Human-Centred Design',
  'Agile Execution', 'Transparent Process', 'Local Expertise'
]

const services = [
  {
    icon: '🌐', title: 'Web Development', iconBg: 'bg-volt/10 text-volt',
    desc: 'Stunning, fast, and scalable websites and web applications built with modern frameworks and best practices.',
    tags: ['React', 'Vue', 'Node.js', 'Next.js'], tagClass: 'border-volt/20 text-volt/60',
  },
  {
    icon: '📱', title: 'Mobile App Development', iconBg: 'bg-sky/10 text-sky',
    desc: 'Native and cross-platform mobile apps for iOS and Android that users love to open every day.',
    tags: ['Flutter', 'React Native', 'iOS', 'Android'], tagClass: 'border-sky/20 text-sky/60',
  },
  {
    icon: '📊', title: 'Data Analytics', iconBg: 'bg-volt/10 text-volt',
    desc: 'Transform raw data into clear dashboards, reports, and insights that drive confident decision-making.',
    tags: ['Power BI', 'Python', 'SQL', 'Tableau'], tagClass: 'border-volt/20 text-volt/60',
  },
  {
    icon: '⚙️', title: 'Data Engineering', iconBg: 'bg-sky/10 text-sky',
    desc: 'Build robust ETL pipelines, data warehouses, and real-time streaming systems at scale.',
    tags: ['Spark', 'Airflow', 'dbt', 'Kafka'], tagClass: 'border-sky/20 text-sky/60',
  },
  {
    icon: '🤖', title: 'Data Science & ML', iconBg: 'bg-ember/10 text-ember',
    desc: 'Predictive models, NLP, computer vision, and AI integrations that give your business a competitive edge.',
    tags: ['Python', 'TensorFlow', 'scikit-learn', 'LLMs'], tagClass: 'border-ember/20 text-ember/60',
  },
  {
    icon: '🎬', title: 'Video Animation', iconBg: 'bg-volt/10 text-volt',
    desc: 'Eye-catching motion graphics, explainer videos, and brand animations that captivate your audience.',
    tags: ['2D', '3D', 'Motion Graphics', 'VFX'], tagClass: 'border-volt/20 text-volt/60',
  },
]

const projects = [
  {
    icon: '🆘', shortName: 'HELP OO HELP', name: 'Help Oo Help',
    badge: 'Live', badgeClass: 'border-volt/30 text-volt bg-volt/5',
    iconBg: 'bg-volt/15', accentColor: 'text-volt',
    desc: 'An emergency response system that lets you reach loved ones in crisis situations in just 3 clicks. Fast, simple, and potentially life-saving.',
    features: ['3-Click Emergency Alert', 'Real-Time Location Sharing', 'Emergency Contacts Network', 'Mobile-First Design'],
    gradientHover: 'linear-gradient(135deg, rgba(200,241,53,0.05) 0%, transparent 60%)',
  },
  {
    icon: '🔍', shortName: 'PAQS', name: 'Product Authentication Quick Scan',
    badge: 'Live', badgeClass: 'border-sky/30 text-sky bg-sky/5',
    iconBg: 'bg-sky/15', accentColor: 'text-sky',
    desc: 'A platform for generating unique batch QR codes for manufactured products — helping companies combat counterfeiting and protect brand integrity.',
    features: ['Batch QR Code Generation', 'Product Verification Portal', 'Anti-Counterfeiting System', 'Manufacturer Dashboard'],
    gradientHover: 'linear-gradient(135deg, rgba(56,189,248,0.05) 0%, transparent 60%)',
  },
  {
    icon: '📋', shortName: 'BLACK X SHEETS', name: 'Black X Sheets',
    badge: 'Live', badgeClass: 'border-ember/30 text-ember bg-ember/5',
    iconBg: 'bg-ember/15', accentColor: 'text-ember',
    desc: 'Google Sheets-based school management system purpose-built for African schools — automatic academic report generation, easy and familiar to use.',
    features: ['Academic Report Generator', 'Google Sheets Native', 'Grade Management', 'School-Ready Templates'],
    gradientHover: 'linear-gradient(135deg, rgba(255,87,51,0.05) 0%, transparent 60%)',
  },
  {
    icon: '🏫', shortName: 'MY SCHOOL MANAGEMENT', name: 'My School Management',
    badge: 'Live', badgeClass: 'border-volt/30 text-volt bg-volt/5',
    iconBg: 'bg-volt/15', accentColor: 'text-volt',
    desc: 'A full-featured school management platform — academic reports, attendance tracking for learners & teachers, parent portals with real-time performance, and school fees collection.',
    features: ['Academic Reports', 'Attendance Tracking', 'Parent Portal (Real-Time)', 'School Fees Collection', 'Teacher Management', 'Report Sharing'],
    gradientHover: 'linear-gradient(135deg, rgba(200,241,53,0.05) 0%, transparent 60%)',
  },
]

const dataPipeline = [
  { icon: '🗄️', name: 'Data Collection', desc: 'Structured ingestion from any source', bg: 'bg-sky/10' },
  { icon: '🔧', name: 'Data Engineering', desc: 'ETL pipelines and warehousing', bg: 'bg-volt/10' },
  { icon: '🔍', name: 'Data Analytics', desc: 'Deep-dive analysis & reporting', bg: 'bg-ember/10' },
  { icon: '🤖', name: 'Machine Learning', desc: 'Predictive models & AI systems', bg: 'bg-sky/10' },
  { icon: '📊', name: 'Visualisation', desc: 'Interactive dashboards & insights', bg: 'bg-volt/10' },
]

const dataServices = [
  { icon: '⚡', title: 'Data Engineering & Pipelines', desc: 'Scalable ETL, ELT workflows and real-time streaming architectures.' },
  { icon: '📈', title: 'Business Intelligence & Analytics', desc: 'Dashboards, KPIs, and reports that make data-driven decisions effortless.' },
  { icon: '🧠', title: 'Machine Learning & AI', desc: 'Custom ML models, NLP, computer vision, and LLM-powered applications.' },
  { icon: '🗃️', title: 'Data Strategy & Consulting', desc: 'Help with data governance, architecture, and roadmap planning.' },
]

const itServices = [
  { icon: '🔌', title: 'IT Infrastructure Setup', desc: 'Design and deploy office networks, servers, and IT systems from scratch.' },
  { icon: '🌐', title: 'Networking', desc: 'LAN/WAN setup, Wi-Fi optimization, VPN configuration and management.' },
  { icon: '💻', title: 'PC & Laptop Setup', desc: 'Configuration, software installation, and optimisation for your hardware.' },
  { icon: '🔒', title: 'IT Security', desc: 'Protect your infrastructure with firewalls, endpoint security, and audits.' },
]

const trainingTopics = [
  'Networking Fundamentals', 'Cybersecurity Basics', 'Microsoft Office Suite',
  'Cloud Computing', 'Database Administration', 'IT Infrastructure Management'
]

const animTypes = ['2D Animation', '3D Animation', 'Motion Graphics', 'Explainer Videos', 'Brand Films', 'Product Demos']

const process = [
  { icon: '💬', name: 'Discovery', desc: 'We listen, ask, and understand your vision deeply', bg: 'bg-volt/15 text-volt' },
  { icon: '🎨', name: 'Design', desc: 'Wireframes, prototypes, and visual blueprints', bg: 'bg-sky/15 text-sky' },
  { icon: '⚙️', name: 'Build', desc: 'Clean code, agile sprints, regular updates', bg: 'bg-ember/15 text-ember' },
  { icon: '🧪', name: 'Test', desc: 'Rigorous QA on all devices and scenarios', bg: 'bg-volt/15 text-volt' },
  { icon: '🚀', name: 'Launch', desc: 'Deploy, monitor, iterate and support', bg: 'bg-sky/15 text-sky' },
]

const contactInfo = [
  { icon: '📍', label: '// location', value: 'Police City, East Legon Hills, Ashaley Botwe, Accra, Ghana' },
  { icon: '✉️', label: '// email', value: 'hello@teenbytetechlab.com' },
  { icon: '📞', label: '// phone', value: '+233 (0) 000 000 000' },
]

const serviceOptions = [
  'Web Development', 'Mobile App Development', 'Data Analytics',
  'Data Engineering', 'Data Science / ML', 'IT Infrastructure Setup',
  'IT Security', 'IT Training', 'Video Animation', 'School Management System',
  'PAQS - Product Authentication', 'Other',
]

const footerLinks = {
  services: ['Web Development', 'Mobile Apps', 'Data Science', 'IT Support', 'Video Animation'],
  products: ['Help Oo Help', 'PAQS', 'Black X Sheets', 'My School Management'],
}
</script>
