# sl2-ios-runner

Mac build step only. No game code or art lives in this repository.

A private Windows build uploads a zipped Xcode project to a **draft** release here and starts the
`Make the iPhone .ipa` workflow with that draft's tag. A GitHub-hosted Mac builds an unsigned test `.ipa`
and attaches it to the same draft. Drafts are only visible to the repository owner.
