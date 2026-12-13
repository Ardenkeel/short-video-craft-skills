---
name: narrated-reel-scene-manifest
description: Specify the timing, narration, picture, captions and assets for each scene in a short narrated explainer.
---

# Narrated reel scene manifest

Start with a concrete question and a final image that answers it. Time a read of the narration and choose scene boundaries around changes the viewer needs to see.

Use one timeline in milliseconds. Give each scene a unique ID and supply its start, end, spoken line, visible change, caption and asset ID. Reuse the same asset ID whenever the same source appears. Link each asset to an ownership or permission record before handoff.

Check that the first scene starts at zero, each end equals the next start and the final end equals the declared duration. Read the narration against the scene lengths. Preview with rough stand-ins to catch captions colliding with the action or changes that arrive too late for the line.

Watch the exported draft with sound and review both sides of each scene boundary. Hand off the validated manifest with the matching draft so a reviewer can identify which scene and source need an edit.

Use the [barrel example](example-barrel.json) as a data model for the handoff.
