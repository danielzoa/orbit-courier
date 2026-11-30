# Contributing

Thanks for taking the time to improve orbit-courier.

## Before you start

Keep the game understandable as a single-file, one-button experience. Preserve touch and keyboard input, portrait scaling, and local best scores.

For substantial changes, open an issue describing the problem and proposed behavior before implementation. Small documentation corrections can go directly into a pull request.

## A useful issue or pull request

Include:

- The concrete problem and expected behavior.
- Steps to reproduce, or the documentation section that needs correction.
- The files or component affected.
- Validation performed and any remaining limitations.

Keep changes focused. Preserve existing work and avoid unrelated refactors.

## Validation

1. Open the game and launch with a click or tap.
2. Confirm Space, Enter, and Arrow Up trigger the same action without repeated keydown actions.
3. Deliver inside the arc, try a perfect delivery, and miss a dock.
4. End a run and retry; check that a new run resets the score and hull.
5. Reload the same origin and check the best score when local storage is enabled.
6. Resize to a phone-sized viewport and check that the stage fits.
7. Check the browser console and sound after interaction.

Report browser, device, viewport, and the tested commit. These checks are not recorded as passed by this guide.

## Working with AI assistants

Provide the task, relevant files, expected behavior, and a clear acceptance check. Verify generated changes against the source. Report only tests and external actions that actually ran; separate proposed improvements from implemented behavior.

Do not include secrets, private project material, or personal user data in prompts, logs, examples, or screenshots. Use minimal redacted reproductions for reports.

## Licensing

Do not add or change a license, claim ownership of third-party assets, or alter dependency notices as part of an unrelated contribution. Licensing decisions remain with the project author.

## Communication

Issues and pull requests are welcome in English or Portuguese. Clear examples and reproducible steps matter more than polished wording.
