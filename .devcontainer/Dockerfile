FROM mcr.microsoft.com/devcontainers/javascript-node:20

RUN apt-get update && apt-get install -y fontconfig fonts-open-sans unzip curl && \
    mkdir -p /usr/share/fonts/truetype/encode-sans && \
    curl -L -o /tmp/Encode-Sans-Family-1.zip https://uw-s3-cdn.s3.us-west-2.amazonaws.com/wp-content/uploads/sites/230/2023/04/02131210/Encode-Sans-Family-1.zip && \
    unzip /tmp/Encode-Sans-Family-1.zip -d /usr/share/fonts/truetype/encode-sans && \
    curl -L -o /tmp/Unis-Sans.zip https://uw-s3-cdn.s3.us-west-2.amazonaws.com/wp-content/uploads/sites/230/2023/04/02131210/UniSans-1.zip && \
    unzip /tmp/Unis-Sans.zip -d /usr/share/fonts/truetype/uni-sans && \
    fc-cache -f -v