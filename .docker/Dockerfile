FROM lmwafer/realsense-ready:2.0-ubuntu18.04

# The RealSense SDK is already installed at /dpds/librealsense-2.50.0/
# Includes rs-enumerate-devices, realsense-viewer, and all demo tools

WORKDIR /workspace

ARG UID=1000
ARG GID=1000
RUN groupadd -g $GID appuser || true && \
    useradd -u $UID -g $GID -m appuser || true && \
    chown -R appuser:appuser /workspace