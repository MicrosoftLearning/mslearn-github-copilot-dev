---
lab:
  title: Prepare - Configure your lab environment for GitHub Copilot exercises (Python)
  description: Review lab requirements and configure resources before starting GitHub Copilot exercises.
  duration: 20 minutes
  level: 200
  primarytopics:
    - GitHub
    - Visual Studio Code
---

# Configure your lab environment for GitHub Copilot exercises

Your lab environment must be configured for Python development using Visual Studio Code and GitHub Copilot. Access to a GitHub account with GitHub Copilot enabled is required.

Complete the following steps to verify that your lab environment is configured correctly:

1. Verify that Git version 2.48 or later is installed in your lab environment.

    Run the following command in a terminal window to check the installed version of Git:

    ```bash
    git --version
    ```

    If you're running Windows and you want to update Git, you can use the following command:

    ```bash
    git update-git-for-windows
    ```

    If necessary, you can download Git using the following URL: <a href="https://git-scm.com/downloads" target="_blank">Download Git</a>.

1. Verify that Python 3.10 or later is installed in your lab environment.

    Run the following command in a terminal window to check the installed version of Python:

    ```bash
    python --version
    ```

    > **NOTE**: The exercises use the `python` command. On macOS and Linux, the command might be named `python3` instead. If `python` isn't found, use `python3` wherever the exercises use `python`.

    If necessary, you can download Python using the following URL: <a href="https://www.python.org/downloads/" target="_blank">Download Python</a>. To configure Python in Visual Studio Code, see <a href="https://code.visualstudio.com/docs/python/python-tutorial" target="_blank">Getting Started with Python in VS Code</a>.

1. Install the pytest testing framework.

    The unit testing exercises use pytest, which isn't included with Python or the Python extension for Visual Studio Code. Run the following command in a terminal window to install pytest:

    ```bash
    python -m pip install pytest
    ```

    To verify the installation, run the following command:

    ```bash
    python -m pytest --version
    ```

    > **NOTE**: On some macOS and Linux systems, installing packages into the system Python returns an `externally-managed-environment` error. If you see this error, create and activate a virtual environment, and then install pytest into it. For example: `python3 -m venv ~/copilot-labs-venv`, then `source ~/copilot-labs-venv/bin/activate`, then `python -m pip install pytest`. Activate the same virtual environment, and select it as the Python interpreter in Visual Studio Code, whenever you complete a Python exercise.

1. Verify that Visual Studio Code and the Python extension are installed in your lab environment.

    If necessary, you can download Visual Studio Code using the following URL: <a href="https://code.visualstudio.com/download" target="_blank">Download Visual Studio Code</a>

    You can install the Python extension using the Extensions view in Visual Studio Code.

1. Verify that you have access to a GitHub account and GitHub Copilot subscription.

    You can log in to your GitHub account using the following URL: <a href="https://github.com/login" target="_blank">GitHub login</a>.

    If you don't have a GitHub account, you can create an individual account from the GitHub login page. On the login page, select **Create an account**.

    Open the settings/profile page of your GitHub account and verify that you have access to a GitHub Copilot subscription. If you have an active subscription for GitHub Copilot Pro, GitHub Copilot Pro+, GitHub Copilot Business, or GitHub Copilot Enterprise that you can use for training, you can use your existing GitHub Copilot subscription to complete the GitHub Copilot exercises.

    If you have an individual GitHub account, but you don't have a GitHub Copilot subscription, you can set up a GitHub Copilot Free plan either from the GitHub settings page or from Visual Studio Code during a training exercise.

    > **IMPORTANT**: GitHub Copilot Free is a limited version of GitHub Copilot intended for learning and evaluation purposes. It includes a monthly allowance of code completions and limited access to Copilot Chat and other AI-powered features. If you use GitHub Copilot Free outside of the training exercises, you may reach its usage limits before completing the course. Usage limits and included capabilities vary by plan and can change over time. For the current limits, see <a href="https://docs.github.com/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.
