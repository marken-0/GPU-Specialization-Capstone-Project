# Edge Detection with CUDA and cuDNN

This repository contains my capstone project for the **Coursera GPU Programming Specialization**. It's a high-performance image and video processing application that applies a visually appealing edge detection filter using a combination of custom CUDA kernels and the cuDNN library for accelerated convolutions.

| Original Image                   | Edge Detection Result              |
| ---------------------------------- | ---------------------------------- |
| ![Original Image](data/Lena.png)   | ![Edges Image](data/Lena_edge.png) |

---

## 🚀 Key Features

* **High-Performance Filtering**: The core image processing pipeline is built for speed, using custom CUDA kernels for tasks like pixel format conversions and pointwise operations.
* **cuDNN for Convolutions**: All convolution operations, including grayscale conversion, Sobel edge detection, and smoothing, are accelerated with the NVIDIA cuDNN library.
* **CUDA Graph Optimization**: For video processing, the entire filter pipeline is captured into a **CUDA Graph**, which dramatically reduces CPU overhead and maximizes GPU throughput by launching the entire sequence of operations with a single command.
* **Image & Video Support**: The application can process both static images (`.png`) and video files (`.mp4`) using OpenCV for I/O.
* **Modern C++**: The codebase is written in modern C++ and includes configuration files for `clang-tidy` and `clang-format` to ensure code quality and consistency.

---

## 🛠️ Build and Run Instructions

### Dependencies

* [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) (Tested with v12.5)
* [NVIDIA cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/installation/index.html)
* [OpenCV](https://opencv.org/) (`sudo apt install libopencv-dev`)
* [FreeImage](https://freeimage.sourceforge.io/) (`sudo apt install libfreeimage-dev`)
* `make` and a C++17 compliant compiler (e.g., g++)

### Building the Project

The project uses a `Makefile` for simple compilation.

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-directory>
    ```

2.  **Build the executable:**
    ```bash
    make all
    ```
    The compiled binary `edgeDetection` will be placed in the `bin/` directory.

### Running the Program

* **To run the default example:**
    This command processes `data/Lena.png` and saves the output to `data/Lena_edge.png`.
    ```bash
    make run
    ```

* **To process a custom image file:**
    ```bash
    ./bin/edgeDetection --input /path/to/your/image.png --output /path/to/your/output.png
    ```

* **To process a video file:**
    ```bash
    ./bin/edgeDetection --input /path/to/your/video.mp4 --output /path/to/your/output.mp4
    ```

### Cleaning Up

To remove all compiled files from the `bin/` directory, run:
```bash
make clean