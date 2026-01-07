## Story mode
The main idea is to create prompts to describe the world and characters. The chat begins by feeding the `system_prompt.txt` to start.

### To start with a brand new world:
- Create a new world by copying the existing world: [Demo World](https://github.com/dyzhxsl3897/ai-agent/tree/main/worlds/demo_world)
- Rename your world folder to your `world_id`
- In your `world.json`, update your `world_id` and `name`
- In your `system_prompt.txt`, update your `world_id` and `name`
- Customize the `world.json` and `system_prompt.txt` following the below rules.

### Usage

#### To start a new session for demo_world
```
python storyai.py new demo_world
```
#### To chat in the above new session
```
python storyai.py chatloop 2025-12-30_235212_demo_world_0001
```
#### To quit the chat
```
/exit
```

### Concepts
- World
  - The world is a template of simulated environment sandbox. This can be reused for different conversations.
- Session
  - A session is created from one of the world. Each session doesn't share memory across. All chat history are stored in file: `messages.jsonl`
- Character
  - A character represents a simulated person. Each world can have multiple different characters.

### "worlds" folder
- Create an empty folder for the world. Make sure the folder name should be the `world_id`.
- Create a system_prompt.txt file in above world folder to define the rules for the world. Example: [system_prompt.txt](https://github.com/dyzhxsl3897/ai-agent/blob/main/worlds/demo_world/system_prompt.txt)
  - This file will be load as the first part of the conversation, so that the system remembers this prompt to normalize the assistant's output.
  - Then immediately it send a chat to get the first assistant's response.
- Create a world.json file in the world folder to describe the world. Example: [world.json](https://github.com/dyzhxsl3897/ai-agent/blob/main/worlds/demo_world/world.json)

### "characters" folder - Optional
- Under your world's folder, you can create your characters in a "characters" folder. Example: [characters](https://github.com/dyzhxsl3897/ai-agent/tree/main/worlds/demo_world/characters)