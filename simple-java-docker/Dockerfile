# Pull a base image
FROM eclipse-temurin:17-jdk

# Create a folder for application code
WORKDIR /app

# Copy source code from host to container
COPY src/Main.java /app/Main.java

# Compile the application
RUN javac Main.java

# Run the application
CMD ["java", "Main"]
