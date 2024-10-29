# User Guide

If you are looking for usage, click [here](#usage)

## I. Layout overview

![layout](https://github.com/user-attachments/assets/784725be-813c-41d0-ac68-ae424275ae12)

1. **Window title**: shows basic information about the app's current state, like the version and the currently loaded configuration. If it says "APP CORRUPTED" it won't work as expected and you need to download it again.

2. [**Menu Bar**](#menubar): holds application settings and some other useful information like link to the HP Bingo website and bug reporting options

3. **Board info panel**: contains information about the currently loaded board (like the generator and goal list version, card type, and seed) and the progress. The required amount of goals can be set on the *Comparison Mode* option

4. **State managing buttons**: provide options to manage the board and the progress (they are disabled by default but will be enabled once a board is loaded)
    - ***Save State***: saves the current state of the board. *Recommended to use when the player triggers an autosave or uses a save book*
    - ***Load Saved State***: loads the saved state and rolls the progress back to that state. Without a savestate, it'll reset the board. *Recommended to use when the player faints or restarts the game*
    - ***Clear Saved State***: resets the saved state to default. *Recommended to use __only__ after an accidental save because until the next save, loading a savestate would reset the board*
    - ***Reset Board***: clears the saved state and resets the board. *Caution is advisory. This action cannot be undone and the progress will be lost*
    - ***Copy to Clipboard***: Copies those pinned goals' current state that requires more than 1 criterium to be completed to the clipboard in a *(current amount) / (required amount) (goal name)* format

5. [**Board View**](#boardview): contains the board itself and shows the goals once a board is loaded

<h2 name="menubar">II. Menu Bar</h2>

- **New Board**

    Shows the board configuration dialog to configure a new board. (If you want to use the app without a pre-generated seed, you can generate one by clicking the dice button.)  
    *Note: currently, the supported card types are __Normal__, __Short__, and __Blackout__*

    ![newboardconfig](https://github.com/user-attachments/assets/193b81ac-a24b-4a5b-b2b8-098e1efd4079)

- **Comparison Mode**

    ![comparisonmode](https://github.com/user-attachments/assets/2a937f3b-49bc-43d9-8a18-abb0b14964d7)

    Sets the progress comparison mode (which will also set the required goals on the board info panel accordingly) as follows:
        
    - Single [1]: sets the comparison mode to Single Bingo, hence the winning condition will be one line of goals either horizontally, vertically or diagonally
    - Double [2]: sets the comparison mode to Double Bingo, the winning condition will be two lines of goals
    - Triple [3]: sets the comparison mode to Triple Bingo, three lines of goals will be required to complete the board
    - Blackout (Singleplayer) [25 for a 5x5 board]: sets the comparison mode to Singleplayer Blackout Bingo, the player needs to complete all of the goals to win
    - Blackout (Race) [13 for a 5x5 board]: sets the comparison mode to Blackout Bingo, 50% (rounded to the smallest greater integral) of the goals must be completed to win

    Upon completing a board, the background of the progress panel will turn green.

- **Bingo Website**: Opens the HP Bingo website in the default browser

- **Reload Config**

    ![reloadconfig](https://github.com/user-attachments/assets/729a87de-974b-4673-88b4-46761f177c74)

    Shows the list of the currently available config files. By clicking one of them, the corresponding file will be (re)loaded.

- **Help**

    ![help](https://github.com/user-attachments/assets/af194001-4010-46c8-8116-db30df513fa9)

    - User Manual: opened this guide in the default browser
    - Experiencing issues?: shows the bug reporting window

<h2 name="boardview">III. Board View</h2>

![boardview](https://github.com/user-attachments/assets/c1453781-ca54-4d1f-a9d2-eb6b5896fdff)

After generating a board, the view will be populated with goals. Each goal has 3 different states:

- **Default**

    ![goalstate1](https://github.com/user-attachments/assets/2e3c110c-103f-4b97-9cee-f20b81a62d44)

- **In Progress** (the player started to collect the requirements but hasn't completed it yet)

    ![goalstate2](https://github.com/user-attachments/assets/3a3acf1a-93b0-4bb4-a0e9-2052a7b7fdd9)

- **Completed**

    ![goalstate3](https://github.com/user-attachments/assets/b44916cb-1243-4bc0-baf3-bfb758bd7638)

The goals' progress can be incremented or decremented by 1 using the +1 and -1 buttons respectively. Moreover, it is possible to pin (or star) the goals by right-clicking them, like in Bingosync.

When the board is completed, the Progress panel turns green to indicate the match is finished.