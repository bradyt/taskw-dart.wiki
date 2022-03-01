Notes on refactor to add widget tests.

There are many reasons to do this, and keeping notes on those reasons
may contribute to maintaining motivation and priority.

- code coverage, and CI test for minimum coverage
- automated screenshots for store listings
- lower chance of bugs in a release
- may encourage better understanding of framework
- encourage refactor to separate logic from layout and display
  - among other side effects, this may encourage:
    - designing layouts for different screen sizes... currently only
      small screens are taken into consideration
    - a11y, i18n, l10n
- adding new features may be easier

I'm in the process, and it's a somewhat large task, and at times the
subtasks are not clear. I may also keep notes here on what areas of
the code could use some refactoring.

- StorageWidget is somewhat of a mess
- Profiles UI appears to be not very "functional", in the FP sense
  - In other words, UI/layout code seems to make direct calls to
    memory, which doesn't seem ideal for writing widget test

### Where?

There are four subdirectory packages, i.e., `task`, `taskc`, `taskj`
and `taskw`. Only `task` depends on the Flutter SDK, and the other
three already have a significant amount of tests.

Recently, `task` only had the default widget tests, and it failed.
Work is under way to add a significant number of widget tests, and
refactor the code to keep these widget tests manageable.
