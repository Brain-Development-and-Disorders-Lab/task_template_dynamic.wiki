# Setup - Server installation

_Note: All actions (unless explicitly specified) in this part of the guide must be done on the virtual machine._

## Copying files

After integrating the server template of choice with your custom functions, the next step is to copy all the server-related files onto the virtual machine. If you have used version control (e.g. GitHub) to manage your code, this should just be a matter of cloning the repository onto the virtual machine.

### Cloning a repository

Depending on the privacy of the repository on GitHub, there are two potential methods to clone the repository. Before cloning the repository, setup a directory on the virtual machine that can be easily located to store the files and navigate into that directory.

To clone a public repository:

1. Obtain the `*.git` URL from the repository. You can find this by clicking the green `Code` button in the top-right corner of the file view. Copy the HTTPS link.
2. Simply use the `git` commandline interface to run the command: `git clone <url>`, substituting `<url>` for the URL from step 1.

To clone a private repository:

1. Install the GitHub CLI tool from [here](https://cli.github.com). Use the [installation guide](https://github.com/cli/cli#installation) for your system.
2. Run the command `gh auth login` to login to the GitHub account with ownership of the private repository.
3. Obtain the `*.git` URL from the repository. You can find this by clicking the green `Code` button in the top-right corner of the file view. Copy the HTTPS link.
4. Run the command `gh repo clone <URL>` to clone the private repository into a directory. Substitute `<URL>` with the `*.git` URL from step 3.

After downloading all files, a new directory will be present containing all of the files from the repository. Navigate into the cloned repository directory before continuing.

### Alternative methods

For alternate file transfer methods, the cloud platform containing the virtual machine will likely have documentation for using tools such as `scp` or `sftp` to transfer the server files.

## Installing dependencies

### R

There are multiple dependencies required to run the R version of the server. After ensuring that R is installed on the virtual machine, use the following command, substituting `<package>`, with the name of the package to install.

```Shell
$ Rscript -e "install.packages('<package>')"
```

The following packages are the minimum requirements of the R server template file included in this repository:

- `logger`
- `jsonlite`
- `RestRserve`

## Installing dependencies

### Python

To ensure all depedencies are present for the Python version of the server, use your Python package manager to install the following packages:

- `flask`

## Updating files

If you make changes to the server files on your computer, you will need to complete some steps to ensure the changes are synchronized to the virtual machine:

1. Push the changes from your computer to GitHub;

2. Log onto the virtual machine;

3. Navigate to the directory containing the files originally from GitHub.

4. Kill any running processes associated with the server files:

    1. Use the `top` or `htop` tools to view all running processes.

    2. Record the PID (process ID) of the server process (typically a 4- or 5-digit number).

    3. Run the command `sudo kill <PID>` to end the server process (substituting the PID into the `<PID>` field).

5. Inside this directory, use the `git pull` command to retrieve the most recent changes onto the virtual machine.
