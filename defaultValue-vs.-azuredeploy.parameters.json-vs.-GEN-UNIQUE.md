We've seen some confusion around what goes in a defaultValue in an azuredeploy.json file, what goes in a azuredeploy.parameters.json file, and what the GEN-* placeholders are for. There are a couple layers at play:

General Azure Patterns
======================

defaultValues specified in an azuredeploy.json file follow that file around. So no matter how that file gets deployed (REST API, Portal/Deploy To Azure Button, Powershell, CLI, Ruby, python, Go, etc.), the value will default to that unless overwritten by something else. 

Values specified in an azuredeploy.parameters.json file are one way to overwrite defaultValues or specify missing parameter values in an azuredeploy.json file. But this is a completely optional overwrite: you don't need to use an azuredeploy.parameters.json file. For instance, in the CLI if you do `azure group create <some-stuff-here> -f azuredeploy.json` and never specify the -e flag, the azuredeploy.parameters.json file is completely ignored, any parameters with defaultValues in the azuredeploy.json file use those defaultValues, and the parameters in the azuredeploy.json file with no default are obtained by prompting the user.

Quickstart Repo Patterns
========================

In the quickstart repo, we require both an azuredeploy.json and an azuredeploy.parameters.json file. We have tooling that automatically deploys a template when a PR against that template is filed (the Travis CI component). Because certain resources (e.g. storage accounts) need unique names, we adopted the convention of the GEN-* placeholders in azuredeploy.parameters.json files for the explicit purpose of telling the CI to automatically generate unique values when testing a PR. As such, the GEN-* pattern is specific to the quickstart repo and has no affect on how the user actually deploys; the only tooling that knows how to recognize it is the CI tooling; the REST API, Portal/Deploy To Azure Button, CLI, Powershell, and all SDKs will not know what to do with such a placeholder and will likely error.

What To Put Where
=================

For parameters that need unique names, I recommend not having a defaultValue in azuredeploy.json and using GEN-UNIQUE in azuredeploy.parameters.json.

For parameters that don't need unique names, I recommend having a defaultValue in azuredeploy.json (unless it doesn't make sense to do so, e.g. for passwords) and to not put that parameter in the azuredeploy.parameters.json file at all.