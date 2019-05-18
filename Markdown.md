## Basic writing and formatting syntax

Create sophisticated formatting for your prose and code on GitHub with simple syntax.

#### Syntax Guide

* [Headings](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#headings)
* [Styling text](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#styling-text)
* [Quoting text](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#quoting-text)
* [Quoting code](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#quoting-code)
* [Links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#links)
* [Section links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#section-links)
* [Relative links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#relative-links)
* [Lists](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#lists)
* [Task lists](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#task-lists)
* [Tables](https://help.github.com/en/articles/organizing-information-with-tables)  —  <sup>New</sup>
* [Mentioning people and teams](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#mentioning-people-and-teams)
* [Referencing issues and pull requests](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#referencing-issues-and-pull-requests)
* [Content attachments](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#content-attachments)
* [Using emoji](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#using-emoji)
* [Paragraphs and line breaks](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#paragraphs-and-line-breaks)
* [Ignoring Markdown formatting](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#ignoring-markdown-formatting)

<br />

**[Headings](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#headings)**
---
To create a heading, add one to six `#` symbols before your heading text. The number of `#` you use will determine the size of the heading.

**[Styling text](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#styling-text)**
---
You can indicate emphasis with bold, italic, or strikethrough text.

**[Quoting text](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#quoting-text)**
---
You can quote text with a `>`.

**Tip:** When viewing a conversation, you can automatically quote text in a comment by highlighting the text, then typing `r`. You can quote an entire comment by clicking , then **Quote reply**. For more information about keyboard
shortcuts, see "[Using keyboard shortcuts](https://help.github.com/en/articles/using-keyboard-shortcuts/)."

**[Quoting code](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#quoting-code)**
---
You can call out code or a command within a sentence with single backticks. The text within the backticks will not be formatted.

`Use `git status` to list all new or modified files that haven't yet been committed.`

To format code or text into its own distinct block, use triple backticks.

    Some basic Git commands are:
```
git status
git add
git commit
```

For more information, see "[Creating and highlighting code blocks](https://help.github.com/en/articles/creating-and-highlighting-code-blocks)."

**[Links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#links)**
---
You can create an inline link by wrapping link text in brackets `[ ]`, and then wrapping the URL in parentheses `( )`. You can also use the keyboard shortcut `command + k` to create a link.

`This site was built using [GitHub Pages](https://pages.github.com/).`

**Tip:** GitHub automatically creates links when valid URLs are written in a comment. For more information, see "[Autolinked references and URLS](https://help.github.com/en/articles/autolinked-references-and-urls)."

**[Section links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#section-links)**
---
You can link directly to a section in a rendered file by hovering over the section heading to expose the link:

**[Relative links](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#relative-links)**
---
You can define relative links and image paths in your rendered files to help readers navigate to other files in your repository.

A relative link is a link that is relative to the current file. For example, if you have a  README file in root of your repository, and you have another file in *docs/CONTRIBUTING.md*, the relative link to *CONTRIBUTING.md* in your README
might look like this:

GitHub will automatically transform your relative link or image path based on whatever branch you're currently on, so that the link or path always works. You can use all relative link operands, such as `./` and `../`.

Relative links are easier for users who clone your repository. Absolute links may not work in clones of your repository - we recommend using relative links to refer to other files within your repository.

**[Lists](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#lists)**
---
You can make an unordered list by preceding one or more lines of text with `-` or `*`.

To order your list, precede each line with a number.

#### [Nested Lists](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#nested-lists)

You can create a nested list by indenting one or more list items below another item.

To create a nested list using the web editor on GitHub or a text editor that uses a monospaced font, like [Atom](https://atom.io/), you can align your list visually. Type space characters in front of your nested list item, until the
list marker character (`-` or `*`) lies directly below the first character of the text in the item above it.

To create a nested list in the comment editor on GitHub, which doesn't use a  monospaced font, you can look at the list item immediately above the nested list and count the number of characters that appear before the content of the item.
Then type that number of space characters in front of the nested list item.

In this example, you could add a nested list item under the list item `100. First list item` by indenting the nested list item a minimum of five spaces, since there are five characters (`100.`) before `First list item`.

You can create multiple levels of nested lists using the same method. For example, because the first nested list item has seven spaces (`␣␣␣␣␣-␣`) before the nested list content `First nested list item`, you would need to indent the
second nested list item by seven spaces.

For more examples, see the [GitHub Flavored Markdown Spec](https://github.github.com/gfm/#example-265).

**[Task lists](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#task-lists)**
---
To create a task list, preface list items with a regular space character followed by `[ ]`. To mark a task as complete, use `[x]`.

If a task list item description begins with a parenthesis, you'll need to escape it with `\`:

`- [ ] \(Optional) Open a followup issue`

For more information, see "[About task lists](https://help.github.com/en/articles/about-task-lists)."


**[Tables](https://help.github.com/en/articles/organizing-information-with-tables)**
---

Creating a table
```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

Formatting content within your table
```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |
```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |


Piping and special characters
```
| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |
```
| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |

Here's another table example by [Adam Pritchard](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
```
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```

> Colons can be used to align columns.
 
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

> There must be at least 3 dashes separating each header cell.
> The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. 
> You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3


**[Mentioning people and teams](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#mentioning-people-and-teams)**
---
You can mention a person or [team](https://help.github.com/en/articles/setting-up-teams/) on GitHub by typing `@` plus their username or team name. This will trigger a [notification](https://help.github.com/en/articles/about-notifications) and bring their attention to the conversation. People will also receive a notification if you edit a comment to mention their username or team name.

`@github/support What do you think about these updates?`

When you mention a parent team, members of its child teams also receive notifications, simplifying communication with multiple groups of people. For more information, see "[About teams](https://help.github.com/en/articles/about-teams)."

Typing an `@` symbol will bring up a list of people or teams on a project. The list filters as you type, so once you find the name of the person or team you are looking for, you can use the arrow keys to select it and press either tab or
enter to complete the name. For teams, enter the @organization/team-name and all members of that team will get subscribed to the conversation.

The autocomplete results are restricted to repository collaborators and any other participants on the thread.

**[Referencing issues and pull requests](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#referencing-issues-and-pull-requests)**
---
You can bring up a list of suggested issues and pull requests within the repository by typing `#`. Type the issue or pull request number or title to filter the list, and then press either tab or enter to complete the highlighted
result.

For more information, see "[Autolinked references and URLs](https://help.github.com/en/articles/autolinked-references-and-urls)."

**[Content attachments](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#content-attachments)**
---
Some GitHub Apps provide information in GitHub for URLs that link to their registered domains. GitHub renders the information provided by the app under the URL in the body or comment of an issue or pull request.

To see content attachments, you must have a GitHub App that uses the Content Attachments API installed on the repository. For more information, see "[Installing an app in your personal account](https://help.github.com/en/articles/installing-an-app-in-your-personal-account)" and "[Installing an app in your organization](https://help.github.com/en/articles/installing-an-app-in-your-organization)."

Content attachments will not be displayed for URLs that are part of a markdown link.

For more information about building a GitHub App that uses content attachments, see "[Using Content Attachments](https://developer.github.com/apps/using-content-attachments)" in the the GitHub Developer documentation.

**[Using emoji](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#using-emoji)**
---
You can add emoji to your writing by typing `:EMOJICODE:`.

`@octocat :+1: This PR looks great - it's ready to merge! :shipit:`

Typing `:` will bring up a list of suggested emoji. The list will filter as you type, so once you find the emoji you're looking for, press **Tab** or **Enter** to complete the highlighted result.

For a full list of available emoji and codes, check out [emoji-cheat-sheet.com](http://emoji-cheat-sheet.com/).

**[Paragraphs and line breaks](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#paragraphs-and-line-breaks)**
---
You can create a new paragraph by leaving a blank line between lines of text.

**[Ignoring Markdown formatting](https://help.github.com/en/articles/basic-writing-and-formatting-syntax#ignoring-markdown-formatting)**
---
You can tell GitHub to ignore (or escape) Markdown formatting by using `\` before the Markdown character.

`Let's rename \*our-new-project\* to \*our-old-project\*.`


<br />
<br />

## Media

[![Probabilistic Programming](http://img.youtube.com/vi/TFXcVlKqPlM/0.jpg)](http://www.youtube.com/watch?v=TFXcVlKqPlM&ap=%3D18%2526fmt)

#### Embedding Videos and Images 

> YouTube URL [embedded code](http://leaderswest.com/2012/10/10/youtube-embed-options-can-make-your-videos-look-less-youtube-y/) properties with [stereo](https://www.blogsolute.com/secret-codes-youtube-url-fun-tweaking-videos/9291/) example above

| HTML	| Video Properties 	| Markdown Syntax	|
|:-		|:-					|:-					|
| ``` <a href="http://www.youtube.com/watch?feature=player_embedded&v=TFXcVlKqPlM" target="_blank"><img src="http://img.youtube.com/vi/TFXcVlKqPlM/0.jpg" alt="Lecture Class Probabilistic Programming" width="400" height="260" border="0" /></a> ```	| 480 x270  ``` url&ap=%3D18%2526fmt ``` <br />	1280 x 720 ``` url&ap=%3D22%2526fmt ```	| ``` [![Image ALT Keywords](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE) ``` | 


<br />

## LaTex

1. [VS Code Math Reference](https://github.com/goessner/mdmath)
2. [iPython MathJax](https://gist.github.com/cyhsutw/d5983d166fb70ff651f027b2aa56ee4e)
3. [GitLab Math md](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#math)

<br />

## Footnotes 

Reference ⋱ <sup> [00](#AA) ・ [00](#AA)</sup>
```
<sup> [00](#AA) ・ [00](#AA)</sup>
```

[Github Flavoured Markdown](https://stackoverflow.com/questions/25579868/how-to-add-footnotes-to-github-flavoured-markdown) Footnotes: 

```
<a name="AA">00</a> : Authors, et al., [Article Title](article url), Month Year, [Journal / Site / Repo](url), commit #
```

* <a name="AA">00</a> ⌇ Authors, et al., [Article Title](article url), Month Year, [Journal / Site / Repo](url), commit #
* <a name="AA">00</a> ・ Authors, et al., [Article Title](article url), Month Year, [Journal / Site / Repo](url), commit #
* <a name="AA">00</a> ⋰ Authors, et al., [Article Title](article url), Month Year, [Journal / Site / Repo](url), commit #


<br />

## Citations

GitHub, et al., Basic writing and formatting syntax, 2019, GitHub Help, https://help.github.com/en/articles/basic-writing-and-formatting-syntax

John Gruber, Markdown: Syntax, 2019, The Daring Fireball Company LLC., https://daringfireball.net/projects/markdown/syntax


<br />
<br />