# CLAUDE.md

## What this is
Code and data for "Interactive Reinforcement Learning from Natural Language Feedback"
(IROS 2024), the ECLAIR framework: spoken human feedback is transcribed and interpreted
by an LLM (OpenAI gpt-3.5-turbo) into evaluative feedback (-1/0/1), corrective feedback
(the action that should have been taken) and guidance (the next action), which shape a
tabular Q-learning agent controlling an Anki Vector robot in a 5x5 pick-and-place gridworld.
The baseline (TAMER-style, evaluative feedback only, given through buttons) is the
`evaluative` package.

## Layout
- `src/language/` ROS 2 (ament_python) package for ECLAIR: `flask.py` (web UI, audio
  recording, OpenAI Whisper + chat interpretation; `app`), `QLearning.py` (ROS node running
  episodes and saving results; `rl`), `qlearning.py` (linear/tabular Q with the shaping
  rule), `robot.py` + `utils.py` (Anki Vector motion; `robot`).
- `src/evaluative/` same structure for the TAMER baseline.
- `src/build`, `src/install`, `src/log`: stale colcon output committed by the authors (ignored).
- `Results/{GPT,Evaluative}/participant_N/`: pickled logs of the user study
  (performance, success, states_heatmap, evaluative/corrective/advice or feedback per episode).
- `Plots.ipynb`: figures of the paper from `Results/`. `Test LLMs.ipynb`: LLM interpretation
  accuracy on `datasets/examples*.xlsx` (needs an OpenAI key). `Images/`: exported figures.

## Build / run (original setup)
ROS 2 Foxy (Python 3.8): `colcon build` in `src/`, then `ros2 run language app`,
`ros2 run language rl`, `ros2 run language robot` (needs the robot on the LAN at a hard-coded
IP, `anki_vector` SDK and `OPENAI_API_KEY`).

## Docker (replication)
- `Dockerfile` (base `ros:foxy-ros-base-focal`): drops the dead ROS snapshot apt source,
  installs the analysis Python stack, runs as user `eclair`.
- `docker/run_demo.sh`: colcon build of both packages, `docker/check_shaping.py` (one-step
  unit check of the shaping/update rules), `docker/reanalyze_results.py` (headless port of
  `Plots.ipynb`; checks the t-test p-value against the notebook's stored output).
- `docker build -t osrr/imenetar__eclair:demo . && docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/imenetar__eclair:demo`
