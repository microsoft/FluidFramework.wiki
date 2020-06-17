## Submitting Issues

On the Fluid Framework repo, any code submissions are tracked using associated issues that describe what the code is fixing. We keep a backlog of all of these issues on our GitHub [Issues](https://github.com/microsoft/FluidFramework/issues) page.

Code is not the only way to contribute to the repo! We would love to hear your ideas and feedback as well. Logging detailed issues is a great way of introducing ideas to the Fluid Framework community as it opens up the floor for discussion amongst other members who might also be looking for a similar solution.

Issues are also a great way to log bugs, both for code and for the documentation itself. Fluid Frameworks has many moving parts and, as such, there are many novel scenarios that developers will face. By promptly logging any bugs you face, it alerts the team to potential problems before they are exposed any further. Logging detailed repro steps with screenshots and descriptions ensure that it is easy for a developer to recreate the circumstances that caused the bug to happen.

### How to Log Issues

Prior to logging issues of any type, please search the GitHub issues list to see if it already exists or not. If so, please add information in the form of comments to the existing issue instead of creating a new one.

To create a new issue,

1. Open the [New Issue](https://github.com/microsoft/FluidFramework/issues/new/choose) page and pick the type of issue you are going to be creating.

![New Issue](contributing/issue.PNG)

* Bug report - For reporting a defect in the Fluid Framework codebase. Use this to report an issue that is causing the code to 
    * throw an unhandled error
    * not work as described
    * have a regression from the prior version, without any deprecation notice
* Documentation issue - For reporting mistakes in the wiki or the Fluid Frameworks official [documentation](https://aka.ms/fluid). These can be typos, broken links, missing images, or unclear/missing instructions.
* Feature request - For introducing a novel concept to Fluid Frameworks. This should include a possible plan for implementation.
* Work item - For logging general work items to track work in Fluid Frameworks
* Report a security vulnerability - For reporting any security leaks. These should not be logged on GitHub and will redirect you [here](https://github.com/microsoft/FluidFramework/security/policy)
* Question - To ask and answer questions on [StackOverflow](https://stackoverflow.com/questions/tagged/fluidframework) related to FluidFrameworks

2. Once you select a format, you will see that it wil open up a new draft issue that is pre-filled using a template based on the type of issue that you have picked. For example, on creating a bug report, we see

![New Issue Template](contributing/new-issue-temp.PNG)

* Description - In the main description text box under "Write", you will see that there is already some text to set up the scaffolding for a full bug report. This would include a description of the bug itself, repro steps, logs, etc. Similarly, each issue type has a template that will guide you on properly filling in that respective issue.

* Assignees - This is who will be working on fixing the bug. Prior to writing any code, we always advise developers to file an issue that their code Pull Request will eventually reference. This allows everyone to know that this issue is actively being developed on and who is working on it. Those developers can simply assign themselves here. For those who are simply reporting the issue, feel free to leave this blank and it will eventually be picked up by the development team.

* Labels - These allow issues affecting a specific area or of a certain type to be easily grouped together. Please refrain from creating new labels and use the existing ones whenever possible to allow the issues to be effectively managed.

* Projects - If this issue is part of a longer term project involving multiple issues, please add that here to link the [project](https://github.com/microsoft/FluidFramework/projects).

* Milestones - Add any timelines this issue should be closed by. Can usually just be left unmarked and will be set by the development team.

* Linked pull requests - Any code submissions that affect or close this issue should be referenced here.

3. Click on submit new issue once all needed fields have been filled out to post it and add it to the [Issues](https://github.com/microsoft/FluidFramework/issues) list to be picked up by a developer.