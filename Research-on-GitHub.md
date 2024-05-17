### Research Findings on GitHub Collaboration

* Well-established projects were more conservative in accepting pull requests (Tsay et al., 2014)
* Pull requests with many comments were much less likely to be accepted, moderated by the submitter's prior interaction in the project

### General Descriptions

*  The naive approach would be to consider each GitHub repository as its own separate project. However, we observed that in some cases, software projects are organized into multiple separate repositories on GitHub. Such repositories are conceptually and technically related, or even interdependent.
To account for this technicality, we conservatively group all repositories owned by the same GitHub user or having exactly the same name into sets of repositories, which we hereafter refer to as projects. All data about individual contributions to these repositories is then correspondingly aggregated at project level (Vasilescu et al., 2016)


### Actions on GitHub

* _Following a pull request_: The project manager has several options to "close" the pull request, including accepting the offered contribution and merging it into the project's code base or rejecting the contribution. At the same time, managers and other interested users may comment on the pull request, perhaps to suggest improvements or negotiate over the code change. Of course, project managers may also ignore the contribution, leaving the pull request "open". (Tsay et al., 2014)
* _Collaborator status_:  a collaborator for a project has direct commit access to the repository. Therefore, they do not need to perform the pull
request process in order to merge code contributions into the project. However, interviews with GitHub users indicate that many collaborators opt to create pull requests for code contributions despite having commit status. Often, this is done to allow other users to review changes before accepting the code contribution
* GitHub users make use of the number of _stars_ as a signal for community interest in the project (Dabbish et al., 2012)


