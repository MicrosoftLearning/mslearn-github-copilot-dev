---
lab:
  title: Prepare - Configure your lab environment for GitHub Copilot exercises
  description: Review lab requirements and configure resources before starting GitHub Copilot exercises.
  duration: 15 minutes
  level: 200
  primarytopics:
    - GitHub
    - Visual Studio Code
---

# Configure your lab environment for GitHub Copilot exercises

Your lab environment must be configured for C# development using Visual Studio Code and GitHub Copilot. Access to a GitHub account with GitHub Copilot enabled is required.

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

1. Verify that the .NET 10 SDK is installed in your lab environment.

    The exercise projects target .NET 10, which is a long-term support (LTS) release. Run the following command in a terminal window to list the installed versions of the .NET SDK:

    ```dotnetcli
    dotnet --list-sdks
    ```

    The list should include a version that starts with **10.0**. If necessary, you can download the .NET 10 SDK using the following URL: <a href="https://dotnet.microsoft.com/download/dotnet/10.0" target="_blank">Download .NET 10 SDK</a>.

    > **NOTE**: The exercise projects can also run on a newer version of .NET if the .NET 10 runtime isn't installed. However, installing the .NET 10 SDK is recommended.

1. Verify that Visual Studio Code and the C# Dev Kit extension are installed in your lab environment.

    If necessary, you can download Visual Studio Code using the following URL: <a href="https://code.visualstudio.com/download" target="_blank">Download Visual Studio Code</a>

    You can install the C# Dev Kit extension using the Extensions view in Visual Studio Code.

1. Verify that you have access to a GitHub account and GitHub Copilot subscription.

    You can log in to your GitHub account using the following URL: <a href="https://github.com/login" target="_blank">GitHub login</a>.

    If you don't have a GitHub account, you can create an individual account from the GitHub login page. On the login page, select **Create an account**.

    Open the settings/profile page of your GitHub account and verify that you have access to a GitHub Copilot subscription. If you have an active subscription for GitHub Copilot Pro, GitHub Copilot Pro+, GitHub Copilot Business, or GitHub Copilot Enterprise that you can use for training, you can use your existing GitHub Copilot subscription to complete the GitHub Copilot exercises.

    If you have an individual GitHub account, but you don't have a GitHub Copilot subscription, you can set up a GitHub Copilot Free plan either from the GitHub settings page or Visual Studio Code during a training exercise.

    > **IMPORTANT**: GitHub Copilot Free is a limited version of GitHub Copilot intended for learning and evaluation purposes. It includes a monthly allowance of code completions and limited access to Copilot Chat and other AI-powered features. If you use GitHub Copilot Free outside of the training exercises, you may reach its usage limits before completing the course. Usage limits and included capabilities vary by plan and can change over time. For the current limits, see <a href="https://docs.github.com/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.
