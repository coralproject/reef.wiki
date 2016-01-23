We are using Jenkins CI to create builds from github repos or from Docker Hub and deploy them on automated basis.

- Xenia application is deployed currently using Jenkins and Github.
- We have a Jenkins job that creates a build locally on CI server using GO version 1.5 and generate artifact from master repo that gets deployed by another job to each of the hosts. The job creates a web server that listens on port 4000 http://x.x.x.x:4000/1.0/query/comments_per_day
- We have a Jenkins job that takes latest artifact from build job and deploys it using ssh keys to a specified host. We have a script that restarts the xenia application by killing its PID and starting xenia back up.
- We are also implementing QA tests when generating artifacts and test the xenia app before deploying it to new hosts on automated basis ( every 30 minutes) to staging.

- Pillar application is deployed via integration between dockerhub and github. We have authorized service hook integration initiated from docker hub looking at changes in https://github.com/coralproject/pillar/server/Dockerfile When we see changes in dockerfile we automatically redeploy app on the host that houses pillar app.
- We also have Jenkins looking at updates to master branch of https://github.com/coralproject/pillar/ and if found we trigger docker deploy automatically on staging
