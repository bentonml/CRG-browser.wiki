CoRGi's development began in August 2025 when five Baylor University undergraduate students enrolled in the Department of Computer Science's capstone course. [They were given a project description outlining tasks and deliverables.](https://github.com/user-attachments/files/22871451/project-description.pdf) Future capstone teams may continue this project or one similar to it; this developer documentation is intended for undergraduate students needing to contribute to or extend the functionality of CoRGi.

## Test CoRGi on Your Computer

1. [Download the repository through CoRGi's GitHub page](https://github.com/WesterfieldCRL/CRG-browser/archive/refs/heads/main.zip) or clone it from the command line: ``git clone https://github.com/WesterfieldCRL/CRG-browser.git``

2. Download and install [Docker Desktop, a software application for containerization.](https://www.docker.com/products/docker-desktop)

3. Open Docker Desktop. Near the bottom of the screen, click on the "Terminal" button to open a command line interface.

4. Using the command ``cd``, navigate to the folder with CoRGi's code and the ``docker-compose.yml`` file.

5. Run ``docker compose up --build -d``.

6. In the "Containers" section, click on the link to localhost to view the website.

7. To stop and delete all containers, images, and volumes, run ``docker compose down -v --rmi all --remove-orphans``.

8. To make changes to CoRGi, modify the files locally and then repeat steps #5 through #7.

This workflow is slow. If you only want to edit the front end, use ``docker compose up backend db --build -d`` to execute the backend code. Then, run the following commands:

```
cd frontend
npm install
npm run dev
```
You will also need to change the ``apiUrl`` in ``next.config.js`` from ``'http://backend:8000'`` to ``'http://localhost:8000'``

CoRGi's files are organized into three main categories, aside from files related to metadata and Docker: ``backend``, ``database``, and ``frontend``.

## ``/backend``

CoRGi uses the Python framework FastAPI, along with SQLAlchemy. The directory ``/backend/app`` contains three relevant Python files: ``utils.py``, ``main.py``, and ``models.py``. The file ``utils.py`` prepares the database for asynchronous connections. The file ``models.py`` defines CoRGi's database schema with SQLAlchemy classes. The file ``main.py`` organizes API endpoints with routers and defines asynchronous functions for loading CSV data into the database.

The ``/backend`` directory contains two directories: ``/backend/data`` and ``/backend/routers``. The ``data`` directory houses the CSV data files prepared by the bioinformatics students on CoRGi's development team. The ``routers`` directory contains Python files that define asynchronous functions for retrieving data from the database.

All of the files in the ``/backend/routers`` directory are named based on what table in the database they are interacting with.
The only exception is the regulatory elements file which contains any functions pertaining to the Variants, TranscriptionFactorBindingSites or the EnhancersPromoters table.

## ``/database``

CoRGi uses PostgreSQL. The file ``/database/database.sql`` is an SQL script that creates a relational database schema with six tables. It also includes foreign key relationships to reduce memory overhead.

<img width="1000" height="500" alt="Untitled Diagram_2025-11-10T02_10_37 270Z" src="https://github.com/user-attachments/assets/039867c8-9032-4fae-a2ff-4a55f59af26a" />


## ``/frontend``

CoRGi uses TypeScript and Next.js.

## Overlap Statistics

To reproduce the CSV file with overlap statistics, please use [this interactive Python notebook.](https://github.com/user-attachments/files/23593404/Finalized_Overlap.ipynb) This notebook was developed with Google Colab. It takes BED files as input.

## Data: TFBS, Enhancers, Promoters, and Variants

For those interested in investigating overlaps and regulatory elements further, you may access two CSV files:
* [Enhancers_And_Promoters.csv](https://github.com/user-attachments/files/23638619/Enhancers_And_Promoters.csv)
* [Transcription_Factor_Binding_Sites.csv](https://github.com/user-attachments/files/23638620/Transcription_Factor_Binding_Sites.csv)

You may also access a TSV file for variant data:
* [Variants.tsv](https://github.com/user-attachments/files/23638639/Variants.tsv)
