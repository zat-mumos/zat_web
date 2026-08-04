---
title: "Scenarios"
weight: 1
bookCollapseSection: true
---

# Scenarios

# 4. Language Learning Game scenario

The Language Learning Game scenario is designed to help users learn German through interactive gameplay. It integrates a web-based front end, ROS2 nodes, and backend services (RAG) to deliver an interactive language learning experience.

The repository includes two web pages:
- **Game Interface** – A gameplay page where students answer German language questions.
- **Control Panel** – A web-based dashboard that allows teachers to manage and monitor learning activities.

In this section, we will cover the installation process, required dependencies, and the steps needed to set up and run the complete Language Learning Game.

### 4.1 Abstract structure of the pipeline
{{<figure src="/images/pipeline.png" alt="Components: pipeline">}}

The figure above illustrates the high-level architecture of the Language Learning Game pipeline and the interaction between its main components.

The system requires one or two **Intel RealSense** to capture visual data from the learner during gameplay. This data is processed by the **Machine Learning (ML) pipeline**, which is responsible for estimating the user's engagement level.

The different software components communicate through **ROS2**, which acts as the central middleware of the system. Since the web-based applications communicate using HTTP, a proxy service **zat_servers** is used to bridge communication between the ROS 2 ecosystem and the HTTP-based frontend services. 

### 4.2 Setup and Installation

The steps to set up the workspace and the install the dependencies and building the workspace is mentioned in the games page in pipeline section.

>Note
<br>
>ROS2 packages such as *zat_rag*, *zat_servers* and *zat_perception*, require additional package-specific dependencies. Be sure to install these by following the installation instructions provided in each package's documentation within the pipeline.

### 4.3 Building the workspace

The steps required to build and source the workspace are provided in the games page in pipeline section. Follow the instructions provided there to complete the build process.

>**Important**
<br>
>**Before running the pipeline, ensure that all listed ROS 2 packages in the Game Pipeline have their package-specific dependencies installed. Refer to each package's documentation for the required installation steps.**

### 4.4 Runing the Pipeline

After setting up and building the workspace, follow the steps below to run the complete language learning game pipeline.

---
1. Navigate to the workspace and source the ROS 2 environment:
    ```
    cd zat_ws
    source install/setup.bash
    ```
2. To run the HTTP server

    ```
    cd zat_ws/src/zat_servers/zat_http_server/src
    python -m zat_http_server.app
    ```
3. To launch the RealSense camera:
    ```
    ros2 launch realsense2_camera rs_launch.py camera_name:=<camera_name> serial_no:=<camera_id>
    ```
    example:
    ```
    ros2 launch realsense2_camera rs_launch.py camera_name:=cam_1 serial_no:=_234222303363
    ```

4. To run all the ROS2 components in the pipeline with **zat_launcher** use the bellow command:
    ```
    cd zat_ws
    ros2 launch zat_launcher camera_sensor_launch.py
    ```

5. To run the user interface:
    For the control panel: 

    ```
    cd zat_ws/src/zat_user_interface/control_panel
    npm start
    ```
    For the  student user interface:

    ```
    cd zat_ws/src/zat_user_interface/language_learning
    npm start
    ```
Once all components are running, the pipeline is fully operational. Students can interact with the game through the browser interface, while teachers monitor and manage sessions through the control panel.

#### 4.5 Using the UI

Once the pipeline is running, the game launches automatically in the browser. The teacher manages the game through the Control Panel, while students interact with the game interface.

{{<figure src="/images/home_page.png" alt="Components: home_page.png">}}
When the application starts, the teacher is presented with the home page.

{{<figure src="/images/select_control.png" alt="Components: select_control.png">}}
Select the *control* tab highlighted in the above image to go to the teacher's control panel

{{<figure src="/images/control_panel.png" alt="Components: control_panel.png">}}
This image shows the control panel which the teacher can use to select the question list for the students, monitor the student's progress and score and also start, restart, and manage the game.

{{<figure src="/images/quiz_select.png" alt="Components: quiz_select.png">}}
Select the *Question List*  drop down button to select the question list the student has to play with.

{{<figure src="/images/select_question.png" alt="Components: select_question.png">}}
The example above shows Quiz Question List A being selected.

{{<figure src="/images/quiz_selected.png" alt="Components: quiz_selected.png">}}
The above images shows the page after selecting a question list. It displays the state of the game (currently idle as the start game has not been selected yet). The first question has also been shown. The image also shows the current status in the bottom "List selected quiz question a"

{{<figure src="/images/start_button_pressed.png" alt="Components: start_button_pressed.png">}}
Click the Start button to begin the game.

{{<figure src="/images/language_learning_before_start.png" alt="Components: language_learning_before_start.png">}}
Before the teacher starts the game, the student interface displays a blank waiting screen.

{{<figure src="/images/language_learing_game_started.png" alt="Components: language_learing_game_started.png">}}
Once the game starts, students see the current question along with the available answer options.

{{<figure src="/images/selection_of_answer.png" alt="Components: selection_of_answer.png">}}
Students select the answer they believe is correct.

{{<figure src="/images/after_selecting_answer.png" alt="Components: after_selecting_answer.png">}}
Based on the answer selected the the points will be updated in the controller page and the next question will be shown.

{{<figure src="/images/language_completed.png" alt="Components: language_completed.png">}}
After all the questions are answered by the students, the game will end and display their final score

{{<figure src="/images/controller_game_selected.png" alt="Components: controller_game_selected.png">}}
The teacher's control panel displays the final score after the student completes the quiz. From here, the teacher can click Restart to reset the game and begin a new session.