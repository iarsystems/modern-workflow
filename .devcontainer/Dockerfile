# IAR Build Tools for Arm (w/ ST device support)
# Update the image for use with other variants
# More information: https://github.com/iarsystems/containers/wiki/Arm-image-variants
FROM ghcr.io/iarsystems/arm:10.10.2-st

ENV PIP_BREAK_SYSTEM_PACKAGES=1

RUN apt-get update && \
apt-get install -y \
  python3 \
  python3-dev \
  python3-pip \
  python-is-python3

RUN pip install "iar-cspy-mcp @ git+https://github.com/iarsystems/cspy-mcp"