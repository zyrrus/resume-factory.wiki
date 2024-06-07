## Initial Setup

These steps are only necessary for the first time you have to get this project running on a machine.

1. Install WSL and Docker

   - [WSL installation](https://learn.microsoft.com/en-us/windows/wsl/install#install-wsl-command)
   - [Docker installation](https://docs.docker.com/desktop/install/windows-install/)

2. Clone the repo with `git clone https://github.com/zyrrus/resume-factory.git`
3. Run `npm i` in the project root
4. Copy the contents of `.env.example` into a new file called `.env`
5. Follow the instructions in the `.env` file to get a value for `NEXTAUTH_SECRET`

## Dev Setup

These steps will have to be followed after the initial setup and every time you want to work on the project in the future.

1. Start database (not always necessary)
   1. Open Docker Desktop to start running it
   2. Start `wsl` and run `./start-database.sh` in a terminal
   3. Say `y` when asked about generating a password
2. Start the project by running `npm run dev` in a separate terminal