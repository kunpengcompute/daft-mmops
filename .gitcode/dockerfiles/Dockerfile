FROM swr.cn-north-4.myhuaweicloud.com/cloud_boostkit/openeuler-24.03-lts-sp3:latest

# Base tools and git (required by the checkout plugin)
RUN dnf install -y --setopt=install_weak_deps=False \
        git \
        make \
        curl \
        ca-certificates \
        ccache \
        patch \
        git \
        ffmpeg \
        python3-devel \
        python3-pip \
        binutils \
    && dnf clean all