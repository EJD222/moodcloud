<a id="readme-top"></a>

<div align="center">
  <h1>MoodCloud</h1>
  <p>A web app that tells whether a piece of text sounds positive, negative or neutral.</p>

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
</div>

## Table of Contents

- [About](#about-the-project)
- [Built With](#built-with)
- [Getting Started](#getting-started)
- [Team](#team)
- [Acknowledgments](#acknowledgments)
- [Copyright](#copyright)

## About The Project

- **Analyze** typed text or a TXT, DOCX or PDF file (up to 2 MB). You can also dictate text with your microphone.
- **See why:** positive words are highlighted in green and negative words in red, with a score
- **History:** signed-in users can view and delete past analyses

The score is the number of positive words minus the number of negative words, using an opinion word list.

## Built With

| Area | Technology |
| --- | --- |
| Backend | PHP 8.2, Laravel 11 |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Database | MySQL |
| File storage | Azure Blob Storage |
| File reading | PhpWord, PdfParser |

## Getting Started

You need PHP 8.2 or newer, Composer, Node.js, MySQL and an Azure Storage account for file uploads.

1. Clone the repository and install the packages.

   ```sh
   git clone https://github.com/EJD222/moodcloud.git
   cd moodcloud
   composer install
   npm install
   ```

2. Copy `.env.example` to `.env`, then set your database and Azure Storage settings.
3. Prepare the app and run it.

   ```sh
   php artisan key:generate
   php artisan migrate
   npm run build
   php artisan serve
   ```

## Team

- Elmalia Jane S. Diaz ([@EJD222](https://github.com/EJD222)), Back-End Developer and DevOps (Azure)
- Kristine Angeli B. Basilio ([@tinebasilio](https://github.com/tinebasilio)), Front-End Developer
- Paul Trustan S. Yumang, Back-End Developer

## Acknowledgments

- Opinion Lexicon by Minqing Hu and Bing Liu, from "Mining and Summarizing Customer Reviews"

## Copyright

Copyright © Elmalia Jane S. Diaz and collaborators. All rights reserved. Please don't copy, reuse or redistribute this project without permission. The opinion lexicon and third-party libraries belong to their respective owners.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
