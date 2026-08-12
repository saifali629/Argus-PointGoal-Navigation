# 🛠️ Code Implementation & Architecture Guide

This document breaks down the key modifications applied to the raw Habitat-Sim base scripts to create **Argus**.

---

## 1. Real-Time Telemetry & Dataset Generation Block

This block extracts spatial states from the simulator agent and appends synchronized frame telemetry to CSV logs. It also extracts live frames with tics (exact timestamps). It also implements the stereovision in habitat. The .yaml files of both cameras are also provided in the repository.

```python
# --- Real-Time Telemetry Logging Block ---
agent_state = self.sim.get_agent(0).get_state()
        pos = agent_state.position
        rot = agent_state.rotation


        if not hasattr(self, '_prev_pos'):
            self._prev_pos = [0.0, 0.0, 0.0]
            self._prev_rot = [0.0, 0.0, 0.0, 0.0]

        has_moved = (abs(pos[0] - self._prev_pos[0]) > 0.005 or abs(pos[1] - self._prev_pos[1]) > 0.005 or abs(pos[2] - self._prev_pos[2]) > 0.005)

        has_rotated = (abs(rot.w - self._prev_rot[0]) > 0.005 or abs(rot.x - self._prev_rot[1]) > 0.005 or abs(rot.y - self._prev_rot[2]) > 0.005 or abs(rot.z - self._prev_rot[3]) > 0.005)

        if has_moved or has_rotated:
            print(f"XYZ: ({pos[0]:.2f}, {pos[1]:.2f}, {pos[2]:.2f}) | Quat [w,x,y,z]: [{rot.w:.3f}, {rot.x:.3f}, {rot.y:.3f}, {rot.z:.3f}]")

            import os
            import time
            import csv
            from PIL import Image

            scene_path = self.cfg.sim_cfg.scene_id
            normalized_path = os.path.normpath(scene_path)
            path_parts = normalized_path.split(os.sep)

            try:
                mesh_idx = path_parts.index('matterport_mesh')
                scene_name = path_parts[mesh_idx - 1]
            except (ValueError, IndexError):
                scene_name = os.path.splitext(os.path.basename(normalized_path))[0]



            output_dir = os.path.join("captured_frames", f"{scene_name}_autonomous_stereo")
            os.makedirs(output_dir, exist_ok=True)

            timestamp_str = time.strftime("%Y%m%d_%H%M%S")
            milliseconds = int((time.time() % 1) * 1000)
            precise_time = f"{timestamp_str}_{milliseconds:03d}"


            filename = f"frame_{precise_time}.png"
            filepath = os.path.join(output_dir, filename)
            csv_filepath = os.path.join(output_dir, f"telemetry_{scene_name _autonomous_stereo.csv")

            try:
                observations = self.sim.get_sensor_observations()

                left_rgba = observations["color_sensor"]
                right_rgba = observations["rgb_right"]

                stereo_rgba = np.hstack((left_rgba, right_rgba))

                img = Image.fromarray(stereo_rgba, mode="RGBA").convert("RGB")
                img.save(filepath)
                

                stereo_bgr = cv2.cvtColor(np.array(img), cv2.COLOR_RGB2BGR)

                cv2.imshow("Live Stereo Vision (Left | Right)", stereo_bgr)
                cv2.waitKey(1)

                print(f" Saved: {filepath}")
            except Exception as e:
                print(f" [Capture Error]: Could not save frame: {e}")
                filename = "FAILED_TO_SAVE"

            try:
                csv_exists = os.path.exists(csv_filepath)

                with open(csv_filepath, mode='a', newline='') as csv_file:
                    writer = csv.writer(csv_file)

                    if not csv_exists:
                        writer.writerow(["timestamp", "image_name", "pos_x", "pos_y", "pos_z", "quat_w", "quat_x", "quat_y", "quat_z"])

                    writer.writerow([precise_time, filename, f"{pos[0]:.6f}", f"{pos[1]:.6f}", f"{pos[2]:.6f}", f"{rot.w:.6f}", f"{rot.x:.6f}", f"{rot.y:.6f}", f"{rot.z:.6f}"])
                print(f" Logged to CSV: {csv_filepath}")
            except Exception as e:
                print(f" [CSV Error]: Could not log row: {e}")

            self._prev_pos = pos
            self._prev_rot = [rot.w, rot.x, rot.y, rot.z]

---

## 2. Autonomous PointGoal Vector Navigation Block

This core module calculates relative heading error and selects optimal motor steps toward target coordinates $(X, Y, Z)$.

```python
def calculate_step_towards_xyz(agent, target_xyz, distance_tolerance=0.5):
    state = agent.get_state()
    current_pos = state.position
    current_rot = state.rotation

    # 1. Calculate 2D Euclidean ground plane distance
    dx = target_xyz[0] - current_pos[0]
    dz = target_xyz[2] - current_pos[2]
    distance = np.sqrt(dx**2 + dz**2)

    if distance < distance_tolerance:
        return "STOP", distance, "Target Reached!"

    # 2. Heading alignment via quaternion transformation
    target_heading = np.arctan2(dx, dz)
    heading_matrix = quaternion.as_rotation_matrix(current_rot)
    agent_forward = heading_matrix @ np.array([0, 0, -1])
    agent_heading = np.arctan2(agent_forward[0], agent_forward[2])

    angle_diff = (target_heading - agent_heading + np.pi) % (2 * np.pi) - np.pi

    # 3. Action selection logic
    if abs(angle_diff) > 0.2:
        action = "turn_left" if angle_diff > 0 else "turn_right"
    else:
        action = "move_forward"

    return action, distance, f"Heading error: {np.degrees(angle_diff):.1f}°"
```

---

## 3. Main Decision Loop (`draw_event`)

Replaces the standard VLM text parser with high-speed coordinate control inside the main execution frame:

```python
# --- Argus Autonomous Decision Loop ---
if getattr(self, "coordinate_nav_mode", False) and hasattr(self, "target_xyz"):
    agent = self.sim.get_agent(0)
    action, distance, reason = calculate_step_towards_xyz(agent, self.target_xyz)

    if action == "STOP":
        print(f"🎯 Target {self.target_xyz} Reached!")
        self.coordinate_nav_mode = False
    elif action == "move_forward":
        if agent.act("move_forward"):  # Handle collision recovery
            agent.act("move_backward")
            agent.act("turn_right")
    elif action in ["turn_left", "turn_right"]:
        agent.act(action)
```
