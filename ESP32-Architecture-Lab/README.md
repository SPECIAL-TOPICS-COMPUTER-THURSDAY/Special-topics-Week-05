# ESP32 Architecture Lab

## Overview
The ESP32 Architecture Lab is designed to provide hands-on experience with the ESP32 microcontroller architecture. This project includes a series of experiments that analyze various aspects of the ESP32, including memory architecture, cache performance, and dual-core processing capabilities.

## Objectives
1. Understand the ESP32 architecture, including its dual-core CPU and memory mapping.
2. Utilize Docker and QEMU for simulating and analyzing the ESP32 microcontroller.
3. Analyze memory architecture and access patterns.
4. Evaluate cache performance through sequential and random access tests.
5. Study the dual-core system's operation and inter-core communication.

## Project Structure
- **docker-compose.yml**: Defines the Docker services and configurations for the development environment.
- **memory-test/**: Contains the memory architecture analysis project.
  - **CMakeLists.txt**: CMake configuration for the memory test project.
  - **main/memory_test.c**: Source code for the memory test application.
  - **main/CMakeLists.txt**: CMake configuration for the main component of the memory test.
- **cache-test/**: Contains the cache performance testing project.
  - **CMakeLists.txt**: CMake configuration for the cache test project.
  - **main/cache_test.c**: Source code for the cache performance test application.
  - **main/CMakeLists.txt**: CMake configuration for the main component of the cache test.
- **dual-core-test/**: Contains the dual-core architecture analysis project.
  - **CMakeLists.txt**: CMake configuration for the dual-core test project.
  - **main/dual_core_test.c**: Source code for the dual-core test application.
  - **main/CMakeLists.txt**: CMake configuration for the main component of the dual-core test.
- **results/**: Directory for storing the results of the experiments.
  - **memory_analysis.txt**: Results of the memory architecture analysis.
  - **cache_performance.txt**: Results of the cache performance testing.
  - **dual_core_results.txt**: Results of the dual-core architecture analysis.
  - **analysis_report.md**: Summary of findings and conclusions from the experiments.

## Setup Instructions
1. Ensure Docker is installed on your machine.
2. Clone this repository to your local machine.
3. Navigate to the project directory and run the following command to start the Docker environment:
   ```
   docker-compose up -d
   ```
4. Access the Docker container:
   ```
   docker-compose exec esp32-dev bash
   ```
5. Follow the instructions in each test directory to build and run the respective experiments.

## Conclusion
This lab provides a comprehensive understanding of the ESP32 architecture and its capabilities. By completing the experiments, participants will gain valuable insights into microcontroller design and performance analysis.