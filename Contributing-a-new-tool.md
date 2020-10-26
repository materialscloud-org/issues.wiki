## Steps for contributing a new tool

 1. **Registration:** Fill the [contribution form](https://www.materialscloud.org/work/tools/help).
    Materials cloud moderators will get back to you within 2 weeks.
 1. **Testing:** You get access to the Materials Cloud Platform as a Service (PaaS) infrastructure
    * Use the development platform for testing updates, before deploying them to the production platform
 1. **Review & publication:** You notify us that your tool is ready, including an example input to run.
    * Materials Cloud moderators will check your tool and get back to you with suggestions
    * Eventually, your tool is published on [materialscloud.org/tools](materialscloud.org/tools)
 1. **Maintenance:** The production instance of your tool is monitored for uptime
    * If your tool goes offline, you receive a notification email
    * If your tool is offline or dysfunctional for >3 working days in a row,
      your tool may be delisted from [materialscloud.org/tools](materialscloud.org/tools)
    * If your tool is offline or dysfunctional for >1 month, 
      your tool may be removed from the platform

## Technical documentation

### Resource limits
Targets:
 * Computations should run below 5 seconds for most inputs.
 * Limit input options in order to keep the runtime under 1 minute.
   If your app needs to run longer, please explain in the contribution form.
 * Keep peak memory consumption below 4GB

Hard limits:
 * <4 CPUs
 * <8GB RAM
   
### Supported technologies

We use the [dokku](http://dokku.viewdocs.io/dokku/) platform, which enables you to deploy your tool from a git repository directly to a docker container on the platform, made available via a subdomain `myapp.materialscloud.io`.

We support any single-container application using:

 1. [heroku buildpacks](https://devcenter.heroku.com/articles/getting-started-with-python?singlepage=true#prepare-the-app)
    * You may need to add a `Procfile` to your repository  
      [Voilà example](https://voila.readthedocs.io/en/stable/deploy.html?highlight=render#deployment-on-heroku)
 1. Dockerfiles
    * No changes to the repository needed if the app is served at port `5000`.  
      In order to configure port forwarding in dokku, see the Deployment section below.

Note: [Binder](https://mybinder.org/) applications are currently not supported out-of-the-box, but adding support for a heroku buildpack typically amounts to adding a one-line [Procfile](https://devcenter.heroku.com/articles/procfile#the-web-process-type) to the repository.


In order to build your application, you may want to consider the following frameworks:

 1. [tools-barebone](https://github.com/materialscloud-org/tools-barebone): a template based on [flask](https://flask.palletsprojects.com), that is compatible with the Materials Cloud look & feel
 1. [voila](https://voila.readthedocs.io/): a way to create a web application directly from your Jupyter notebook
 1. [plot.ly dash](https://github.com/plotly/dash): a Python framework for building analytical web applications 
 1. [panel](https://github.com/holoviz/panel): a dashboarding app solution for python from the [bokeh](https://bokeh.pydata.org/) ecosystem
 1. ...

### SSH configuration

As part of the contribution form, you have sent us a public SSH key, which will allow you to deploy & inspect your app.
Let's call the key pair `id_rsa` and `id_rsa.pub`, and your app `myapp`.

Add the following to your `~/.ssh/config` file:
```
Host matcloud.xyz materialscloud.io
  Hostname %h
  IdentityFile ~/.ssh/id_rsa
```
`matcloud.xyz` is the *development platform*  and `materialscloud.io` is the *production platform*.

After this, you should be able to query the version of the dokku platform:
```
$ ssh -t dokku@matcloud.xyz version
dokku version 0.21.1
```

### Deployment

In the git repository containing your application, run:

 1. `git remote add dev-dokku dokku@matcloud.xyz:myapp`
 1. `git push dev-dokku`

That's it! Read the logs for instructions on how to access your app.

If your app is served on a port different from `5000`, e.g. `8000`, you will need to specify the port mapping using:

 1. `ssh -t dokku@matcloud.xyz proxy:ports-set myapp http:80:8000` (for http)
 1. `ssh -t dokku@matcloud.xyz proxy:ports-set myapp https:443:8000` (for https - you need to do both since http will redirect to https)

Other useful commands:

 1. View logs: `ssh -t dokku@matcloud.xyz logs myapp`
 1. Enter container: `ssh -t dokku@matcloud.xyz enter myapp`
