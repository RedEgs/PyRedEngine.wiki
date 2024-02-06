
# PyRedEngine

PyRedEngine is a small and performant engine made with pygame used for getting small games up and running quickly with little coding experience, useful for prototyping menu's or simple game mechanics for larger systems like unity or unreal games.

Don't take this project too seriously as this was intended for use with all my mini pygame projects.

## Installation

1. Install the engine from PyPi/Pip

    ```bash
        pip install pyredengine
    ```

2. Locate to the directory where you would like to setup the project.

    ```bash
        pyredengine-newproject
    ```

3. Alternatively, you can clone the template repository, [Here](https://github.com/RedEgs/PyRedEngineTemplate)


4. Open config.json and configure settings for the project.

    ```json
    {
        "app": {
            "settings": {
                "resolution": "1280x720",
                "v-sync": 0,
                "max-fps": 60,
                "window-title-name": "",
                "window-icon-path": "",
                "start-scene": ""
            }
        }
    }
    ```
    
    


