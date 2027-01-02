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

<div class="hx:mt-12">
{{< hextra/feature-grid >}}

  {{< hextra/feature-card
    title="Tutoriels Cisco"
    subtitle="Configuration de base (IP, VLAN, routage, etc...) sur des commutateurs et routeurs."
    icon="cisco-blue"
    link="reseau/cisco"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(0,188,235,0.5),hsla(0,0%,100%,0));"
  >}}
  {{< hextra/feature-card
    title="Tutoriels Docker"
    subtitle="Installation et configuration de différents services à l’aide de Docker et de son plugin Docker Compose."
    icon="docker-legacy"
    link="docker/compose"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(0,143,226,0.5),hsla(0,0%,100%,0));"
  >}}
  {{< hextra/feature-card
    title="Tutoriels Hyper-V"
    subtitle="Installation et configuration du service sous Windows, création et configuration de machines virtuelles."
    icon="windows-10"
    link="virtualisation/hyperv"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(0,173,239,0.5),hsla(0,0%,100%,0));"
  >}}

  {{< hextra/feature-card
    title="Tutoriels Debian"
    subtitle="Installation et configuration de base, déploiement de différents services en ligne de commande."
    icon="debian"
    link="linux/debian"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(168,0,48,0.5),hsla(0,0%,100%,0));"
  >}}
  {{< hextra/feature-card
    title="Tutoriels Docker"
    subtitle="Installation et configuration de différents services à l’aide de Docker et de son plugin Docker Compose."
    icon="docker-legacy"
    link="docker/compose"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(0,143,226,0.5),hsla(0,0%,100%,0));"
  >}}
  {{< hextra/feature-card
    title="Tutoriels Hyper-V"
    subtitle="Installation et configuration du service sous Windows, création et configuration de machines virtuelles."
    icon="windows-10"
    link="virtualisation/hyperv"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(0,173,239,0.5),hsla(0,0%,100%,0));"
  >}}

{{< /hextra/feature-grid >}}
</div>