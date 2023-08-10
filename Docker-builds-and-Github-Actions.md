gamera4-rodan is a package to support [Rodan](https://github.com/ddmal/rodan). It is installed into Rodan as a docker image from [ddmal/gamera4:[tag]](https://hub.docker.com/r/ddmal/gamera4). 
After making changes/merge into the main branch, follow these steps to build the image and reflect the changes on Rodan.

1. on main branch with changes: `docker build --tag ddmal/gamera4:<version>`
2. `docker push ddmal/gamera4:<version>`
3. `git tag -fa <version>`
4. `git push origin <version>`
5. In [this file on Rodan](https://github.com/DDMAL/Rodan/blob/master/python3-celery/Dockerfile#L29)  change to `FROM ddmal/gamera4:<version> AS gamera` with your new version/tag.