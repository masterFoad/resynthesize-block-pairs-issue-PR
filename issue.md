### What should we add?

I'd like to add a pass that resynthesizes two two-qubit blocks on the same qubit pair together, even when gates on other pairs sit between them. Today such a gate ends a block, so the two blocks are synthesized separately and can use more two-qubit gates than needed.

![Block-pair resynthesis explainer](https://raw.githubusercontent.com/masterFoad/resynthesize-block-pairs-issue-PR/main/gifs/block_pairs_explainer_1_three_acts.gif)

The idea is to insert two gates that cancel each other after the first block. If one of them can be pushed through the gates in between, each block absorbs one, and the rewrite is kept only if the two-qubit gate count goes down. In the example above, six two-qubit gates become four. Details are in the [slides](https://github.com/masterFoad/resynthesize-block-pairs-issue-PR/blob/main/pdfs/block_pair_resynthesis_overview.pdf) and the [math write-up](https://github.com/masterFoad/resynthesize-block-pairs-issue-PR/blob/main/pdfs/block_pair_resynthesis_complete_math_v4.pdf).


On [benchpress-compare](https://github.com/AI-native-Systems-Research/benchpress-compare), this gave 9.9% fewer two-qubit gates and 10.8% lower two-qubit depth. Transpile time increased by 37.2% overall, and by 26.7% for large circuits.

![Two-qubit gate count and depth change](https://raw.githubusercontent.com/masterFoad/resynthesize-block-pairs-issue-PR/main/images/N2_D2_change_by_slice.png)

![Transpile time change](https://raw.githubusercontent.com/masterFoad/resynthesize-block-pairs-issue-PR/main/images/runtime_change.png)

### AI disclosure

I developed this as part of IBM Research's Spotlights project on AI-native software optimization. I used Claude Code and OpenAI Codex to develop, test and review the implementation.
