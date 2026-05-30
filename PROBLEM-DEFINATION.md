## NEED STATEMENT

Create a step climbing robot that can move efficiently over stairs and uneven surfaces where conventional wheeled robots face difficulty. The robot should be capable of carrying loads, maintaining stability during climbing, and operating safely in environments such as homes, hospitals, industries, and rescue situations.

## Questions and answers

| Sl.No | Question | Answer | Objective | Function | Constraint |
|--------|----------|--------|-----------|----------|------------|
| 1 | Who will mainly operate the bot? | User | Yes |  |  |
| 2 | What is the estimated project budget? | ₹2000 – ₹4000 |  |  | Yes |
| 3 | What size should the bot approximately be? | 7 cm × 20 cm × 30 cm |  |  | Yes |
| 4 | What type of terrain should the bot move on? | Plane surface and small/standard steps | Yes |  |  |
| 5 | What maximum load should the bot carry? | 300 g |  |  | Yes |
| 6 | How will the robot change direction during movement? | Using differential drive control of the left and right DC geared motors |  | Yes |  |
| 7 | How will the bot be controlled? | Accepts User Input |  | Yes |  |
| 8 | Which type of motor will be used for the robot's movement? | High torque DC geared motors |  | Yes |  |
| 9 | What will be the main power supply? | 12V Li-ion battery |  |  | Yes |
| 10 | How long should the bot run on one charge? | 45–60 minutes |  |  | Yes |
| 11 | Which step-climbing mechanism will be used in the robot design? | Step climbing wheel design |  | Yes |  |
| 12 | Which wireless communication method will be used to control the robot? | Yes (Bluetooth) |  | Yes |  |
| 13 | Should the bot be easy to carry? | Yes | Yes |  |  |
| 14 | Should the bot maintain stable movement while climbing? | Yes | Yes |  |  |
| 15 | Does the bot require a compact design? | Yes | Yes |  |  |
| 16 | Should the bot operate smoothly without jerky motion? | Yes | Yes |  |  |
| 17 | Is the bot required to be dust resistant? | Yes |  | Yes |  |
| 18 | How much time is available to complete the project? | 2–3 months |  |  | Yes |
| 19 | What shape will the bot follow? | Compact cuboid |  |  | Yes |
| 20 | Should the bot be portable and lightweight? | Yes | Yes |  |  |

# BASIC SURVEY AND REQUIREMENTS
# Activity 1

| Sl.No | Functions from User Perspective | Functions from Designer Perspective |
|--------|--------------------------------|------------------------------------|
| 1 | The bot should climb steps efficiently without getting stuck | Provide high torque DC geared motors and differential drive mechanism |
| 2 | The bot should be easy to control remotely | Implement Bluetooth-based wireless control using ESP32 |
| 3 | The bot should climb different heights of standard steps | Design suitable step-climbing wheel geometry |
| 4 | The bot should remain stable while climbing | Lower the center of gravity and optimize weight distribution |
| 5 | The bot should operate wirelessly | Use Bluetooth communication between user and robot |
| 6 | The bot should be lightweight and portable | Use compact acrylic chassis and lightweight components |
| 7 | The bot should run for a sufficient duration | Use a 12V Li-ion battery with 45–60 minutes backup |
| 8 | The bot should carry small loads | Select motors with adequate torque and strong chassis support |
| 9 | The bot should be safe during operation | Ensure proper wiring and stable control algorithms |
| 10 | The bot should move smoothly without jerks | Optimize motor control and wheel synchronization |

## Identifying Client's Objectives

| Sl.No | Objectives |
|--------|------------|
| 1 | Safe stair climbing |
| 2 | Stable movement during climbing |
| 3 | Lightweight design |
| 4 | Portable system |
| 5 | Cost-effective construction |
| 6 | Easy to operate |
| 7 | Wireless control |
| 8 | Long battery backup |
| 9 | Ability to carry small loads |
| 10 | Compact size |
| 11 | Smooth movement |
| 12 | Reliable performance |

## 1.1 Problem Definition

Design a semi-automatic step-climbing bot capable of safely climbing standard stairs. The bot must be stable, portable, and cost-effective, with a total volume not exceeding 5 cubic feet and a build cost not exceeding Rs. 4000. The system should operate for 10–15 minutes per run, accept user input, carry small loads, maintain balance during movement, detect obstacles, and provide alerts to the user.

## Identifying Constraints

| Sl.No | Constraint | Why it is a Constraint |
|--------|------------|-----------------------|
| 1 | Project cost should not exceed Rs. 4000 | Budget is limited and restricts the selection of components and materials. |
| 2 | Robot dimensions should be approximately 7 cm × 20 cm × 30 cm | The size is fixed to ensure portability and proper stair climbing. |
| 3 | Maximum load carrying capacity should be 300 g | The robot must be designed according to the specified payload limit. |
| 4 | Power source should be a 12V Li-ion battery | The power system is predetermined and limits design choices. |
| 5 | Battery backup should be 45–60 minutes | The robot must operate within the specified runtime. |
| 6 | Robot should have a compact cuboid structure | The physical shape limits the mechanical design. |
| 7 | Project should be completed within 2–3 months | Development time is restricted. |
| 8 | Robot should be lightweight and portable | Weight and size must be controlled during design. |
| 9 | Robot should operate on standard stairs and plane surfaces | The design must satisfy the specified operating environment. |

## 1.2 Problem Definition 

Design and construct a compact robotic vehicle that can negotiate standard stair dimensions using a specialized wheel mechanism. The robot should offer wireless operation, efficient power utilization, and safe maneuverability while carrying lightweight payloads across multiple floor levels.

## Establishing the Functions

| Sl.No | Functions |
|--------|-----------|
| 1 | Consumes electrical energy from a 12V Li-ion battery |
| 2 | Accepts user commands through Bluetooth communication |
| 3 | Controls left and right DC geared motors independently |
| 4 | Moves forward and backward |
| 5 | Turns left and right using differential drive |
| 6 | Climbs standard stairs and small obstacles |
| 7 | Maintains stability while climbing and descending |
| 8 | Carries small loads during operation |
| 9 | Detects obstacles and provides alerts to the user |
| 10 | Operates wirelessly through remote control |
| 11 | Provides sufficient traction on stair surfaces |
| 12 | Runs continuously for 45–60 minutes on a single charge |

## 1.3 Problem Definition 

Create an intelligent stair-navigation robot for assisting material transport in locations where ramps are unavailable. The robot must achieve stable ascent and descent, operate within a limited budget, utilize a rechargeable power source, and ensure user-friendly control for practical day-to-day applications.



