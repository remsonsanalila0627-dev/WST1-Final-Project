# WST1-Final-Project
Final Website Project for WST1
DigiVerse — Digimon Wiki
DigiVerse is a fan-made Digimon wiki built with PHP, HTML, and CSS. It includes pages for Digimon, human characters, anime series, history, adventures, and other Digimon-related topics.
Fan project: Digimon and its related characters and artwork belong to their respective rights holders. This project is not affiliated with or endorsed by them.

Features
- Browse Digimon information and individual Digimon detail pages.
- View human characters separately from their partner Digimon.
- Explore anime series and other Digimon-related sections.
- Responsive layout for desktop and smaller screens.
- Digimon data and artwork loaded from the Digi-API.
- API response caching and local image fallbacks to help avoid blank cards when a remote image or API request fails.
Requirements
- Windows, macOS, or Linux.
- XAMPP (Apache and PHP) or another PHP-enabled web server.
- An internet connection for fresh Digimon API data and remote artwork.
- PHP cURL is recommended. If cURL is unavailable, the project can use PHP's URL file-access support when enabled (allow_url_fopen).
No database or Composer installation is required for the current version.
Download and run with XAMPP (Windows)
1. Download the project from GitHub:
   - Open this repository on GitHub.
   - Click the green Code button.
   - Choose Download ZIP.
2. Extract the downloaded ZIP file.
3. Open the extracted project and locate the folder named digimon-wiki.
4. Copy the entire digimon-wiki folder into your XAMPP htdocs folder. The usual location is:
