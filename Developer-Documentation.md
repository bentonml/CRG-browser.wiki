CoRGi's development began in August 2025 when five Baylor University undergraduate students enrolled in the Department of Computer Science's capstone course. [They were given a project description outlining tasks and deliverables.](https://github.com/user-attachments/files/22871451/project-description.pdf) Future capstone teams may continue this project or one similar to it; this developer documentation is intended for undergraduate students needing to contribute to or extend the functionality of CoRGi.

# Getting Started: How to locally test CoRGi

1. [Download the repository through CoRGi's GitHub page](https://github.com/WesterfieldCRL/CRG-browser/archive/refs/heads/main.zip) or clone it from the command line: ``git clone https://github.com/WesterfieldCRL/CRG-browser.git``

2. Download and install [Docker Desktop, a software application for containerization.](https://www.docker.com/products/docker-desktop)

3. Open Docker Desktop. Near the bottom of the screen, click on the "Terminal" button to open a command line interface.

4. Using the command ``cd``, navigate to the folder with CoRGi's code and the ``docker-compose.yml`` file.

5. Run ``docker compose up --build -d``.