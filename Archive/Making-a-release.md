:warning: //Docs in progress :warning:

# Setup

Step 1) Make sure to have installed docker (if not already), See the https://www.docker.com/get-started. Docker desktop on a personal computer, (docker hub for a cloud image?).

Step 2) Following the instructions described in the [ODK](https://github.com/INCATools/ontology-development-kit), pull the ODK docker image

```
docker pull obolibrary/odkfull
```

# Create an issue for a new release

Following the ENVO [Branching and merging](https://github.com/EnvironmentOntology/envo/wiki/Adding-classes-to-ENVO#branching-and-merging) workflow create an issue for a new release and accompanying branch in which to run the following. 


# Run make prepare release

**TODO** add step if needed to generate release notes @Chris should have a script for this.

## On linux/unix:

From `envo/src/envo` run the following command:

```
./run.sh make prepare_release
```


## On windows:

```
//todo
```


# Create and Verify Pull Request

Push the branch and submit the new Pull Request on the ENVO github page. 

Double check warnings and error messages, make sure to manually fix any merge conflicts, see this [tutorial](https://stackoverflow.com/questions/36475657/is-it-possible-to-resolve-merge-conflicts-in-githubs-web-interface) about the latter. 

# Create Github Release

Click on the [Releases](https://github.com/EnvironmentOntology/envo/releases) text on the main ENVO github page. 

<img width="340" alt="image" src="https://user-images.githubusercontent.com/12255688/118802647-a9ec9900-b8a2-11eb-8432-6c81417b925d.png">

Click on the `Draft a new release` button:

<img width="1407" alt="image" src="https://user-images.githubusercontent.com/12255688/118802883-f932c980-b8a2-11eb-8849-50e85e2371f4.png">

Fill out the required fields:

<img width="1063" alt="image" src="https://user-images.githubusercontent.com/12255688/118803168-52026200-b8a3-11eb-905f-c2796b2b81ac.png">

**1) Tag version:** This should be filled out in the format `vYYYY-MM-DD` for example `v2020-06-10`

**2) Target:master** Leave this as is. 

**3) Release title:** If you are feeling inspired come up with a cleaver release title such as `Polar express`, or `Protected planet` otherwise simply use the date, for example `2020-06-10 release`

**4 Release description:** begin with the line 

```
:warning: As always, the new terms will be available after a few days as they percolate through the ether :warning: 
```

Next, optionally add Release notes. This could involve sections for items such as `New editors`, `New subsets`, as well as `Description` the latter providing a brief explanation of the new terms sets and their relevance to any appropriate research projects, funding agencies or other activities, e.g., UNESCO, UNEP etc. 

Finally paste the output of the release artifact generating script (@Chris TODO). 
