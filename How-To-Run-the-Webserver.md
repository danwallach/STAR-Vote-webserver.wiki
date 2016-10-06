### Requirements
* source code
* Activator (you can get the binary from their website or you can install with Homebrew)

### Procedure
1. Navigate to the root of the repository on your local machine in terminal.

2. Run
    `activator`
in the directory. If you didn't install with Homebrew or didn't add the binary to your path, you'll have to call it with the absolute path.

3. It should load the project description and present you with another prompt. If you get an error about "fork", delete everything from the `build.sbt` file (like, make it empty). This happens because of versioning problems.

4. Type `run` into the console.

5. In a browser, navigate to `localhost:9000`. You should see the STAR-Vote webserver.