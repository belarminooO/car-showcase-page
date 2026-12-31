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

**Car Showcase Page** is a landing page for a car tuning brand. It presents the cars in a large carousel, the brands that are prepared, some numbers about the company and the limited editions for sale, and it ends with a contact form.

The project was developed from scratch in **2024** for the *Multimedia Content Production (Produção de Conteúdos Multimédia)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**. The goal was to transform a visual idea into a real page, with semantic HTML, a consistent identity and a layout that works on a large screen and on a phone.

Bootstrap provides the grid and the basic components. The identity comes from custom CSS: the clipped edge of the carousel, the diagonal cards, the animated menu button and the section titles.

<div align="center">
  <a href="preview/demo.mp4"><img src="preview/demo.webp" alt="Car Showcase Page: carousel and sections" width="800"></a>
  <br>
  <a href="preview/demo.mp4">Click here to watch/download the video demo »</a>
</div>

> [!NOTE]
> This is a student exercise. It is not an official page and has no connection with Mansory or the car brands shown. Names, logos and pictures belong to their owners.

### Built With

* ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
* ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
* ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Full-width Carousel:** three pictures with captions, controls and a clipped lower edge.

<div align="center">
  <img src="preview/home.png" alt="Home page" width="800">
  <br>
  <em>Home page</em>
</div>

**Brand Cards:** each specialisation has a logo with a diagonal cut and a short description.

<div align="center">
  <img src="preview/specialization.png" alt="Specialization" width="800">
  <br>
  <em>Specialization</em>
</div>

**Company in Numbers:** text and progress bars about the services.

<div align="center">
  <img src="preview/about-us.png" alt="About us" width="800">
  <br>
  <em>About us</em>
</div>

**Cars for Sale:** a gallery of limited editions, aligned in a responsive grid.

<div align="center">
  <img src="preview/cars-for-sale.png" alt="Cars for sale" width="800">
  <br>
  <em>Cars for sale</em>
</div>

**Contact:** form and footer with links to the social networks.

<div align="center">
  <img src="preview/contact.png" alt="Contact and footer" width="800">
  <br>
  <em>Contact and footer</em>
</div>

**Designed for Phones Too:** the menu becomes an animated button, and the cards are placed one below the other.

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="preview/mobile-home.png" alt="Home" width="190"><br><em>Home</em></td>
      <td align="center"><img src="preview/mobile-menu.png" alt="Open menu" width="190"><br><em>Open menu</em></td>
      <td align="center"><img src="preview/mobile-brands.png" alt="Brands" width="190"><br><em>Brands</em></td>
      <td align="center"><img src="preview/mobile-cars.png" alt="Cars" width="190"><br><em>Cars</em></td>
    </tr>
  </table>
</div>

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

| Section | Main techniques |
| --- | --- |
| Navigation | Bootstrap navbar, animated menu button, dropdown |
| Carousel | Bootstrap carousel, `clip-path`, captions |
| Specialization | Flexbox cards with a diagonal cut |
| About us | Grid and progress bars |
| Cars for sale | Responsive card grid |
| Contact | Form and footer |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Bootstrap is a base, not a design:** custom CSS gives the page its own identity.
* **Image weight matters:** the banner pictures were reduced from 7680 to 1920 pixels, so the page opens much faster.
* **Small screens show the problems:** captions and logos that looked good on a computer covered the pictures on a phone, and needed their own rules.
* **Shapes without images:** `clip-path` creates the diagonal cuts with one line of CSS.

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

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/car-showcase-page](https://github.com/belarminooO/car-showcase-page)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* [Bootstrap](https://getbootstrap.com/)
* [MDN Web Docs](https://developer.mozilla.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
