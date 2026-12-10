---
icon: fas fa-info-circle
order: 4
---


<style>
  .hof-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.15rem;
    margin: 1.75rem 0 2rem;
  }

  .hof-card {
    display: flex;
    flex-direction: column;
    background: var(--card-bg, #121c2d);
    border: 1px solid var(--main-border-color, #24334d);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 6px 20px rgb(0 0 0 / 35%);
    transition: border-color 0.25s ease, transform 0.25s ease, box-shadow 0.25s ease;
  }

  .hof-card--wide {
    grid-column: 1 / -1;
  }

  .hof-card:hover {
    border-color: rgb(56 189 248 / 55%);
    transform: translateY(-3px);
    box-shadow: 0 12px 28px rgb(0 0 0 / 55%), 0 0 16px rgb(56 189 248 / 16%);
  }

  .hof-media {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0.9rem;
    background: radial-gradient(circle at center, #0e1726 0%, #080e18 100%);
    aspect-ratio: 4 / 4.7;
    overflow: hidden;
  }

  .hof-card--wide .hof-media {
    aspect-ratio: auto;
    padding: 1rem 1.15rem;
  }

  .hof-zoom {
    position: absolute;
    top: 0.6rem;
    right: 0.6rem;
    z-index: 2;
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.25rem 0.55rem;
    border-radius: 999px;
    font-size: 0.72rem;
    font-weight: 600;
    color: #cbd5e1;
    background: rgb(14 22 36 / 82%);
    border: 1px solid rgb(56 189 248 / 28%);
    backdrop-filter: blur(6px);
    pointer-events: none;
    opacity: 0.8;
    transition: opacity 0.25s ease, color 0.25s ease, border-color 0.25s ease;
  }

  .hof-card:hover .hof-zoom {
    opacity: 1;
    color: #38bdf8;
    border-color: rgb(56 189 248 / 65%);
  }

  #main-wrapper .content .hof-grid .hof-card a.popup {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
    margin: 0;
    border-bottom: none;
    background: transparent;
    cursor: zoom-in;
  }

  #main-wrapper .content .hof-grid .hof-card a.popup img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    border: none;
    border-radius: 8px;
    box-shadow: none;
    transition: transform 0.3s ease;
  }

  #main-wrapper .content .hof-grid .hof-card--wide a.popup img {
    height: auto;
    max-height: 360px;
  }

  .hof-card:hover a.popup img {
    transform: scale(1.02);
  }

  .hof-caption {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    padding: 0.65rem 0.95rem;
    border-top: 1px solid var(--main-border-color, #24334d);
    background: var(--card-header-bg, #162235);
    font-size: 0.84rem;
    line-height: 1.3;
  }

  .hof-caption strong {
    color: var(--heading-color, #f1f5f9);
    font-weight: 700;
  }

  .hof-caption span {
    color: var(--text-muted-color, #8ca0bf);
    font-size: 0.78rem;
  }

  @media (max-width: 992px) {
    .hof-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 576px) {
    .hof-grid {
      grid-template-columns: 1fr;
    }

    .hof-media {
      aspect-ratio: 4 / 4.2;
    }
  }
</style>

I'm **Kirolos Moheb** (`d0natel00`), a security researcher and bug bounty hunter focused on offensive application security and vulnerability research.

This blog serves as a technical archive for the security community—covering real-world vulnerability write-ups, bug bounty findings, CTF walkthroughs, and practical exploitation methodologies.

## Connect & Profiles

- **HackerOne:** [hackerone.com/0xh1jack](https://hackerone.com/0xh1jack?type=user)
- **Medium:** [d0natel00.medium.com](https://d0natel00.medium.com/)
- **Email:** [contact.me.kiro@gmail.com](mailto:contact.me.kiro@gmail.com)

## Acknowledgements

Got bugs in These Companies :

- [**Mars**](https://mars.com)
- [**Luminor Bank**](https://luminor.ee)
- [**Abbott**](https://abbott.com)
- [**Xygeni**](https://xygeni.io/)

<div class="hof-grid">
  <figure class="hof-card mb-0">
    <div class="hof-media">
      <span class="hof-zoom" aria-hidden="true"><i class="fas fa-expand-alt"></i> Zoom</span>
      <img src="{{ '/assets/img/about/mars2.png' | relative_url }}" alt="Mars Security Acknowledgement">
    </div>
    <figcaption class="hof-caption">
      <strong>Mars</strong>
    </figcaption>
  </figure>

  <figure class="hof-card mb-0">
    <div class="hof-media">
      <span class="hof-zoom" aria-hidden="true"><i class="fas fa-expand-alt"></i> Zoom</span>
      <img src="{{ '/assets/img/about/mars1.png' | relative_url }}" alt="Mars Hall of Fame">
    </div>
    <figcaption class="hof-caption">
      <strong>Mars</strong>
    </figcaption>
  </figure>

  <figure class="hof-card mb-0">
    <div class="hof-media">
      <span class="hof-zoom" aria-hidden="true"><i class="fas fa-expand-alt"></i> Zoom</span>
      <img src="{{ '/assets/img/about/luminor1.png' | relative_url }}" alt="Luminor Bank Security Acknowledgement">
    </div>
    <figcaption class="hof-caption">
      <strong>Luminor Bank</strong>
    </figcaption>
  </figure>

  <figure class="hof-card hof-card--wide mb-0">
    <div class="hof-media">
      <span class="hof-zoom" aria-hidden="true"><i class="fas fa-expand-alt"></i> Zoom</span>
      <img src="{{ '/assets/img/about/abbott.png' | relative_url }}" alt="Abbott Security Acknowledgement">
    </div>
    <figcaption class="hof-caption">
      <strong>Abbott</strong>
    </figcaption>
  </figure>

  <figure class="hof-card hof-card--wide mb-0">
    <div class="hof-media">
      <span class="hof-zoom" aria-hidden="true"><i class="fas fa-expand-alt"></i> Zoom</span>
      <img src="{{ '/assets/img/about/xygeni.png' | relative_url }}" alt="Xygeni Security Acknowledgement">
    </div>
    <figcaption class="hof-caption">
      <strong>Xygeni</strong>
    </figcaption>
  </figure>
</div>