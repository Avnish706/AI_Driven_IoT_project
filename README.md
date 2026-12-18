# AI_Driven_IoT_project
This proposed study introduces the design and development of an AI- Enabled Internet of Things based solar PV real-time monitoring system in order to improve the efficiency and energy output of photovoltaic modules.PV performance is greatly impacted by dust, dirt buildup, and bird sit, which can reduce energy production by as much as 70–80% if they are not addressed within a month. For automated image-based dust detection ,the suggested system combines environmental sensors, a microcontroller-driven cleaning mechanism, and an advanced convolutional neural network model—more specifically, the VGG16 architecture. Using a connected camera module, the VGG16 model is trained over a dataset of 5000 PV module images to differentiate between dusty and clean PV surfaces in real time.The system enables continuous monitoring of environmental and performance metrics, allowing for adaptive and resource efficient cleaning based on real-world conditions. Upon detecting a threshold level of dust accumulation, the system activates a cleaning mechanism comprising a water pump and relay circuit, ensuring that when the cleaning process is necessary. Additionally, in order to maximize cleaning frequency Internet of Things sensors are also used to monitor environmental conditions This smart, scalable solution improves solar energy yield, reduces manual intervention, and delivers an energy and water efficient method of PV module maintenance.

Technologies Used:

~Artificial Intelligence (AI): Image classification using CNN models (TensorFlow/Keras)

~IoT Hardware: ESP32 microcontroller for control and connectivity

~Sensors: Camera module (e.g., USB/Webcam) for image capture

~Cloud/Edge: Model deployment on edge device (ESP32)

~Python: For model development and training

~OpenCV: Image pre-processing and analysis

~Flask/Streamlit (optional): For visualization/dashboard interface

~Platforms: Jupyter Notebook , Arduino IDE
