### What should we add?

I'd like to add a pass that resynthesizes two two-qubit blocks on the same qubit pair together, even when gates on other pairs sit between them. Today such a gate ends a block, so the two blocks are synthesized separately and can use more two-qubit gates than needed.

![Block-pair resynthesis explainer](https://raw.githubusercontent.com/masterFoad/resynthesize-block-pairs-issue-PR/main/gifs/block_pairs_explainer_1_three_acts.gif)

The idea is to insert two gates that cancel each other after the first block. If one of them can be pushed through the gates in between, each block absorbs one. This turns the blocks `B` and `P` into `B'` and `P'`, and the rewrite is kept only if it costs fewer CX gates:

```math
C(B') + C(P') < C(B) + C(P)
```

Here `C` is the CX count of a block's synthesis. In the example above, six two-qubit gates become four. Details are in the [slides](https://github.com/masterFoad/resynthesize-block-pairs-issue-PR/blob/main/pdfs/block_pair_resynthesis_overview.pdf) and the [mathematical formulation](https://github.com/masterFoad/resynthesize-block-pairs-issue-PR/blob/main/pdfs/block_pair_resynthesis_complete_math_v4.pdf).

I'd add it as a public pass, `ResynthesizeBlockPairs`, that users add themselves, as the `post_optimization` stage of a preset pass manager.

On [benchpress-compare](https://github.com/AI-native-Systems-Research/benchpress-compare), running the pass as the `post_optimization` stage of levels 2 and 3 gave 10.4% fewer two-qubit gates and 11.4% lower two-qubit depth. Transpile time increased by 37.3% overall, and by 27.1% for large circuits.

### AI disclosure

I developed this as part of IBM Research's Spotlights project on AI-native software optimization. I used Claude Code and OpenAI Codex to develop, test and review the implementation.
