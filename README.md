<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">Car Showcase Page</h3>

  <p align="center">
    A responsive page that presents tuned cars, made with HTML, CSS and Bootstrap
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/car-showcase-page/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/car-showcase-page/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

<div align="center">
  <img src="preview/home.png" alt="Home page" width="800">
  <br>
  <em>Home page</em>
</div>

This repository contains **Car Showcase Page**, an academic project developed from scratch in **2024** for the *Multimedia Content Production (Produção de Conteúdos Multimédia)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**.

The primary goal of this project is to build a complete responsive page from a visual idea, with semantic HTML and custom CSS on top of Bootstrap.

> [!NOTE]
> This is a student exercise. It is not an official page and has no connection with Mansory or the car brands shown. Names, logos and pictures belong to their owners.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Built With

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Full-width Carousel:** three pictures with captions and a clipped lower edge.

**Responsive Navigation:** the menu becomes an animated button on small screens.

**Content Sections:** specialisations, statistics with progress bars and cars for sale.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ARCHITECTURE -->
## Architecture

```mermaid
flowchart TD
    N[Navigation] --> C[Carousel]
    C --> S[Specialization]
    S --> A[About us]
    A --> F[Cars for sale]
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Bootstrap is a base, not a design:** custom CSS gives the page its own identity.
* **Image weight matters:** the banner pictures were reduced from 7680 to 1920 pixels, so the page opens much faster.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* A modern browser
* Python 3, to serve the files

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/car-showcase-page.git
   cd car-showcase-page
   ```
2. Start a local server
   ```bash
   python3 -m http.server 8000 --bind 127.0.0.1
   ```
3. Open `http://localhost:8000` in the browser.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Use the menu to go to each section and resize the window to see the layout change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate - [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/) - [GitHub Profile](https://github.com/belarminooO)

Project Link: [https://github.com/belarminooO/car-showcase-page](https://github.com/belarminooO/car-showcase-page)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* [Bootstrap](https://getbootstrap.com/)
* [MDN Web Docs](https://developer.mozilla.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
