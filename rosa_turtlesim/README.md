# ROSA TurtleSim Demo Setup

## Clone TurtleSim package
```
cd rosa_turtlesim 
git clone https://github.com/nasa-jpl/rosa.git
cd rosa
```

## Setup Ollama container
```bash
docker run -d --name ollama-gpu --gpus all -p 11434:11434 ollama/ollama
docker exec ollama-gpu nvidia-smi
docker ps
```

## Run / test local LLMs
```
docker exec -it ollama-gpu ollama run gemma3:270m 
docker exec -it ollama-gpu ollama run llama3.1:latest
``` 
## NVIDIA profile set once
```
sudo prime-select nvidia
sudo prime-select on-demand //for dynamic selection
```
 
 ## Start Turtlesim demo container
 1) make sure get_llm in llm.py gets desired llm model
 2) for online models, set API keys - as extern var inside demo containr or in hardcoded form
 2) start demo container:
 ```
 cd
 cd rosa
 ./demo.sh
``` 
## Start ROSA TurtleSim demo inside container
```start streaming:=true```

Note: this will start TurtleSim 2D simulation square and start llm chat to controll the robot
Example commands:
Move the turtle in a square path of side length 2
Move the turtle forward 2 units
Teleport the turtle to (2, 2) facing up.