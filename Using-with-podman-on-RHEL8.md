# Build image
1. podman is already installed on RHEL8.
2. Change the current working directory to where you'd like the cloned directory: `cd $HOME/Documents`
3. Run `git clone https://github.ncsu.edu/bjdietz/bdap.git && cd bdap`
4. Run `sudo podman build --build-arg USERNAME=$(whoami) --network host -t ubuntu:bdap .` [verify]

# Basic usage
1. `sudo podman run -v /home/bjdietz/born_digital:/home/born_digital --network host --rm -it localhost/ubuntu:bdap /bin/bash`

# Production usage
coming soon

Note: If you're committing your .env changes to your own repository, open the .gitignore file and uncomment .env.