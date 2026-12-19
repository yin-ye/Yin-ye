<img src="assets/banner.svg" alt="Onyinye Chukwuma: software engineer working on GPU video pipelines, computer vision and robotics software" width="100%">

## Hi, I'm Onyinye 👋🏿

I'm a software engineer in London. I build **GPU-accelerated video and vision systems** in C++, CUDA and Python. Before video I worked in **robotics software**: manipulation, simulation and motion-control tooling. I trained in electrical engineering and robotics.

### What I do

- **GPU video pipelines.** At [V-Nova](https://www.v-nova.com) I integrate video codecs (LCEVC, VC-6) into FFmpeg, GStreamer, PyAV and TorchCodec, including CUDA paths. I led the migration of our FFmpeg integration to FFmpeg 8 and built the Jenkins pipelines that build, test and publish our codec libraries on Linux, macOS and Windows.
- **Computer vision.** Stereo depth, detection and segmentation, with depth cameras and LiDAR in robotic systems.
- **Robotics software.** Grape-harvesting manipulation with two 6-DOF arms (simulated in Gazebo), robots for wind turbines and construction sites, a networked battery-sorting robot, and Qt/QML and React tools for visualising and debugging motion-control rigs.

### Featured projects

| Project | What it shows |
|---|---|
| [**cuda-video-detection**](https://github.com/yin-ye/cuda-video-detection) | Real-time object detection on video with the frames kept on the GPU the whole way: NVDEC → fused CUDA pre-processing → TensorRT YOLOX → GPU NMS → boxes drawn in place → NVENC. Multi-stream, profiled, and every kernel tested against a C++ reference. |
| [**cuda-stereo-occupancy**](https://github.com/yin-ye/cuda-stereo-occupancy) | Stereo depth and a bird's-eye occupancy grid from scratch in CUDA: census transform, 8-path Semi-Global Matching (one warp per path), left-right check, reprojection. Bit-exact against a CPU reference and evaluated on KITTI 2015. |
| [**weed-robot**](https://github.com/yin-ye/weed-robot) | A weeding robot built with rospy and simulated in Gazebo. |

### Experience

| | |
|---|---|
| **V-Nova** · 2024 – now | Integration / Software Engineer: video codecs, FFmpeg, GStreamer, CUDA, CI |
| **Mark Roberts Motion Control** · 2023 – 2024 | Visualisation and debugging tools for motion-control robotics (Qt/QML, React) |
| **Innvotek** · 2022 – 2023 | Robotics software: wind-turbine and construction-site robots, battery-sorting system (C++, Python, networking, motor control) |
| **Wootzano** · 2021 – 2022 | Agricultural robotic manipulation: grape-cluster harvesting, Gazebo simulation |

### Toolbox

- **Languages:** C · C++ · Python · CUDA
- **GPU and media:** TensorRT · NVDEC/NVENC · FFmpeg · GStreamer · PyAV · TorchCodec
- **Vision and robotics:** OpenCV · ROS · Gazebo · RealSense · LiDAR
- **Engineering:** Linux · CMake · Jenkins · Git · multi-threading · TCP/UDP networking · Qt/QML

### Connect

💼 [LinkedIn](https://www.linkedin.com/in/onyinye007/) · 🌍 [Portfolio](https://yin-ye.github.io/portfolio)
