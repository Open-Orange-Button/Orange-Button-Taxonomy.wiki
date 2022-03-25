Release procedure

* A few weeks before the release, open an issue listing issues and PRs to be closed for the release.
* When all actions are complete, copy Master-OB-OpenAPI.json to a file named for the release version, e.g., Master-OB-OpenAPI-2208-0-0.json.
* Add the new file name to .gitattributes.
* Finalize the corresponding whatsnew file, e.g., 2208.0.0.rst.
* Submit a PR with the new json file, .gitattributes change, and whatsnew file.
* Merge the PR.
* Create the release with the appropriate tag, e.g., 2208.0.0

