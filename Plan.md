# Project-description
The GeoQuiz will be an interactive game where players must quickly click on a specified region on a map. During each round, the player’s cursor movements and clicks will be recorded, allowing full playback of the attempt to review performance and learn from mistakes. The game will also provide analytics such as reaction time and accuracy/efficiency. Additionally, a training mode will be included to let players practice and improve their skills.


# Goals
* Portfolio piece
* Fun to use
* Analytics
* Learn new Technologies
* No perfectionism
* timely completion


# Tech-Stack
- **Backend:** Node.js (Express), Prisma, SQLite  
- **Frontend:** React, Leaflet  
- **API:** OpenAPI (Swagger-Spec)

# Minimal viable product (MVP)
- creatable map
- Selectable map
- Playable game
  - Start / Stop
  - Regions as buttons
- Replay mode


# UML-Classdiagram
<img alt="image" src="https://github.com/user-attachments/assets/3060660e-97dc-4998-a0f4-165619edfc64" />


# UI-Layout
- main
<img width="1682" height="1080" alt="GeoquizSItes_main" src="https://github.com/user-attachments/assets/2b4d6b17-31dd-4ef8-9b3b-ecdd2ee9d9c5" />

- create
<img width="1682" height="1080" alt="GeoquizSItes_create" src="https://github.com/user-attachments/assets/22f0c696-faa5-4c9e-810c-bd56773acc1f" />


- game
<img width="1682" height="1080" alt="GeoquizSItes_game" src="https://github.com/user-attachments/assets/5bd6c933-cb65-495f-8879-8bd511b6f116" />


- playback
- history


# Avoid (from habitTracker v1)
* Not enough initial planning
* Plan mappers and type safety from the start and stick to it
* Don't spaghetti code tsx
* Separate CSS in own file
* Plan react components/prop drilling
* Design and document APIs first
* use ORM