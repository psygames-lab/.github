# Contributing to PsyGames Lab

Use English by default for new APIs, identifiers, comments, documentation, example interfaces, commit messages, issues and pull requests. Questions and translations in other languages are welcome. Keep participant-facing instructions in the language of the study.

## Where to make a change

- Change a game's scoring, stimuli or task-specific events in `games/<game_id>/` in the appropriate collection (`webgames`, `godotgames`, `unitygames` or `unrealgames`). Keep the game ID stable when moving a project.
- Change event capture in [PsyGodot](https://github.com/psygames-lab/psygodot) or [PsyWeb](https://github.com/psygames-lab/psyweb). Put device drivers and recording control in [PsyBridge](https://github.com/psygames-lab/psybridge).
- For a shared event or protocol change, update [PsySpec](https://github.com/psygames-lab/psyspec) and check both clients against the same example. Link related pull requests so reviewers can test them together.

## Preparing a pull request

Describe what changed, how to reproduce it and what you verified. For timing changes, distinguish simulated output, driver results and measurements from a physical device. Use synthetic or de-identified examples and keep participant data, recordings, passwords and pairing codes out of Git.

Maintain the English README as the reference. When a change affects a translated example, update the corresponding language version if you can. Keep code identifiers, filenames, field names and marker values identical across translations.
