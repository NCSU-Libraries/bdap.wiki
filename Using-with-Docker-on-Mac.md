# Build image
1. Make sure Docker Desktop is installed and running.
2. Change the current working directory to where you'd like the cloned directory: `cd $HOME/Documents`
3. Run `git clone https://github.ncsu.edu/bjdietz/bdap.git && cd bdap` 
4. Run `docker build -f Dockerfile_fed36_arm --build-arg USERNAME=$(whoami) -t fedora:bdap .` 
    - For the -f option, specify Dockerfile_ubu20_amd (based on Ubuntu 20) or Dockerfile_fed36 (based on Fedora 36) if you have an Intel chip. Specify Dockerfile_fed36_arm if you have an M1 or M2 chip.
    - To edit GROUPNAME, USER_UID, and USER_GID, pass each one using --build-arg.
    - You may also consider using a different name (-t option) to match the base image, such as focal:bdap for Ubuntu 20.
5. Wait for image to build.

# Basic usage
1. After you've built the image, you should be able to run a command like `docker run -it --rm fedora:bdap /bin/bash` to start the container and enter in a shell. The `--rm` option will remove the container once you've exited it.

# Production usage
1. Run `sed -i '' '2s/^/uuid=1234\n/' .env`, replacing 1234 with your own uuid.
2. If you're not using SCRC's born-digital working storage, you can uncomment and use the storage variables in the .env file.
3. Make sure the image name in docker-compose.yml is what you used when building your image (fedora:bdap or focal:bdap).
3. From same directory where Dockerfile is, in terminal, run `docker-compose up -d`
4. When returned to prompt, run `docker-compose exec bdap bash`
5. When done, in same directory, run `docker-compose stop`

Note: If you're committing your .env changes to your own repository, open the .gitignore file and uncomment .env.