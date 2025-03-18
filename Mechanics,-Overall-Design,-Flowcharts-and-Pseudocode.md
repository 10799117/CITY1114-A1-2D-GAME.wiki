# Overall Design

After researching and analysis of the simulation/cosy game market I've decided to create a fantastical cosy game environment called Woodland Witch.
This game follows the player as a young apprentice witch, finding her way within the world and evolving her talents as a potion maker and witch. 
She receives help from her familiar, a cat called cinder who gives the player advice on what to do and where to go. 

Realistically within the time I have to complete this assignment I want to have functional player movement, A day/night cycle, A working NPC and functional UI as my mechanics, along with a game space that fits the theme by having it be a small woodland area/farm area similar to what's seen in Stardew Valley or Fields of Mistria.


# Game Mechanics

## Functional Movement

In order to incorporate the player movement I need functional colliders and a working player movement script. I created a flowchart and pseudocode for this to get a better idea of what needs to be created. 

### Movement Flowchart

![playermovement drawio](https://github.com/user-attachments/assets/db63ce50-a75f-4b70-bbc8-38ba98ee0062)

### Movement Pseudocode

START PlayerMovement Script

DECLARE variables:
  moveSpeed (speed of movement)
  isMoving (whether the player is moving)
  input (player movement input)
  animator (handles animations)
  solidObjectsLayer (layer for obstacles)

FUNCTION Awake()
    GET animator
END FUNCTION

FUNCTION Update()
    IF player is not moving THEN
        GET input (horizontal and vertical)

        IF input is horizontal ONLY THEN
            RESET vertical input
        END IF

        IF input is not zero (player wants to move) THEN
            SET animation direction

            SET target position based on input

            IF target is walkable THEN
                MOVE player to target
            END IF
        END IF
    END IF

    UPDATE animation (isMoving)
END FUNCTION

FUNCTION Move(target position)
    SET isMoving to true

    WHILE player hasn't reached target
        MOVE towards target
        WAIT for next frame
    END WHILE

    SET player position to target
    SET isMoving to false
END FUNCTION

FUNCTION IsWalkable(target position)
    IF there's an obstacle at target THEN
        RETURN false
    ELSE
        RETURN true
END FUNCTION

END PlayerMovement Script


***



## Working NPC

The npc will need to be a sprite with a dialogue script attached to it that allows for UI elements to appear and function when a key is pressed.

### NPC Flowchart
![NPC drawio (2)](https://github.com/user-attachments/assets/a1ff93ed-977a-4e63-8c7e-fa61d0fe9135)

### NPC Pseudocode

START NPC Script

DECLARE variables:
  dialoguePanel (UI panel for text)
  dialogueText (UI text for dialogue)
  dialogue (list of dialogue lines)
  index (current line of dialogue)
  contButton (button to continue)
  wordSpeed (speed of typing)
  playerIsClose (whether player is near NPC)

FUNCTION Update()
    IF space is pressed and player is close THEN
        IF dialoguePanel is visible THEN
            CLEAR text
        ELSE
            SHOW dialoguePanel
            START typing text
        END IF
    END IF

    IF text is finished THEN
        SHOW continue button
    END IF
END FUNCTION

FUNCTION clearText()
    CLEAR dialogue text
    RESET index to 0
    HIDE dialoguePanel
END FUNCTION

FUNCTION typing()
    FOR each letter in current dialogue
        ADD letter to text
        WAIT for wordSpeed
    END FOR
END FUNCTION

FUNCTION nextLine()
    HIDE continue button

    IF there is more dialogue THEN
        MOVE to next line
        CLEAR text
        START typing next line
    ELSE
        CLEAR all text
    END IF
END FUNCTION

FUNCTION OnTriggerEnter(other)
    IF other is player THEN
        SET playerIsClose to true
    END IF
END FUNCTION

FUNCTION OnTriggerExit(other)
    IF other is player THEN
        SET playerIsClose to false
        CLEAR text
    END IF
END FUNCTION

END NPC Script


***


## Day/Night Cycle


### Day/Night Cycle Flowchart
![DayNightCycle drawio](https://github.com/user-attachments/assets/8c1cfe40-08e0-4aa3-896b-db10b706fb94)


### Day/Night Cycle Pseudocode
START DayNightScript

DECLARE variables:
  timeDisplay (shows time on screen)
  dayDisplay (shows current day on screen)
  ppv (controls visual effects)
  tick (how fast time passes)
  seconds, mins, hours, days (track the time)

SET days = 1

FUNCTION Start()
    GET ppv from the game object
END FUNCTION

FUNCTION FixedUpdate()
    CALL UpdateTime()
    CALL ShowTime()
END FUNCTION

FUNCTION UpdateTime()
    ADD tick to seconds

    IF seconds >= 60 THEN
        RESET seconds
        ADD 1 to mins
    END IF

    IF mins >= 60 THEN
        RESET mins
        ADD 1 to hours
    END IF

    IF hours >= 24 THEN
        RESET hours
        ADD 1 to days
    END IF

    CALL AdjustPPV()
END FUNCTION

FUNCTION AdjustPPV()
    IF hours is between 21 and 22 THEN
        CHANGE ppv based on minutes
    END IF

    IF hours is between 6 and 7 THEN
        CHANGE ppv in opposite way based on minutes
    END IF
END FUNCTION

FUNCTION ShowTime()
    UPDATE timeDisplay with hours and minutes
    UPDATE dayDisplay with current day number
END FUNCTION

END DayNightScript


***


UI Development

### Main Menu Flowchart
![Menu drawio](https://github.com/user-attachments/assets/17bfb8f1-b574-47cc-89de-35c1e647ed0e)

### Main Menu Pseudocode
START MainMenu Script

FUNCTION PlayGame()
    LOAD the "BaseLevel" scene
END FUNCTION

FUNCTION QuitGame()
    CLOSE the game
END FUNCTION

END MainMenu Script


### Pause Menu Flowchart
![Pause drawio](https://github.com/user-attachments/assets/b2f5f4a8-5213-496b-8e1c-6ec877c46837)


### Pause Menu Pseudocode

START PauseMenu Script

DECLARE variables:
  pauseMenu (UI panel for pause)

FUNCTION Pause()
    SHOW pause menu
    STOP the game
END FUNCTION

FUNCTION Home()
    GO to Main Menu
    RESUME the game
END FUNCTION

FUNCTION Resume()
    HIDE pause menu
    RESUME the game
END FUNCTION

FUNCTION Restart()
    RESTART current scene
    RESUME the game
END FUNCTION

END PauseMenu Script

***
