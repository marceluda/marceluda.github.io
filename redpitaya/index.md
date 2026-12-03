---
layout: page
title: Proyectos Red Pitaya
subtitle: Aplicaciones para instrumentación de laboratorio
js:
  - /js/copy-cmd.js
---

<div class="text-right">
  <a href="{{ site.baseurl }}/redpitaya/en/" class="btn btn-default btn-sm" role="button"><i class="fa fa-language"></i> English version</a>
</div>

[Red Pitaya](https://www.redpitaya.com/) es una plataforma de instrumentación abierta que combina
una FPGA, conversores analógico-digitales rápidos y un procesador ARM con interfaz web.
Estas aplicaciones la convierten en amplificadores lock-in, controladores PID y otras
herramientas útiles en un laboratorio de óptica y física atómica.

<div class="alert alert-info" role="alert" markdown="1">
**Versiones 2.x:** fueron rediseñadas incorporando los diseños originales de la capa FPGA al diseño base
[Release_2025.2](https://github.com/RedPitaya/RedPitaya-FPGA/releases/tag/Release_2025.2) de RedPitaya-FPGA
(tag `2.07-48`, rama `origin/Release-2025.2`), con la FPGA compilada en Vivado 2020.1.

**¿Qué versión descargar?**
- **2.x** → ecosistema **2.0** de Red Pitaya (por ejemplo `RedPitaya_OS_2.04`; probadas en 2.04-35).
- **0.x** → ecosistemas **0.9x / 1.0**. Siguen disponibles para descargar.

Lock-in+PID Plus y Lock-in+PID SQ sólo existen en versión 2.x.
</div>

## Instalación rápida {#instalacion-rapida}

Con una sola línea en una terminal se pueden instalar estas Apps en tu Red Pitaya. Copiá la línea de tu sistema,
pegala en una terminal y seguí las instrucciones: el instalador te deja elegir las Apps, te pide la dirección de la
Red Pitaya (por ejemplo `rp-xxxxxx.local`, su IP o la URL que usás en el navegador) y las sube por SSH
(la clave de fábrica de `root` es `root`).

{% include copy-cmd.html icon="fa-linux" label="Linux (terminal)" copy="Copiar" copied="¡Copiado!" cmd="bash <(curl -fsSL https://marceluda.github.io/redpitaya/install_rp_apps.sh)" %}
{% include copy-cmd.html icon="fa-windows" label="Windows 10 / 11 (PowerShell)" copy="Copiar" copied="¡Copiado!" cmd="irm https://marceluda.github.io/redpitaya/install_rp_apps.ps1 | iex" %}

Instala la última versión de cada App, la que figura en
[last_stables.txt]({{ site.baseurl }}/redpitaya/downloads/last_stables.txt) (hoy, las 2.x para el ecosistema 2.0).
Antes de correrlos podés ver los scripts:
[install_rp_apps.sh]({{ site.baseurl }}/redpitaya/install_rp_apps.sh) ·
[install_rp_apps.ps1]({{ site.baseurl }}/redpitaya/install_rp_apps.ps1).

<div class="text-center">
  <a href="{{ site.baseurl }}/redpitaya/en/versions/" class="btn btn-default btn-sm" role="button"><i class="fa fa-archive"></i> Todas las versiones</a>
</div>

{% include card-grid.html items=site.data.redpitaya logo=true %}

------

## Lock-in+PID {#lock-in-pid}

{% include project-badges.html repo="marceluda/rp_lock-in_pid" site="https://marceluda.github.io/rp_lock-in_pid/" name="Lock-in+PID" %}

Es la App original. Incluye dos amplificadores lock-in, uno cuadrado y rápido y otro armónico y lento,
además de filtros PID y control de lock, embebidos en la FPGA.

Esta aplicación ha sido dividida en dos aplicaciones independientes: [Lock-in+PID Harmonic](#lock-in-pid-h)
con la versión armónica del lock-in y [Lock-in+PID SQ](#lock-in-pid-sq) con la versión cuadrada. Cada una de
éstas incluye *features* nuevos que no podían incorporarse al original por falta de espacio en la FPGA.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid-2.2.20-39-devbuild.tar.gz" label="Lock-in+PID v2.2.20-39" %} {% include download-badge.html file="lock_in+pid-2.2.20-39-devbuild.zip" label="Lock-in+PID v2.2.20-39" %}<br />
  {% include download-badge.html file="lock_in+pid-0.2.4-11-devbuild.tar.gz" label="Lock-in+PID v0.2.4-11" %} {% include download-badge.html file="lock_in+pid-0.2.4-11-devbuild.zip" label="Lock-in+PID v0.2.4-11" %}
  </div>
</div>

## Lock-in+PID H {#lock-in-pid-h}

{% include project-badges.html repo="marceluda/rp_lock-in_pid_h" site="https://marceluda.github.io/rp_lock-in_pid/Derivated/#lock-in-pid-h" name="Lock-in+PID H" %}

Lock-in armónico hasta 50 kHz, filtros PID y control de lock.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid_harmonic-2.3.35-79-devbuild.tar.gz" label="Lock-in+PID H v2.3.35-79" %} {% include download-badge.html file="lock_in+pid_harmonic-2.3.35-79-devbuild.zip" label="Lock-in+PID H v2.3.35-79" %}<br />
  {% include download-badge.html file="lock_in+pid_harmonic-0.3.11-17-devbuild.tar.gz" label="Lock-in+PID H v0.3.11-17" %} {% include download-badge.html file="lock_in+pid_harmonic-0.3.11-17-devbuild.zip" label="Lock-in+PID H v0.3.11-17" %}
  </div>
</div>

## Lock-in+PID Plus {#lock-in-pid-plus}

{% include project-badges.html repo="marceluda/rp_lock-in_pid_plus" site="https://marceluda.github.io/rp_lock-in_pid/Derivated/#lock-in-pid-plus" name="Lock-in+PID Plus" %}

Derivada de [Lock-in+PID H](#lock-in-pid-h). Lock-in con referencia DDS por frecuencia, demodulación en armónicos, referencia externa (ADPLL), PID y control de rampa.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid_plus-2.2.4-24-devbuild.tar.gz" label="Lock-in+PID Plus v2.2.4-24" %} {% include download-badge.html file="lock_in+pid_plus-2.2.4-24-devbuild.zip" label="Lock-in+PID Plus v2.2.4-24" %}
  </div>
</div>

## Lock-in+PID SQ {#lock-in-pid-sq}

{% include project-badges.html repo="marceluda/rp_lock-in_pid_sq" site="https://marceluda.github.io/rp_lock-in_pid/Derivated/#lock-in-pid-sq" name="Lock-in+PID SQ" %}

Versión de Lock-in+PID únicamente con el lock-in cuadrado (rápido).

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid_square-2.0.14-25-devbuild.tar.gz" label="Lock-in+PID SQ v2.0.14-25" %} {% include download-badge.html file="lock_in+pid_square-2.0.14-25-devbuild.zip" label="Lock-in+PID SQ v2.0.14-25" %}
  </div>
</div>

## Lock-in+PID H HF {#lock-in-pid-h-hf}

{% include project-badges.html repo="marceluda/rp_lock-in_pid_h_hf" site="https://marceluda.github.io/rp_lock-in_pid/Derivated/#lock-in-pid-h-hf" name="Lock-in+PID H HF" %}

Variante de Lock-in+PID H que llega hasta 1 MHz.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid_harmonic_hf-2.3.25-31-devbuild.tar.gz" label="Lock-in+PID H HF v2.3.25-31" %} {% include download-badge.html file="lock_in+pid_harmonic_hf-2.3.25-31-devbuild.zip" label="Lock-in+PID H HF v2.3.25-31" %}<br />
  {% include download-badge.html file="lock_in+pid_harmonic_hf-0.3.9-7-devbuild.tar.gz" label="Lock-in+PID H HF v0.3.9-7" %} {% include download-badge.html file="lock_in+pid_harmonic_hf-0.3.9-7-devbuild.zip" label="Lock-in+PID H HF v0.3.9-7" %}
  </div>
</div>

## Lock-in+PID H2 {#lock-in-pid-h2}

{% include project-badges.html repo="marceluda/rp_lock-in_pid_h2" site="https://marceluda.github.io/rp_lock-in_pid/Derivated/#lock-in-pid-h2" name="Lock-in+PID H2" %}

Demoduladores lock-in que comparten un mismo oscilador local, filtros PID y control de lock.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="lock_in+pid_harmonic2-2.4.18-33-devbuild.tar.gz" label="Lock-in+PID H2 v2.4.18-33" %} {% include download-badge.html file="lock_in+pid_harmonic2-2.4.18-33-devbuild.zip" label="Lock-in+PID H2 v2.4.18-33" %}<br />
  {% include download-badge.html file="lock_in+pid_harmonic2-0.4.2-10-devbuild.tar.gz" label="Lock-in+PID H2 v0.4.2-10" %} {% include download-badge.html file="lock_in+pid_harmonic2-0.4.2-10-devbuild.zip" label="Lock-in+PID H2 v0.4.2-10" %}
  </div>
</div>

## Scope++ {#scope-plus}

{% include project-badges.html repo="marceluda/rp_scope_plus" %}

Versión extendida de la aplicación de osciloscopio libre de la comunidad de Red Pitaya, con interfaz mejorada.

- Incluye generador de funciones, filtros PID elementales y osciloscopio.
- Basada en [scope_release-v0.95](https://github.com/RedPitaya/RedPitaya/tree/release-v0.95/apps-free/scope).

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="scope++-1.1.4-8-devbuild.tar.gz" label="Scope++ v1.1.4-8" %} {% include download-badge.html file="scope++-1.1.4-8-devbuild.zip" label="Scope++ v1.1.4-8" %}
  </div>
</div>

## Dummy Simulator {#dummy-simulator}

{% include project-badges.html repo="marceluda/rp_dummy_simulator" %}

Simulador de picos espectrales, para probar barridos y lockeos.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="dummy_simulator-0.1.7-12-devbuild.tar.gz" label="Dummy Simulator v0.1.7-12" %} {% include download-badge.html file="dummy_simulator-0.1.7-12-devbuild.zip" label="Dummy Simulator v0.1.7-12" %}
  </div>
</div>

## Dummy System {#dummy-system}

{% include project-badges.html repo="marceluda/rp_dummy" site="https://marceluda.github.io/rp_dummy/" name="Dummy System" %}

Entorno de desarrollo de aplicaciones para Red Pitaya con fines educativos, basado en Vivado 2015.2.
Está diseñado para simplificar el desarrollo de aplicaciones con entorno web. Permite generar de forma
automatizada una aplicación que contenga:

- El módulo de osciloscopio
- El módulo de generador de funciones
- El módulo de filtros PID
- Un módulo Dummy a ser programado por el usuario, con las entradas y salidas ya programadas
- Una serie de controles web para usar en el diseño FPGA

La creación de proyectos y la programación web y en C está completamente automatizada, dejando
al usuario sólo la tarea del diseño en FPGA.

<div class="download-box">
  <i class="fa fa-download download-icon" aria-hidden="true"></i>
  <div class="download-list">
  {% include download-badge.html file="rp_dummy.zip" label="Dummy System v0.1.0" %}
  </div>
</div>
