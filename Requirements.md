### 1. System Requirements

1.1. The name of the platform shall be “Muse”.

1.2. The system shall work as a web application.

1.3. The system shall have a UI.

1.4. The system shall read the music from a musicxml file.

1.5. The system shall create a list representing the melody.

1.6. The system shall create a network in each iteration that represents the
melodies read from the musicxml file.

1.7. The vertices and edges in the network shall be labeled.

1.8. The labels in the graph shall be formatted to show the tone and the length.
(e.g F#5/1, E3/0.25, R/0.5, etc.)

1.9. The next note shall be decided by the weight of the outgoing edges of the
node the system is on.

1.10. The selection of the next node shall be done using probability, not the
absolute weights of the outgoing edges.

1.11. The generated melody shall be a single voice melody with no harmony.

1.12. A generative algorithm shall be used to personalize the melodies after each
iteration.

### 2. Requirements concerning the UI

2.1. The landing page shall contain a description of the system and how to use it.

2.2. The user shall choose one among 4 musical styles: western classical,
western romantic, jazz, modern pop/rock.

2.3. The user shall see 5 generated melodies for each iteration.

2.4. The generated melodies shall be played with a simple tone, without any
effects and added harmony.

2.5. The user shall rate each melody from 1 to 10 in each iteration.

2.6. The user shall see the network created in each iteration.

2.7. The user shall be able to download any melody generated.

2.8. The user shall be notified if any errors rise during the execution, and shall be
directed to the home screen.

### 3. Non-Functional Requirements

3.1. Each iteration shall not take more than 10 seconds.

3.2. The system shall be able to run on Chrome and Firefox.
