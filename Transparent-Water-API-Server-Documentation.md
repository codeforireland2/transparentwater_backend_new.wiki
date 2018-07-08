# API documentation
If the server is already up and running, you can see the [API documentation](https://transparentwaterapi.docs.apiary.io/).

# Getting the server up and running locally
The following instructions are for Linux and OS X command line. If you are on Windows, perhaps see about installing the [Linux subsystem on Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Alternatively you can figure out how to do the following steps with GUI tools.

1. Install Docker. See instructions at https://docs.docker.com/install/ . If you have Docker installed, make sure that it is running.
2. Create a new, empty directory for the project
3. > git clone https://github.com/codeforireland2/transparentwater_backend_new.git
4. Move into the cloned repository and
5. > npm run preparedocker
6. > npm run startdocker
7. You will see some funky messages until things stabilize because of server and database startup [race conditions](https://en.wikipedia.org/wiki/Race_condition). This is normal. Services should be available within thirty seconds.

If everything worked out fine, you should see the API and MongoDB servers running after you run _docker ps_ on the command line. The API server should be accessible in port 8080. You can also connect to the docker container shell by running _docker exec -it mycontainername bash_ . You can stop the server with CTRL+C or with _npm run stopdocker_ .
