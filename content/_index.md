---
title: Acceuil
layout: hextra-home
---

{{< hextra/hero-container image="images/memoji_baptiste.png" imageWidth="300" imageHeight="300" >}}

{{< hextra/hero-badge >}}
  <div class="hx:w-2 hx:h-2 hx:rounded-full hx:bg-primary-400"></div>
  <span>Dernière mise à jour du site le : {{< lastmod >}} </span>
{{< /hextra/hero-badge >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Baptiste CROUVIZIER
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-6">
{{< hextra/hero-subtitle >}}
  Étudiant en BTS CIEL au Lycée International&nbsp;<br class="hx:sm:block hx:hidden" />Victor Hugo de Colomiers
{{< /hextra/hero-subtitle >}}
</div>

{{< hextra/feature-grid cols="1" >}}
{{< cards cols="2" >}}
  {{< card link="cv_crouvizier_baptiste_12-11-2026.pdf" title="Mon CV" icon="academic-cap" >}}
  {{< card link="about" title="À propos" icon="question-mark-circle" >}}
{{< /cards >}}
{{< /hextra/feature-grid >}}  

{{< /hextra/hero-container >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-subtitle >}}
  Catégories :
{{< /hextra/hero-subtitle >}}
</div>

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Cisco"
    subtitle="Tutoriel sur la configuration de materiels Cisco"
    class="hx:aspect-auto hx:md:aspect-[1.1/1] hx:max-md:min-h-[340px]"
    imageClass="hx:top-[40%] hx:left-[24px] hx:w-[180%] hx:sm:w-[110%] hx:dark:opacity-80"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(10, 145, 223, 0.15),hsla(0,0%,100%,0));"
    link="/reseau/cisco"
  >}}
  {{< hextra/feature-card
    title="Markdown is All You Need"
    subtitle="Compose with just Markdown. Enrich with Shortcode components."
    class="hx:aspect-auto hx:md:aspect-[1.1/1] hx:max-lg:min-h-[340px]"
    imageClass="hx:top-[40%] hx:left-[36px] hx:w-[180%] hx:sm:w-[110%] hx:dark:opacity-80"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(142,53,74,0.15),hsla(0,0%,100%,0));"
  >}}
  {{< hextra/feature-card
    title="Full Text Search"
    subtitle="Built-in full text search with FlexSearch, no extra setup required."
    class="hx:aspect-auto hx:md:aspect-[1.1/1] hx:max-md:min-h-[340px]"
    imageClass="hx:top-[40%] hx:left-[36px] hx:w-[110%] hx:sm:w-[110%] hx:dark:opacity-80"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(221,210,59,0.15),hsla(0,0%,100%,0));"
  >}}
{{< /hextra/feature-grid >}}