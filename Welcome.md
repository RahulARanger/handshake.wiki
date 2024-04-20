
Welcome to Handshake Docs! 📔

Here, you'll dive into everything you need to know about Handshake:

✨ Learn the ropes of Handshake to kickstart your project.  
✨ Discover its perks for your Test Automation Framework.  
✨ Experience the beauty of its reports. 😊  


## What's Handshake All About? 🫱🏻‍🫲🏾

It's a Test Reporter for Automation frameworks. The idea is to build a common (in progress) custom reporter for all possible test frameworks which would store the test results and generate HTML reports. so, if we have multiple automation frameworks in use, we can use the existing setup for test reports and still see similar reports.

## Aim 🎯

- [ ] Bring this architecture or idea to life.
- [ ] Deliver real-time reports.
- [ ] Ensure compatibility with multiple Test Automation frameworks.
- [ ] Offer maximum configuration.

## Installing Handshake 📦

Before diving into installation, it's worth getting acquainted with Handshake's architecture. Check out this [page]() for more insights.

### Setting up Handshake Server

To begin, let's ensure you have Python downloaded. Since the handshake-server operates as a Python package, head over to [Python's official website](https://www.python.org/downloads/) and install either version `3.11` or the latest `3.12`.

> **Tip:** Stick to version `3.12` for the smoothest experience.

> **Note:** Versions below `3.11` might cause compatibility issues.

***

#### Creating a Virtual Environment (Venv) [Recommended]

For a clean installation, setting up a virtual environment is highly recommended. Navigate to your project's root directory and create a new venv using a command like `python -m handshake`.

> **Why Venv?** It won't mess with your global Python packages.  

> [Learn More](https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments)

#### Activating Venv

Activate your virtual environment using:

- On Windows: `[venv-path]\Scripts\activate`
- On Unix or MacOS: `source [venv-path]/bin/activate`

Activating Venv. allows connection with Handshake. When using this test reporter, remember to run your tests within the terminal with Venv activated.

> [More Info](https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments:~:text=Once%20you%E2%80%99ve%20created%20a%20virtual%20environment%2C%20you%20may%20activate%20it.)

#### Installing Handshake Package

Now, install the `handshake` package from PyPI using `pip install handshake`. If you're using Venv, make sure to activate it first.

#### Verifying Installation

To ensure everything's set up correctly, try running `handshake --version` in your terminal. You should see a message like this:

> **handshake, version 0.3.2, DB: 7**

And there you have it! 🚀


Rest of the installation process are framework-specific, you can find the map here.
