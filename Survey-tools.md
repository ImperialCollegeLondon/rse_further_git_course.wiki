## Survey tool options to use during the Intermediate Git and GitHub course

This wiki is developed based on issue [#58](https://github.com/ImperialCollegeLondon/intermediate_grad_school_git_course/issues/58).

## Using Teams Polls (preferable during online delivery of the course)

- Survey questions can be created [Polls in Teams](https://support.microsoft.com/en-gb/office/poll-attendees-during-a-teams-meeting-9923b7d4-ea97-4aa2-b8b8-b45fefe7d454).
- Steps to create the polls:
    - It is possible to create poll drafts during the live meeting. 
    - Click on "chat with participants"
    - Then click on the + sign
    - Click on "open app"
    - Create the appropriate poll question and add the options then click on "save as draft"
    - Add more questions using "new poll" button (and save them as draft) [The draft poll questions will have a "green draft" title on them]
    - Click on "Launch" to open a specific poll question for the audience [When a specific question is launched, it will have a "red live" title on it]
    - Change to "view results" to see the responses
    - Once done "close the poll" [A question that is closed will have a "grey closed" title on it]
    - Repeat the above to launch each question in the poll
- Test the [Adaptive Card Code](https://www.reddit.com/r/AutomateYourself/comments/12agf4g/help_automate_a_weekly_poll_in_a_teams_chat_using/) for scripted Teams chat polls.

Note: Some students couldn't see the polls, only saw this message "To see this poll, go back to your meeting or the Polls app"

## Using Mentimeter (preferable during in-person delivery of the course)

There is a draft version of this (not all text from questions can fit - needs updating)

https://www.menti.com/aleiadx398v9

## Survey questions

1. Please choose the option that best reflects your level of experience with Git
- I use Git regularly without branches
- I use Git regularly with branches
- I use Git occasionally (when I remember)
- I haven't used Git before

 2. Belinda has downloaded a Git repository from a colleague to start her research. She runs "git log" to see the development history of the code. The most recent commit catches her eye and she uses "git show" to see what code changes were made. After mulling things over she thinks this commit has introduced a bug. She runs "git reset --hard HEAD^" to remove the most recent commit then gets on with her work developing the code. Was this a good idea?
 - Yes
 - No   <--- Correct answer

3. When resolving a merge conflict which version of the code should you keep?
- The version from master (the original is always best)
- The version from my branch (I need my changes included)
- Not necessarily either   <--- Correct answer

4. Pick the false statement.
- A good README file helps others find and use my code
- If I make my project private nobody can see my code except me (and people I choose)
- If I make my project public people can do whatever they want with my code
- Without a CITATION file people won't know how to cite my work

5. You have copies of the same repository on two different computers and on GitHub. You make a new branch then add some commits to the repository on computer A. What commands would you need to run to get the new branch on computer B?
- On A: "git push -u origin branch", On B: "git fetch" and "git checkout branch"   <--- Correct answer
- On A: "git pull -u origin branch", On B: "git push"
- On A: "git push -u origin branch", On B: "git clone"
- On A: "git push -u origin branch", On B: "git pull -u origin branch"

### Mapping questions with episodes

The questions above are mapped to the episodes as follows:

- Q.1. -> At the **start** of the episode on branching and merging
- Q.3. -> At the **end** of the episode on merging conflicts
- Q.2. -> At the **end** of the epi on rewriting history with git
- Q.5. -> At the **end** of the epi on pulling and pushing 
- Q.4. is based on the content from the Intro course (Ep. sharing your code). Alex's recommendation: _"maybe while we're talking about collaboration it might a useful opportunity to remind people that they need to include a licence file if they want others to actually be able to use their code"_

## Breakout rooms in Teams (for online delivery of the course)

For the collaborative development exercise (last episode) in the intermediate course, the breakout rooms on Teams can be used. The breakout rooms allow you to automatically or manually add people to a selected number of rooms. Once the organiser opens the room, people are invited to them and each room also gets a dedicated Teams chat (Saranjeet couldn't see the room chats until Alex tagged her in the room chats, maybe because she created the rooms or perhaps somehow she missed seeing this room chat option on her screen)
