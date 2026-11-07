# Bugfix: Copy and Save Collection used truncated parameters
Velocidex/velociraptor · https://github.com/Velocidex/velociraptor/pull/5085 · bug fix · merged · opened 2026-10-16, merged 2026-10-26

## What we did
The Collected Artifacts view loads flows with parameters cut to 100 characters for display. Copy Collection, Save to Favorites, and Copy Collection on offline-collector flows all reused that truncated flow, so long parameters such as glob paths were silently shortened. After the change, Copy Collection takes the full request, and saving a favorite now copies the spec on the server side.

## How we caught it
Issue #4981 from a user (iboje). A maintainer note in the issue pointed at the GUI code asking for the truncated request. The reporter later added that Save to Favorites behaves the same way.

## Why this fix
Our first version was GUI-only: use the full request already fetched from `GetFlowDetails`. The maintainer (scudette) pushed back. The full-request option exists because huge parameter sets, such as large Yara rule sets, break the gRPC transfer to the GUI. He asked for the copy to happen server-side instead of adding a GUI fallback.

The merged version follows that. `Server.Utils.SaveFavoriteFlow` gained `FlowId` and `ClientId` parameters and reads the spec from the flow on the server. The GUI just sends the IDs. Copy Collection still has to bring the request into the GUI so it can be edited. A comment in the code notes that an oversized request can fail there, and that a notebook or the API can be used instead. The offline-collector branch now reads from the freshly fetched full flow.

The final diff also touches many unrelated files (NTFS, USN, hunts and others), probably from upstream changes pulled into the branch. Not recorded.

## Outcome
Merged on 2026-10-26.
