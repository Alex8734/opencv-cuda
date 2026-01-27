# OpenCV CUDA Build Workflows

This repository contains GitHub Actions workflows to automatically build OpenCV with CUDA support for different versions and configurations.

## Available Workflows

### 1. Build OpenCV with CUDA 11.x (`build-opencv-cuda-11.yml`)
Builds OpenCV with CUDA 11.8.0 support on Ubuntu 20.04.

**Triggers:**
- Manual dispatch (workflow_dispatch)
- Weekly schedule (Sunday 2 AM UTC)
- Tag push matching `v*-cuda11`

**Default Configuration:**
- OpenCV: 4.10.0
- CUDA: 11.8.0
- cuDNN: 9.0.0
- OS: Ubuntu 20.04
- CUDA Architectures: 7.5, 8.0, 8.6, 8.9, 9.0

### 2. Build OpenCV with CUDA 12.x (`build-opencv-cuda-12.yml`)
Builds OpenCV with CUDA 12.3.0 support on Ubuntu 22.04.

**Triggers:**
- Manual dispatch (workflow_dispatch)
- Weekly schedule (Sunday 3 AM UTC)
- Tag push matching `v*-cuda12`

**Default Configuration:**
- OpenCV: 4.10.0
- CUDA: 12.3.0
- cuDNN: 9.0.0
- OS: Ubuntu 22.04
- CUDA Architectures: 8.0, 8.6, 8.9, 9.0

### 3. Build OpenCV Matrix (`build-opencv-matrix.yml`)
Builds multiple OpenCV versions with different CUDA versions in a single workflow run.

**Triggers:**
- Manual dispatch (workflow_dispatch)
- Monthly schedule (1st day at 1 AM UTC)

**Build Matrix:**
- OpenCV 4.10.0 + CUDA 11.8.0 (Ubuntu 20.04)
- OpenCV 4.10.0 + CUDA 12.3.0 (Ubuntu 22.04)
- OpenCV 4.9.0 + CUDA 11.8.0 (Ubuntu 20.04)
- OpenCV 4.9.0 + CUDA 12.3.0 (Ubuntu 22.04)

## How to Use

### Manual Build

1. Go to the **Actions** tab in the repository
2. Select the desired workflow (e.g., "Build OpenCV with CUDA 11.x")
3. Click "Run workflow"
4. (Optional) Customize the build parameters:
   - OpenCV version
   - CUDA architectures
5. Click "Run workflow" to start the build

### Automatic Scheduled Builds

The workflows run automatically on their schedules:
- CUDA 11.x: Weekly on Sunday at 2 AM UTC
- CUDA 12.x: Weekly on Sunday at 3 AM UTC
- Matrix build: Monthly on the 1st at 1 AM UTC

### Release Builds

To create a release with built binaries:

1. Create and push a tag:
   ```bash
   git tag v4.10.0-cuda11
   git push origin v4.10.0-cuda11
   ```

2. The workflow will automatically:
   - Build OpenCV with CUDA
   - Create a GitHub release
   - Upload the build artifact to the release

## Build Features

All builds include:
- ✅ CUDA support enabled
- ✅ cuDNN integration
- ✅ CUDA DNN support
- ✅ cuBLAS and cuFFT
- ✅ OpenCV Contrib modules
- ✅ Python 3 bindings
- ✅ GStreamer support
- ✅ TBB (Threading Building Blocks)
- ✅ Fast math optimizations

Disabled features (to reduce build time):
- ❌ Qt GUI
- ❌ Examples
- ❌ Tests and performance tests
- ❌ Python 2 bindings

## CUDA Architecture Support

### CUDA 11.x Builds (Default: 7.5;8.0;8.6;8.9;9.0)
- **7.5**: Tesla T4, GTX 1650, GTX 1660 series
- **8.0**: A100, A30
- **8.6**: RTX 3050, RTX 3060, RTX 3070, RTX 3080, RTX 3090
- **8.9**: RTX 4060, RTX 4070, RTX 4080, RTX 4090, L4, L40
- **9.0**: H100, H200

### CUDA 12.x Builds (Default: 8.0;8.6;8.9;9.0)
- **8.0**: A100, A30
- **8.6**: RTX 3050, RTX 3060, RTX 3070, RTX 3080, RTX 3090
- **8.9**: RTX 4060, RTX 4070, RTX 4080, RTX 4090, L4, L40
- **9.0**: H100, H200

## Installation

Download the appropriate package from the releases and extract:

```bash
# Download from GitHub releases (replace <tag> and <package> with actual values)
# Example: wget https://github.com/Alex8734/opencv-cuda/releases/download/opencv-cuda-20260127/opencv-4.10.0-cuda-11.8.0-ubuntu20.04.tar.gz
wget https://github.com/Alex8734/opencv-cuda/releases/download/<tag>/<package>.tar.gz

# Extract to /usr/local (requires sudo)
sudo tar -xzf opencv-<version>-cuda-<cuda_version>-<os>.tar.gz -C /usr/local

# Update library path
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

# Make it permanent (add to ~/.bashrc or /etc/ld.so.conf.d/)
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/opencv.conf
sudo ldconfig
```

## Verification

After installation, verify OpenCV with CUDA:

```bash
# Check OpenCV version
pkg-config --modversion opencv4

# Check with Python
python3 -c "import cv2; print('OpenCV version:', cv2.__version__); print('CUDA devices:', cv2.cuda.getCudaEnabledDeviceCount())"

# Check with C++
cat << EOF > test_cuda.cpp
#include <opencv2/opencv.hpp>
#include <iostream>

int main() {
    std::cout << "OpenCV version: " << CV_VERSION << std::endl;
    std::cout << "CUDA devices: " << cv::cuda::getCudaEnabledDeviceCount() << std::endl;
    return 0;
}
EOF

g++ test_cuda.cpp -o test_cuda $(pkg-config --cflags --libs opencv4)
./test_cuda
```

## Customization

### Building Custom Versions

To build a custom OpenCV version:

1. Run the workflow manually
2. Specify the OpenCV version in the input field
3. (Optional) Customize CUDA architectures for your specific GPU

### Adding New Versions

To add support for new OpenCV or CUDA versions:

1. Edit the workflow file
2. Update the `env` section with new versions
3. For matrix builds, add new entries to the `matrix.include` section

## Troubleshooting

### CUDA Not Found
- Ensure you're using a compatible OS version
- Verify CUDA drivers are installed on your system
- Check `LD_LIBRARY_PATH` includes `/usr/local/lib`

### Python Bindings Not Working
- Install Python dependencies: `pip install numpy`
- Verify Python can find the cv2 module: `python3 -c "import cv2"`
- Check PYTHONPATH if needed

### Build Fails
- Review the workflow logs in GitHub Actions
- Check if the OpenCV version is compatible with the CUDA version
- Verify all dependencies are available for the selected OS

## Contributing

To improve these workflows:

1. Fork the repository
2. Create a feature branch
3. Test your changes
4. Submit a pull request

## License

This workflow configuration is provided as-is. OpenCV itself is licensed under Apache 2.0 License.

## Support

For issues specific to these workflows, please open an issue in this repository.
For OpenCV issues, refer to the [official OpenCV repository](https://github.com/opencv/opencv).
