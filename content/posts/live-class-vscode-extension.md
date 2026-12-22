---
title: "Live Class: Designing Online Tutorials Inside VS Code"
date: 2020-04-09
description: "A user interface design project where five of us tested VS Code with real users, found where they got stuck, and designed a VS Code extension for running programming tutorials online."
tags:
  - projects
  - ux
  - design
  - vscode
  - sfu
---

In User Interface Design at SFU (CMPT 363, Spring 2020), each team picked a piece of software, watched real people use it, and then designed something better. There were five of us on Team 3: Zully Comas, Myles Dawson, Carter Kelly, Vadym Martsynovskyy and me. We picked Visual Studio Code, because all of us used it every day and thought we knew where it hurt.

The term ran in three stages: usability testing, requirements and paper prototypes, then clickable prototypes and a final review.

## Watching people use VS Code

We ran usability tests with four fourth-year Computing Science students. Each one had used VS Code before, and each one did the same three tasks:

1. **Run a first program:** install the Python extension and run some example code, as a beginner would.
2. **Share a file on Slack:** install the VS Code Slack extension and post a file to a channel, the way you'd ask a senior developer for help with a bug.
3. **Share your code live:** start a Live Share session, send the link to a co-worker and find their cursor.

Even for experienced students, the results were humbling. Most had trouble finding the Python extension, and every one of them tried a different way to run their code before something worked. The Slack task went worst. Everyone had to go back to the extension's instructions, most weren't sure where the API token went, and the search box searched file contents when they expected file names. Half of them couldn't finish it. Live Share went better, but nobody used the Slack extension to send the link. They all switched to the Slack desktop app.

Two lessons came out of it. Setting up an extension is a real barrier, because people install one to do something right away, not to read a manual. And getting help from someone else meant leaving the editor and pasting code into another app.

## From problem to product

That second lesson became our project. We interviewed students about how they get unstuck, and the answer was nearly always "ask a TA". So we designed **Live Class**, a VS Code extension for running programming tutorials online:

- **Sign in with your school account:** no API tokens or links to share, because the test users struggled with exactly that. Your classes and tutorials show up already set up.
- **Tasks in the sidebar:** the instructor posts small exercises with starter code, and students work through them in the editor.
- **Request Help:** a student asks for help, and the instructor joins with a shared view of the whole editor, not just one file, so they can point at the Run button as easily as the code.
- **Chat with the instructor:** three of our four interviewees asked for it, so text chat moved to the top of the list, above voice and video.
- **Run and submit:** a built-in autograder runs the student's code and shows a score.

To keep the scope honest, we sorted every feature into must, should, could and won't. Social media integration, which we'd expected to build early on, went to "won't" once users didn't want it.

## Five paper prototypes into one

For the paper prototypes, each of us drew our own version of the student and instructor screens before we compared them. One left the sidebar alone and put the chat along the bottom, one swapped the class list for the task list once you picked a class, and one used the left sidebar the way other VS Code extensions do. We kept the sidebar layout because it felt familiar, and borrowed the best pieces from the others: a dot that shows which classes are live, a sign-in popup right after install, and sharing the whole editor rather than just the code.

We built the final design in Axure as two clickable prototypes. The horizontal one covers installing, signing in and the instructor's view. The vertical one goes deep on a single flow: a student whose Node.js server fails one autograder test asks for help. The instructor shares the screen, highlights the line that needs to change and explains in chat. The student fixes the port, runs the autograder again and sees 5/5 with a green check mark.

![The Live Class student view in VS Code: classrooms and tasks in the left sidebar, a Node.js server file open in the editor with Request Help and Submit Task buttons, the task description and a class chat on the right, and a live help session waiting to be joined at the bottom left.](/images/live-class/student-view.png)

We broke VS Code's usual look on purpose in one place. "Request Help" and "Submit Task" are bright blue buttons near the middle of the editor instead of tucked into a menu, because our users might be opening VS Code for the first time and shouldn't have to hunt for the two things they came to do.

## What the walkthrough found

We closed with a cognitive walkthrough of the help flow, stepping through it as a first-time user would. It mostly held up, but it found three gaps:

- **The Run button was still just a green arrow.** Adding the word "Run" beside it would help the people our tests showed struggling to run code.
- **The autograder result sat in the bottom status bar,** where a new user wouldn't look. A first-time popup, or showing the score next to the task, would fix that.
- **Highlights and chat messages were hard to match up** when the instructor pointed out more than one thing. Numbered highlights, or comments placed right in the code, would tie them together.

## Looking back

The walkthrough's last finding was about us. We had designed mostly for people who already knew VS Code, which is who we were, and that's why the gaps showed up for first-time users. Our own research had the same limit: everyone we tested was a fourth-year Computing Science student, everyone we interviewed already knew VS Code well, and our interview questions didn't draw out the frustrations we were looking for. I'd recruit beginners first if I did it again, since they're the ones a tutorial tool is for.

The timing also turned out to matter. By the time we handed in the final report in April 2020, classes had moved online because of COVID-19, and running a tutorial remotely was no longer a niche problem. The project never went past a prototype, but the lesson holds: watch real users first, and make the first five minutes easy.
