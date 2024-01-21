# General
Versioning software is a crucial aspect of software development that helps track changes, manage releases, and communicate with users and other developers. There are several widely used versioning schemes, and the choice often depends on the project's specific needs and conventions. For this project, we will use the most widely used versioning scheme, Semantic Versioning.

## Semantic Versioning (SemVer)
Semantic Versioning is a widely adopted versioning scheme that uses a three-part version number, such as MAJOR.MINOR.PATCH. Ex: 2.3.1
    * Increment the MAJOR version for incompatible API changes.
    * Increment the MINOR version for backward-compatible features.
    * Increment the PATCH version for backward-compatible bug fixes.

# Software Versioning on GitHub
In GitHub, versioning is closely tied to using Git, a distributed version control system. Here are the key aspects of versioning software using GitHub:

## Git Tags
Git allows you to tag specific points in your commit history as important. These are called "tags" and are often used for versioning.

To create a tag in Git, you can use the following command:
```
git tag -a v1.0.0 -m "Version 1.0.0"
```

Replace <tag-name> with the name of your tag. For example, if your tag is named "v1.0.0," you would use git push origin v1.0.0.

## Releases on GitHub
GitHub provides a Releases feature that allows you to package software releases and associate them with Git tags.

To create a release on GitHub:
- Navigate to the repository on GitHub.
- Go to the "Releases" tab.
- Click on "Draft a new release" or "Create a new release."
- Choose the tag you want to associate with the release.
- Provide a title, description, and any other necessary information.
- Publish the release.

## Semantic Versioning (SemVer)
    * Since we are following Semantic Versioning, you can create Git tags with version numbers like "v1.0.0" and use GitHub Releases to document each release.
    * GitHub provides a space for release notes and assets (such as binaries or installers) to be attached to each release.

## Release Notes
    * When creating a release on GitHub, it's a good practice to include release notes. This helps users and contributors understand what changes have been made in the release.
    * Mention any breaking changes, new features, or bug fixes in the release notes.

## Branching
    * You must have a stable branch (e.g., main or master) where the latest stable version is located, and feature branches for ongoing development. For our project, the branch named ‘Main’ is where you can find the latest stable version.

## GitHub Actions
    * You can use GitHub Actions to automate the release process. For example, you can set up workflows to automatically create releases and update version numbers based on specific triggers, such as merged pull requests to the main branch.

# General Step-by-Step Guide
When you want to create a tag using the git tag command, it's generally a good practice to do it on a stable point in your codebase. This often means you would create a tag on a specific commit that represents a release or a stable version of your software.

Here are the general steps you might follow:
1. Ensure you are on the branch where you want to tag a specific commit.
    * If you are working with a versioned release (e.g., v1.0.0), it's common to have a stable branch (like main, master, or release branch) where you merge all the changes for a particular release.
    * Before creating a tag, you should be on this stable branch. You can switch to the branch using:
```
git checkout main
```

Replace main with the name of your stable branch.

2. Ensure the code is in a stable state.
    * Before you create a tag, please make sure that the code is in a state that you want to release. All the features, bug fixes, and changes for the specific release should be included in the branch.

3. Identify the commit you want to tag.
    * Use git log or other Git commands to find the commit hash of the version you want to tag.

4. Create the tag.
    * Once you are on the correct branch and have identified the commit, use the git tag command:
```
git tag -a <tag-name> -m "Version 1.0.0" <commit-hash>
```

Replace <tag-name> with the name of your tag. For example, if your tag is named "v1.0.0," you would use git push origin v1.0.0.
Replace <commit-hash> with the actual commit hash.

5. Push the tag to the remote repository (if needed).
    * If you want to share the tag with others, you'll need to push it to the remote repository:
```
git push origin <tag-name>
```

Replace <tag-name> with the name of your tag. For example, if your tag is named "v1.0.0," you would use git push origin v1.0.0.