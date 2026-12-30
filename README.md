<p align="center">
  <a href="https://notareum.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
      <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="320" />
    </picture>
  </a>
</p>

<h1 align="center">The Notareum Protocol: Whitepaper</h1>

<p align="center">
  <em>A Universal Transfer Interface for Verified Blockchain Resource Sharing</em><br />
  LaTeX source, figures, and released PDFs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/current-v1.1.1-blue" alt="Current version: v1.1.1" />
  <img src="https://img.shields.io/badge/built%20with-LaTeX-008080?logo=latex" alt="Built with LaTeX" />
</p>

<p align="center">
  <a href="./notareum.v1.1.1.pdf">Read v1.1.1 (PDF)</a> ·
  <a href="./notareum.v1.0.pdf">Read v1.0 (PDF)</a> ·
  <a href="https://notareum.com/whitepaper">Public page</a> ·
  <a href="https://github.com/notareum/protocol">Protocol spec</a>
</p>

---

## About

The whitepaper is the foundational statement of the Notareum Protocol. It presents the `.nota` file format, how files are minted and verified, the cryptoeconomic model behind the validator network, and the NOTA token's distribution framework.

It explains and argues; it does not specify. The exact rules live in the [protocol specification](https://github.com/notareum/protocol), and where the two differ the specification is the authority.

## Versions

| Version | Date | File | Pages | Summary |
| --- | --- | --- | --- | --- |
| **1.1.1** | December 2026 | [`notareum.v1.1.1.pdf`](./notareum.v1.1.1.pdf) | 15 | A correction. The "Slashing Burns" paragraph gave a flat 50% slash for a false verification. It now gives 25% to 75% by tier, as the specification and the paper's own tier table do, and says that a full slash for repeated offenses or collusion takes a governance decision. |
| **1.1** | November 2026 | [`notareum.v1.1.pdf`](./notareum.v1.1.pdf) | 15 | The `.nota` file becomes a binary container modelled on PDF's architecture. A file is created by minting it through an on-chain Conformance Gate, so every file is registered from the moment it exists. Validator consensus becomes the optional second stage, social verification. Adds content reports. |
| **1.0** | February 2026 | [`notareum.v1.0.pdf`](./notareum.v1.0.pdf) | 10 | The original paper. A `.nota` file is a signed JSON document that can be registered and then verified. |

Released PDFs are kept under their version number and never overwritten. A third number marks a correction to the paper that does not come from a change to the protocol. `main.pdf` is the latest build of `main.tex`, and today it is identical to v1.1.1.

## Contents of v1.1.1

1. **Introduction.** Background, the foundational vision, contributions, and what changed in version 1.1.
2. **The `.nota` File Format.** Design principles, the container structure, the content layer, signature and file identity, resource types, and what a reader may conclude from a file.
3. **Minting and the Conformance Gate.** The mint flow, the gate as a predicate, control proofs, and what the gate cannot decide.
4. **Social Verification: The Verification Engine.** File status, validator tiers, consensus, security analysis, staking and slashing, and dispute resolution.
5. **Token Economics.** Token utility, veNOTA, the fee model, allocation, the goal-oriented distribution model, and burning.
6. **Use Cases and Trust Model.** Address sharing, contract invocation, NFT and asset transfer, institutional verification, and payment requests.
7. **SDK and Integration Architecture.** The SDKs, their core modules, and wallet and exchange integration.
8. **Protocol Security and Risk Assessment.** Contract architecture and the risk matrix.
9. **Cross-Chain Expansion and Future Work.**
10. **Conclusion.**

## Repository layout

```
whitepaper/
├── main.tex                    The paper. One file, two-column article class.
├── main.pdf                    Latest build of main.tex
├── notareum.v1.1.1.pdf         Released version 1.1.1
├── notareum.v1.1.pdf           Released version 1.1
├── notareum.v1.0.pdf           Released version 1.0
└── figures/
    ├── architecture.mmd        Mermaid source
    ├── architecture.png        Rendered figure included by main.tex
    ├── tokenomics.mmd / .png
    ├── verification-flow.mmd / .png
    └── verification-states.mmd / .png
```

LaTeX build artifacts (`*.aux`, `*.log`, `*.out`, and the rest) are gitignored.

## Building the PDF

You need a TeX distribution with `pdflatex`, such as TeX Live or MacTeX.

```bash
latexmk -pdf main.tex
```

Without `latexmk`, run `pdflatex main.tex` twice so the cross-references resolve. The bibliography is written inline in `main.tex`, so there is no BibTeX step.

To clear the build artifacts:

```bash
latexmk -c
```

## Editing the figures

Each figure is a [Mermaid](https://mermaid.js.org) diagram. The `.mmd` file is the source and the `.png` beside it is what the paper includes. Edit the source, then render it again with the Mermaid CLI:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i figures/architecture.mmd -o figures/architecture.png -s 3
```

The `-s 3` scale keeps the image sharp in print. Commit the `.mmd` and the `.png` together so they never drift apart.

## Releasing a version

1. Update the version and date on the title page and in the running header of `main.tex`.
2. Describe what changed in the introduction, as the "Changes in Version 1.1" subsection does.
3. Build, and read the whole PDF. Check every figure, table, and cross-reference.
4. Copy `main.pdf` to `notareum.vX.Y.pdf` and commit both.
5. Add the version to the table in this README.
6. Publish the PDF on the website so [notareum.com/whitepaper](https://notareum.com/whitepaper) serves it.

Keep the paper and the specification in step. A change to how the protocol works belongs in the [protocol repository](https://github.com/notareum/protocol) first, and the paper follows.

## License

[MIT](./LICENSE) © Notareum Labs
