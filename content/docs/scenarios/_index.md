---
title: "Scenarios"
weight: 1
bookCollapseSection: false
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

For more information on running the pipeline for this scenario, refer to Section **<< Link to Camera Pipeline >>** 

Once all components are running, the pipeline is fully operational. Students can interact with the game through the browser interface, while teachers monitor and manage sessions through the control panel.

#### 4.5 Using the UI

Once the pipeline is running, the game launches automatically in the browser. The teacher manages the game through the Control Panel, while students interact with the game interface. Instructions to navigate the UI for the teachers and students are mentioned below.


{{<figure src="/images/home_page.png" alt="Components: home_page.png">}}
When the application starts, the teacher is presented with the home page.

<br>

{{<figure src="/images/select_control.png" alt="Components: select_control.png">}}
Select the *control* tab highlighted in the above image to go to the teacher's control panel

<br>

{{<figure src="/images/control_panel.png" alt="Components: control_panel.png">}}
This image shows the control panel which the teacher can use, to select the question list for the students and monitor the student's progress. It also displays the current score of the student. Additionally, the teacher can use the control panel to start, restart, and manage the game.

<br>

{{<figure src="/images/quiz_select.png" alt="Components: quiz_select.png">}}
Click on the drop-down *Question List* button to select the question list the student has to play with.

<br>

{{<figure src="/images/select_question.png" alt="Components: select_question.png">}}
The example above shows the question list A (*Quiz Questions A*) being selected.

<br>

{{<figure src="/images/quiz_selected.png" alt="Components: quiz_selected.png">}}
After the question list is selected, the state of the game is displayed. The game state is currently idle as the game has not yet started. The first question that will be asked/shown to the student is also shown. The current status of the game is also shown at the bottom (current status is that the question list A has been selected).

<br>

{{<figure src="/images/start_button_pressed.png" alt="Components: start_button_pressed.png">}}
Next, click on the **Start** button to begin the game.

<br>

{{<figure src="/images/language_learning_before_start.png" alt="Components: language_learning_before_start.png">}}
In the beginning, student interface displays a blank waiting screen, until the teacher starts the game.

<br>

{{<figure src="/images/language_learing_game_started.png" alt="Components: language_learing_game_started.png">}}
Once the game starts, students can see the questions along with the available answer options.

<br>

{{<figure src="/images/selection_of_answer.png" alt="Components: selection_of_answer.png">}}
Students can select the answer they believe is correct.

<br>

{{<figure src="/images/after_selecting_answer.png" alt="Components: after_selecting_answer.png">}}
Based on the answer selected by the student, the the points will be updated in the controller page for the teacher and the next question will be shown to the student and teacher.

<br>

{{<figure src="/images/language_completed.png" alt="Components: language_completed.png">}}
After all the questions are answered by the students, the game will end and the final score is shown to the student.

<br>

{{<figure src="/images/controller_game_selected.png" alt="Components: controller_game_selected.png">}}
The teacher's control panel also displays the final score after the student completes the quiz. On this control pangel, the teacher can click **Reset** to reset the game and begin a new session.
