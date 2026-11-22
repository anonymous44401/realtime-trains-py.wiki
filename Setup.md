# Setting up the **realtime-trains-py** package

Depending on how you want to run realtime-trains-py, there are a few things that you need to do before you can start using it. To get help that's specific to your needs, read through the section below, then click one of the links to get directed to the right place.

### Let's get started!

You can skip the step below if you've [forked, cloned or downloaded this repository onto your device](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#setting-up-the-package-locally).

Before you start, you need to make sure the package is installed on your machine. Make sure you're running the latest version for the most optimised experience. You'll also need a compatible version of python. realtime-trains-py is compatible with Python 3.10 and newer. Python 3.15 is recommended for the best experience.

To install, run the following code in your terminal.

```
py -m pip install --upgrade realtime-trains-py
```

Some external required packages will be automatically installed when you install `realtime-trains-py`. These are:

- [requests](https://pypi.org/project/requests/)
- [tabulate](https://pypi.org/project/tabulate/)

`requests` is used to send API requests. `tabulate` is used to format tables for simple mode.

---

# Initialising

[I've forked, cloned or downloaded this repository onto my device](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#setting-up-the-package-locally)

Forking, cloning or downloading this repository onto your device allows you to edit the code to suit your own needs. This also allows you to contribute to the repository by submitting a pull request. This setup option is recommended for users who have a very good understanding of Python.

[I'm using the package in my terminal](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#setting-up-the-package-in-your-terminal)

Installing this package using pip in your terminal is a great option, as the pip will have the most up-to-date code and be 100% what you see on this repository. This setup option is recommended for users who have a good understanding of Python.

[I'm using the package in a file](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#setting-up-the-package-in-a-file)

Installing this package using pip is the recommended option, as pip will have the most up-to-date code and be 100% what you see on this repository. This setup option is recommended for users who do not have a good understanding of Python.

---

## Setting up the package locally

> [!WARNING]
> If you would like to contribute to this project by submitting a pull request, please ensure that your local copy of the repository is thoroughly reviewed and free of any sensitive or personal information. This includes, but is not limited to, usernames, passwords, API keys, or any other credentials that might compromise your security or the integrity of the repository.
>
> Keep in mind that all pull requests are public and can be viewed by anyone on the internet once submitted. To protect your privacy and maintain your personal security, double-check your code and configuration files before making any changes public.  
> Not all submitted pull requests will be merged into the main branch. Any pull requests that contain sensitive or personal information will NOT be merged into the main branch.
>
> By following these guidelines, you help keep the project secure and maintain a professional standard for collaboration within the community. If you are unsure about the process or need assistance, feel free to check the [GitHub documentation on pull requests](https://docs.github.com/pull-requests) or reach out to the repository maintainers for guidance. You can also check out our contributing policy and join the discord server.

---

To start, you need to initialise the package in your file. To do this, you'll need to create a new Python file called `[your_file].py`. In this file, you'll need to import `__init__` and assign `RealtimeTrainsPy()` to a variable of your choosing, like below. You should do this for any new python files you create.

You may also need to import `sys` and append the path to realtime-trains-py to ensure you're running code from the cloned repository as opposed to the code on pip.

Next you need to install the requirements. To do this, run:

```
py -m pip install -r requirements.txt
```

You can run this in your terminal.

Two external required packages will be automatically installed. These are:

- requests
- tabulate

Your file should look like this:

```py
import sys
sys.path.append("path/to/folder/realtime-trains-py/src/realtime_trains-py")

from __init__ import RealtimeTrainsPy

rtt = RealtimeTrainsPy(
    request_token="<YOUR_REQUEST_TOKEN>",
    complexity="<your_complexity>" # Remember, complexity is optional
)
```

Make sure you change the `request_token` field for your own authentication details!

When you initialise `RealtimeTrainsPy`, you can provide 1 or 2 arguments. These are:

- Your [complexity](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity) (optional)

- Your request token (required)

[Don't have a request token?](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#i-dont-have-a-request-token)

This will allow you to begin using the package. Check out our [documentation](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation) for step-by-step guides on how to do this. You can also have a look at the [examples](https://github.com/anonymous44401/realtime-trains-py/wiki/Examples).

Your final step is the try running the program. If you have followed this setup guide correctly, you shouldn't receive any [errors](https://github.com/anonymous44401/realtime-trains-py/wiki/Errors). If you receive an error, re-read the setup guide and [report an issue](https://github.com/anonymous44401/realtime-trains-py/issues) with realtime-trains-py on GitHub.

That's all you need to know to set up the package locally on your device. Any other queries you have will likely have answers already on this wiki. If you're still unsure, head to either the discussions or issues page to check for community-created answers.

---

## Setting up the package in your terminal

When you open your terminal, make sure you're running `python`, or you won't be able to do anything. On Windows, you can do this by simply typing `py` and pressing enter.

Start by typing the following line into your terminal. Make sure you click enter afterwards.

```py
from realtime_trains_py import RealtimeTrainsPy
```

For the next part, you'll need a username and password. [I don't have a username or password](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#i-dont-have-a-request-token).

Run the command below - make sure you change the credentials to your ones or you'll get an error when you press enter.

```py
rtt = RealtimeTrainsPy(
    request_token="<YOUR_TOKEN>",
    complexity="[select_type]"
)
```

When you initialise the package, you can provide 1 or 2 arguments. These are:

- Your [complexity](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity) (optional)

- Your request token (required)

[Don't have a username or password?](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#i-dont-have-a-username-or-password)

This will allow you to begin using the package. Check out our [documentation](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation) for step-by-step guides on how to do this. You can also have a look at the [examples](https://github.com/anonymous44401/realtime-trains-py/wiki/Examples).

Your final step is the try running the program. If you have followed this setup guide correctly, you shouldn't receive any [errors](https://github.com/anonymous44401/realtime-trains-py/wiki/Errors). If you receive an error, re-read the setup guide and [report an issue](https://github.com/anonymous44401/realtime-trains-py/issues) with realtime-trains-py on GitHub.

That's all you need to know to set up the package in a file. Any other queries you have will likely have answers already on this wiki. If you're still unsure, head to either the discussions or issues page to check for community-created answers.

---

## Setting up the package in a file

Running the realtime-trains-py package using pip will require you to implement a few things before you can start.

To start, you need to initialise the package in your file. To do this, you'll need to create a new Python file called `[your_file].py`. In this file, you'll need to import `realtime_trains_py` and assign `RealtimeTrainsPy()` to a variable of your choosing, like below.

```py
from realtime_trains_py import RealtimeTrainsPy

rtt = RealtimeTrainsPy(
    request_token="<YOUR_TOKEN>",
    complexity="[select_type]"
)
```

When you initialise the package, you can provide 1 or 2 arguments. These are:

- Your [complexity](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity) (optional)

- Your request token (required)

[Don't have a username or password?](https://github.com/anonymous44401/realtime-trains-py/wiki/Setup#i-dont-have-a-username-or-password)

This will allow you to begin using the package. Check out our [documentation](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation) for step-by-step guides on how to do this. You can also have a look at the [examples](https://github.com/anonymous44401/realtime-trains-py/wiki/Examples).

Your final step is the try running the program. If you have followed this setup guide correctly, you shouldn't receive any [errors](https://github.com/anonymous44401/realtime-trains-py/wiki/Errors). If you receive an error, re-read the setup guide and [report an issue](https://github.com/anonymous44401/realtime-trains-py/issues) with realtime-trains-py on GitHub.

That's all you need to know to set up the package in a file. Any other queries you have will likely have answers already on this wiki. If you're still unsure, head to either the discussions or issues page to check for community-created answers.

---

## I Don't have a Request Token

To get a username and password, head over to the [api portal](https://api-portal.rtt.io/welcome/) and select register. Follow the appropriate steps on the site.

Once logged in, you'll be directed to the API home page. This page shows you your API auth credentials - these are the details you'll use to access the API.

You'll need to copy the token into the `request_token` field.

The portal does mention that you should use that token to request an access token. `realtime-trains-py` will request an access token on your behalf and automatically request a new one when your current access token expires.

> [!CAUTION]
> Keep your request_token private.
