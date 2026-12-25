# Development ideas: TEST.VIDEO.LumaWaveform

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`drawWaveReal` in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/scopes-video.ts` plots a per-column density on an IRE axis from -10 to 110, so 0 and 100 keep headroom.

The reference uses phosphor persistence and density dots, not one line for each frame. A luma waveform needs that: one column of a picture holds many levels at the same time.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/LumaWaveform`. It points to a bus output that the code does not have yet.
