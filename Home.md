Welcome to the dotnetcore-teamcity-docker wiki!

Following are the steps followed to create a build pipeline with ASP.NET Core, Team City & Docker Hub
* Add a docker file to you solution
* Here instead of following all the usual steps like paket restore, building, publishing etc in the docker file, we will be directly using the published package and use that to create the image. This is done as in many real world scenario you might face challenges in building and publishing your project via docker due to some custom steps used.
* For the demo purpose I have created a free account on team city cloud server and create the project there.
* There I have linked my Github repo to the project repository so as to read the code