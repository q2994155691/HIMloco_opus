# OPUS Commands

## Train Opus RR/RL Thigh Limit Fix To 20000

```bash
conda activate legged_gym
```

```bash
cd /home/luis/HIMLoco && PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True PYTHONPATH=/home/luis/HIMLoco/legged_gym:/home/luis/HIMLoco/rsl_rl:$PYTHONPATH python3 /home/luis/HIMLoco/legged_gym/legged_gym/scripts/train.py --task opus --run_name rr_rl_thigh_limit_fix_20000 --num_envs 4096 --max_iterations 20000
```

## TensorBoard

```bash
cd /home/luis/HIMLoco && tensorboard --logdir /home/luis/HIMLoco/legged_gym/logs/rough_opus --port 6006
```

```text
http://localhost:6006
```

## Check Latest RR/RL Thigh Limit Fix Checkpoint

```bash
cd /home/luis/HIMLoco
RUN_DIR="$(find /home/luis/HIMLoco/legged_gym/logs/rough_opus -maxdepth 1 -type d -name '*rr_rl_thigh_limit_fix_20000' -printf '%T@ %f\n' | sort -n | tail -1 | cut -d' ' -f2-)"
find "/home/luis/HIMLoco/legged_gym/logs/rough_opus/${RUN_DIR}" -maxdepth 1 -name 'model_*.pt' -printf '%f\n' | sort -V | tail -10
```

## Play Latest RR/RL Thigh Limit Fix Checkpoint

```bash
conda activate legged_gym
```

```bash
cd /home/luis/HIMLoco
RUN_DIR="$(find /home/luis/HIMLoco/legged_gym/logs/rough_opus -maxdepth 1 -type d -name '*rr_rl_thigh_limit_fix_20000' -printf '%T@ %f\n' | sort -n | tail -1 | cut -d' ' -f2-)"
CKPT="$(find "/home/luis/HIMLoco/legged_gym/logs/rough_opus/${RUN_DIR}" -maxdepth 1 -name 'model_*.pt' -printf '%f\n' | sed 's/model_//;s/.pt//' | sort -n | tail -1)"
PYTHONPATH=/home/luis/HIMLoco/legged_gym:/home/luis/HIMLoco/rsl_rl:$PYTHONPATH python3 /home/luis/HIMLoco/legged_gym/legged_gym/scripts/play.py --task opus --load_run "${RUN_DIR}" --checkpoint "${CKPT}" --num_envs 1
```

## rl_sar Opus Description Sim Check

```bash
cd /home/luis/rl_sar && colcon build --merge-install --symlink-install --packages-select opus_description robot_msgs robot_joint_controller rl_sar
```

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source /home/luis/rl_sar/install/setup.bash
ros2 launch rl_sar gazebo.launch.py rname:=opus
```

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source /home/luis/rl_sar/install/setup.bash
ros2 run rl_sar rl_sim
```

```bash
cd /home/luis/rl_sar
export LD_LIBRARY_PATH=/home/luis/rl_sar/library/mujoco/lib:$LD_LIBRARY_PATH
/home/luis/rl_sar/install/bin/rl_sim_mujoco opus scene
```

## Training URDF RViz Collision Check

Terminal 1:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source /home/luis/rl_sar/install/setup.bash
sed 's#filename="../meshes/#filename="file:///home/luis/HIMLoco/legged_gym/resources/robots/opus/meshes/#g' /home/luis/HIMLoco/legged_gym/resources/robots/opus/urdf/opus.urdf > /tmp/opus_training_rviz.urdf
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(cat /tmp/opus_training_rviz.urdf)"
```

Terminal 2:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source /home/luis/rl_sar/install/setup.bash
ros2 run joint_state_publisher_gui joint_state_publisher_gui
```

Terminal 3:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source /home/luis/rl_sar/install/setup.bash
rviz2
```

## Push To New GitHub Repo

If this repo does not have `origin` yet:

```bash
cd /home/luis/HIMLoco
git remote add origin https://github.com/q2994155691/HIMloco_opus.git
git branch -M main
git add .
git commit -m "Add opus HIMLoco training setup"
git push -u origin main
```

If `origin` already exists:

```bash
cd /home/luis/HIMLoco
git remote set-url origin https://github.com/q2994155691/HIMloco_opus.git
git branch -M main
git add .
git commit -m "Add opus HIMLoco training setup"
git push -u origin main
```
