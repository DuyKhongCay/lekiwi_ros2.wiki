# System Architecture

This article describes the holistic system architecture of the LeKiwi autonomous mobile manipulation platform.

---

## 🌐 System Context (C4 Level 1)

The system context diagram illustrates LeKiwi operating within its physical workcell, interacting with physical manipulation objects, human operators, and remote compute infrastructure:

```mermaid
flowchart TD
    subgraph Environment ["Physical & Operational Environment"]
        TargetObj["Manipulation Targets\n(Chess pieces, chess board)"]
        SceneLight["Workcell Environment & Lighting"]
    end

    subgraph Robot ["LeKiwi Robot Platform (Mobile Manipulator)"]
        Sensors["Cameras (Stereo / Wrist / Side) & Servos (STS3215)"]
        Actuators["6-DoF Arm Forward Controller & Omni Base"]
        EdgeCompute["Raspberry Pi 5 + Hailo-8 M.2 NPU (26 TOPS)"]
    end

    subgraph HostStation ["Remote Host Workstation / Cloud"]
        GPUWorkstation["Workstation (NVIDIA RTX GPU / CUDA)"]
        PolicyRegistry["HuggingFace Hub / Local Policy Weights"]
    end

    subgraph Operators ["Developers & Mission Control"]
        Orchestrator["LeKiwi FSM Orchestrator"]
        TeleopStation["Teleop / Gamepad Station"]
    end

    Sensors -->|"Photons & Feedback"| TargetObj
    EdgeCompute -->|"Joint Position Commands 50Hz"| Actuators
    Actuators -->|"Physical Interaction"| TargetObj

    EdgeCompute -->|"ZMQ REQ-REP (Phase 1)"| GPUWorkstation
    GPUWorkstation -->|"Action Chunk Stream"| EdgeCompute
    GPUWorkstation -->|"Load Checkpoint"| PolicyRegistry

    Orchestrator -->|"Mode Triggers"| EdgeCompute
    TeleopStation -->|"Safety E-Stop / Override"| EdgeCompute
```

---

## 🧩 Component Decomposition (C4 Level 2)

LeKiwi's software architecture enforces clean boundaries between **Perception**, **Decision**, **Planning**, and **Hardware Abstraction**:

```mermaid
flowchart TD
    subgraph SENSORS["Perception & Sensors"]
        CAM["Dual CSI Cameras (IMX219 / IMX708)"] -->|"GStreamer / v4l2"| PERCEPT["lekiwi_perception\n(Camera Hub & Lifecycle)"]
        PERCEPT -->|"HailoRT / NPU"| YOLO["YOLO Chessboard & Piece Detection"]
        IMU_DEV["ICM-20948 (I2C /dev/i2c-1)"] --> IMU_HW["lekiwi_icm20948_hardware\n(ros2_control SensorInterface)"]
    end

    subgraph DECISION["Decision & Orchestration"]
        YOLO -->|"FEN String / State"| CHESS["lekiwi_chess_master\n(Stockfish 16 Engine Node)"]
        CHESS -->|"ComputeBestMove Action"| ORCH["lekiwi_orchestrator\n(Mission FSM & Readiness Gate)"]
        ORCH -->|"/perception/set_context"| PERCEPT
        ORCH -->|"CheckMoveFeasibility Srv"| MOTION["lekiwi_motion\n(Workspace IK & Feasibility Checker)"]
    end

    subgraph PLANNING["Planning & Policy Serving"]
        ORCH -->|"ExecuteChessMove Action"| RECORDER["chess_episode_recorder\n(Action Server & MCAP)"]
        INFER["lekiwi_inference\n(Async / Edge Client Node)"] <-->|"ZeroMQ REQ/REP"| POL_SRV["lerobot_policy_server\n(SmolVLA / ACT / Diffusion Policy)"]
    end

    subgraph CONTROL["Execution & Hardware Control"]
        INFER -->|"arm_forward_controller (50Hz)"| CM["ros2_control Controller Manager\n(Joint Trajectory & Forward Control)"]
        MOTION -->|"arm_trajectory_controller"| CM
        CM --> FT_HW["lekiwi_ftservo_hardware\n(SystemInterface - 1 Mbps Serial Bus)"]
        FT_HW -->|"Async Serial I/O /dev/lekiwi_serial"| SERVOS["9x Feetech STS3215 Servos\n(6-DoF Arm + 3-Wheel Omni Base)"]
        IMU_HW -->|"/imu/data_raw"| CM
    end
```

---

## 🔄 Inter-Process Communication Patterns

1. **Deterministic Real-Time Motor Loop (50 Hz)**:
   - Synchronized by `ros2_control` update cycle.
   - Decoupled from serial blocking delays via dedicated asynchronous worker threads in `lekiwi_ftservo_hardware`.
2. **High-Throughput Visual AI Pipeline**:
   - Camera images are captured via V4L2/GStreamer and processed through zero-copy HailoRT buffers for object detection.
   - For remote policy serving, frames are JPEG-compressed to preserve wireless bandwidth.
3. **Discrete Decision & Orchestration**:
   - Long-running engine analysis and trajectory executions use **ROS 2 Actions**, providing non-blocking execution, cancelability, and periodic progress feedback.

