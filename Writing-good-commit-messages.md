Good commit messages serve at least three important purposes:

* To speed up the reviewing process.

* To help us write a good release note.

* To help the future maintainers (it could be you!), say five years into the future, to find out why a particular change was made to the code or why a specific feature was added.

Structure your commit message like this:

From: [[http://git-scm.com/book/ch5-2.html]]
<pre>
Short (50 chars or less) summary of changes

More detailed explanatory text, if necessary.  Wrap it to about 72
characters or so.  In some contexts, the first line is treated as the
subject of an email and the rest of the text as the body.  The blank
line separating the summary from the body is critical (unless you omit
the body entirely); tools like rebase can get confused if you run the
two together.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded by a
   single space, with blank lines in between, but conventions vary here
</pre>

&#10003; DO
--
* Write the summary line and description of what you have done in the imperative mode, that is as if you were commanding someone. Write "fix", "add", "change" instead of "fixed", "added", "changed".
* Always leave the second line blank.
* Line break the commit message (to make the commit message readable without having to scroll horizontally in `gitk`).

```
- Clean up text override examples on example pages
- Update readme and project files
- Fix newsfeed empty ad block bug
```

&#10007; DON'T
-----
* Don't leave comment empty
* Don't make commit with only one word (i.e. "fix", "bump")
* Don't end the summary line with a period - it's a title and titles don't end with a period.

```
- Update
- Fixed newsfeed empty ad block bug
- Update readme and project files.
```

Tips
----
* If it seems difficult to summarize what your commit does, it may be because it includes several logical changes or bug fixes, and are better split up into several commits using `git add -p`.

References
----------
The first version of this document was taken from [Erlang/OTP](https://github.com/erlang/otp/wiki/Writing-good-commit-messages)