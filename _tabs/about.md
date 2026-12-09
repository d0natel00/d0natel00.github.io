---
icon: fas fa-info-circle
order: 4
---


<style>
  .hof-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
    margin: 2rem 0;
  }

  .hof-card {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 220px;
    padding: 12px;
    background: var(--card-bg);
    border: 1px solid var(--main-border-color);
    border-radius: 10px;
    overflow: hidden;
    transition: border-color 0.25s ease, transform 0.25s ease, box-shadow 0.25s ease;
  }

  .hof-card:hover {
    border-color: rgb(255 59 71 / 55%);
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgb(0 0 0 / 45%), 0 0 12px rgb(255 59 71 / 18%);
  }

  .hof-card img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    border-radius: 6px;
  }

  @media (max-width: 768px) {
    .hof-grid {
      grid-template-columns: 1fr;
    }

    .hof-card {
      height: 200px;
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
  <div class="hof-card">
    <img src="{{ '/assets/img/about/mars2.png' | relative_url }}" alt="Mars Security Acknowledgement">
  </div>
  <div class="hof-card">
    <img src="{{ '/assets/img/about/mars1.png' | relative_url }}" alt="Mars Hall of Fame">
  </div>
  <div class="hof-card">
    <img src="{{ '/assets/img/about/luminor1.png' | relative_url }}" alt="Luminor Bank Security Acknowledgement">
  </div>
  <div class="hof-card">
    <img src="{{ '/assets/img/about/abbott.png' | relative_url }}" alt="Abbott Security Acknowledgement">
  </div>
  <div class="hof-card">
    <img src="{{ '/assets/img/about/xygeni.png' | relative_url }}" alt="Xygeni Security Acknowledgement">
  </div>
</div>