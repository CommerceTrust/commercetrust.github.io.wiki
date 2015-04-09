### GitHub
I moved the repo to GitHub for the purpose of working faster. 

Pros:

1. We can host the site from GitHub. No need for our HostGator set up to create a sub-domain.
1. Since bamboo can build with Gulp yet, we don't need bamboo
1. I want a simple and fast deployment process. Merging into master will do this. Instant results.


### BugHerd
I'm advocating for using BugHerd for managing change request to the site. This way people can make easy annotations right in the site. It's great for dev, qa and support.


## Remember for later

### Del
Possibly include a Del task to clean root for production build.
- [gulp/docs/recipes/delete-files-folder.md](https://github.com/gulpjs/gulp/blob/master/docs/recipes/delete-files-folder.md)

### Prod
Possibly have a production build that kicks out all the necessary files to a Dist folder for easy distribution to the client. 

