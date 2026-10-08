---
title: "ZAT Rag"
weight: 2
bookCollapseSection: false
---

# ROS2 package: [zat_rag](https://github.com/zat-mumos/zat_rag.git)

This package includes Retrieval-Augmented Generation for language learning scenario. This package is used to give feedback to the students based on their answers

## Dependencies
 - ROS2 Humble
 - zat_ros2_msgs

 To install the **ROS2 Humble** dependency follow the steps mentioned in [ROS2 Humble installation](https://docs.ros.org/en/humble/Installation.html). 
 
 To install **zat_ros2_msgs** follow theses steps:
 
 - Move the **zat_ros2_msgs** package to the src folder from the downloaded release or Git clone with the comand bellow:
 
    ```
    # navigate to work space
    cd $HOME
    cd zat_ws/src

    # git clone the package
    git clone https://github.com/zat-mumos/zat_ros2_msgs.git
    
    ```


 ## Tested Environment

- Ubuntu 22.04 + ROS2 Humble
- Python 3.8 or higher

## Installation

The installation steps are mentioned below. Use **BASH** shell to execute this commands.If the *src* folder does not exist, create one with the step bellow and navigate to it.
```
# create src in the workspace

mkdir -p zat_ws/src
``` 

```
# go to the src folder
cd zat_ws/src
```
Copy or move the **zat_rag** package from the downloaded release into the src directory.
<br>
The **zat_rag** package requires additional Python dependencies. Install them by running the following command:

```
cd zat_ws/src/zat_rag
pip install -r requirements.txt

```
To run the zat_rag package we require the PostgreSQL server (the database) and Olama server (the llm). Currently a PostgreSQL server and an olama server is being hosted under 10.20.118.86 (available from the HBRS lab network). For passwords which needs to be update in the config.py file. Ask the maintainers for the password. If the server is not available please follow the steps in PostgreSQL server and Olama server installation. if servers are avilable please skip to  [Build and source the workspace](docs/pipeline/Supported_Packages/zat_rag/#build-and-source-the-workspace)

## PostgreSQL server and Olama server
The zat_rag package requires two external services:

- PostgreSQL — used as the database for storing and retrieving data.
- Ollama — provides the Large Language Model (LLM) used by the RAG pipeline.

### Existing Servers

A PostgreSQL server and an Ollama server are currently hosted at:

```
10.20.118.86
```
These servers are accessible from the HBRS lab network.

The required server credentials must be configured in the config.py. Contact the project maintainers to obtain the current credentials.

### If the Servers Are Available

If the PostgreSQL and Ollama servers at 10.20.118.86 are available, skip the server installation sections and continue directly to [Build and Source the Workspace](docs/pipeline/Supported_Packages/zat_rag/#build-and-source-the-workspace)


### If the Servers Are Not Available
If the servers are not avilable install them using the following steps mentioned bellow.

#### PostgreSQL
Follow the step bellow to install PostgreSQL

#### 1. Install PostgreSQL Development Packages
Install the PostgreSQL development packages:

```
sudo apt-get install postgresql-server-dev-all
```
#### 2. Start the PostgreSQL Service
To start the service run the beloow command

```
sudo systemctl start postgresql
```
To check the status of the PostgreSQL service, run the this command:

```
sudo systemctl status postgresql
```
If PostgreSQL is running correctly, the status should indicate:

```
active (running)
```
#### Optional : Enable the PostgreSQL service to start on boot

To automatically start PostgreSQL when the system boots:

```
sudo systemctl enable postgresql

```
#### Install pgvector
pgvector is a PostgreSQL extension that enables storing and searching vector embeddings. It is required by the zat_rag package for vector-based retrieval.

#### 3. Clone the pgvector Repository
Clone the pgvector repository:
```
git clone https://github.com/pgvector/pgvector.git
cd pgvector
```

#### 4. Build and Install pgvector
Build and install the extension:
```
make
sudo make install
```

#### Preparing the Database
The following steps create the PostgreSQL user and database required by zat_rag.

#### 5. Create a PostgreSQL User and Database
Create a new database user and database with:
```
sudo -i -u postgres createuser myuser
sudo -i -u postgres createdb mydb
```

Replace `myuser` with the username you want to use and replace `mydb` with your preferred database name.

#### 6. Set the User Password
Open the PostgreSQL command-line interface and set the password:
```
sudo -i -u postgres psql
alter user myuser with encrypted password 'mypassword';
```
Replace the `myuser` and `mypassword` with your chosen username and password.

#### 7. Grant Database Privileges
Grant privileges with this command:
```
sudo -i -u postgres psql
grant all privileges on database mydb to myuser;
```
Replace the `mydb` with your database name and `myuser` with your user name

#### 8. Connect to the Database and Create the Vector Extension

The vector extension must be enabled in the database so that PostgreSQL can store and query embeddings.

```
sudo -i -u postgres psql
\c mydb;
CREATE EXTENSION vector;
```
Replace `mydb` with your database name

#### 9. Update the Config file

Update the `config.py` in the /zat_rag folder with the username and password of the database 

#### Ollama Server
The following steps create the Ollama server required by zat_rag.

#### 10. Installing Ollama

Run the bellow comman to install Ollama

```
curl -fsSL https://ollama.com/install.sh | sh
```

#### 11. Downloading Models

Download the LLM/VLM model used for response generation and the embedding model:

```
ollama pull deepseek-r1:7b
ollama pull all-minilm
```

#### Usage of the Servers

#### 12. Database Preparation

The PDF documents used by the zat_rag must first be converted into embeddings and stored in the database.

#### Download the PDF Documents

To download the required German PDF documents, contact the maintainers to get the link

```
cd data
wget <link_from_the_maintainer>
```
Replace `<link_from_the_maintainer>` with the download link provided by the maintainer.

#### Create Embeddings and Populate the Database

Run the following command to convert the PDF documents into embeddings and store them in the database:

```
python -m zat_rag.db.pdf2pg --path <absolute_path_to_the_pdf_documents>
```
For example:

```
python -m zat_rag.db.pdf2pg --path /home/michal/zat_ws/src/zat_rag/data/
```
This command can also be used when the existing database needs to be extended with additional PDF documents.

## Build and source the workspace

Once the **zat_rag** package has been added to the src directory and the dependencies has been installed, build the workspace and source the environment:

```
To build and source the workspace

cd ..
colcon build --packages-select zat_rag
source install/setup.bash
```
## Usage

To test RAG without ROS, run the below command:

```
python -m zat_rag.rag.llm_manager

```
To run the ROS node

```
ros2 run zat_rag rag
```

TO run the package with ROS launch

```
ros2 launch zat_rag rag.py

```