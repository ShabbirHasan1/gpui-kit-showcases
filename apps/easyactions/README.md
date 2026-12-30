# EasyActions

EasyActions is a native Linux app for running GitHub Actions across a whole organization. It is made for teams with many repositories that start the same pipelines again and again, and want to do it from one window instead of opening a page for each repository.

![The repository list, with four repositories ticked and ready to run](preview0.png)

## Every repository in one list

Each row shows a repository, its branch, its pipeline and the state of its last run: queued, in progress, waiting for approval, succeeded, failed or cancelled. Find a repository by name, filter by visibility or language, and sort by last push or by name. The app remembers the pipeline you picked for each repository.

## Many pipelines, one start

Tick the repositories you want, change the branch or the pipeline where you need to, and start everything together. It works with the workflows that can be started by hand on GitHub.

## A clear question first

Before anything starts, the app lists exactly what will run: the repository, the pipeline, its workflow file and the branch. A default branch often deploys to production, so those lines are marked, and you type the name of the organization to confirm.

![The question before four pipelines start, three of them on a default branch](preview1.png)

## Followed to the end

Runs started from the app are followed live until they finish, even when the window is behind others. If GitHub gives no answer to a start, the app says that it is not confirmed and never sends it again by itself.

![Four started pipelines in the dark theme: one queued, two in progress, one finished](preview2.png)

## Careful with access

You sign in with GitHub in your browser, then type a 6-digit code once a day. The app talks to your own EasyActions server: GitHub tokens stay encrypted on that server and never reach the app. Your sign-in is kept in the password storage of your system.

## Mouse or keyboard, light or dark

Finding a repository, moving in the list, ticking, running and refreshing all have a key. The window follows the light or dark setting of your system, and one button switches it.

## Status

The desktop app is in development. Today it finds repositories, starts pipelines and follows them. Stopping a run, running it again, reading its logs and filling in workflow inputs are not in the app yet. It runs on Linux and needs a self-hosted EasyActions server. The first setup, the dashboard and the administration stay on the EasyActions website, and the app links to them.

EasyActions is open source under the Apache 2.0 license.

[Source code](https://github.com/Mask-AI-FR/EasyAction)
