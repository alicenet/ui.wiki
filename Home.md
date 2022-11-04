# Welcome :wave:

This wiki is an overarching wiki page for the efforts surrounding the front-end engineering and user interface and experience teams of [alicenet](https://github.com/alicenet) and includes all relevant information for developing or contributing to the front-end engineering efforts of the team.
### [Combined Project Board](https://github.com/orgs/alicenet/projects/3) :clipboard:

To better faciliate Project Management goals as well as provide a combined experience across tasks that are being worked on by both the Engineering and UI/UX teams, all issues from this repoistory as well as additional front-end centric libraries will be available on [this project board](https://github.com/orgs/alicenet/projects/3)

## Engineers: Information for the [ui](https://github.com/alicenet/ui/) repository :keyboard:

Please see the [README](https://github.com/alicenet/ui/blob/main/README) in the ui repository for all information pertaining directly to this codebase.

As a brief overview, this repository is a monolithic repository responsible for all user interfaces that are developed and deployed by the [alicenet](https://github.com/alicenet) team

All open engineering issues in this repository can be [found here](https://github.com/alicenet/ui/issues?q=is%3Aopen+-label%3Aui%2Fux)

## UI / UX Personell: :paintbrush:

-  UI/UX stories will be handled in this repository due to the close link they share with the engineering efforts.  

- UI/UX stories should be [created as issues](https://github.com/alicenet/ui/issues) under this repository with the [UI/UX](https://github.com/alicenet/ui/labels/ui%2Fux) label.  

  - They will automatically be visible on the [Combined Project Board](https://github.com/orgs/alicenet/projects/3) for sprint planning


# Additional Libraries :sewing_needle:	

- [alicenet-eth-dev-wrapper](https://github.com/alicenet/alicenet-eth-dev-wrapper) - Dev-ops utility used to quickly automate a deploy & fund of all bridge contracts locally on HH with a stable commit hash for easier front-end development
  
- [dev-faucet](https://github.com/alicenet/dev-faucet) - Used to spin up a ui/server to interact with a locally or staged [alice instance](https://github.com/alicenet/alicenet) as a developer faucet -- It uses [virtualMintDeposit](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/BToken.sol#L92) with a funding privKey to facilitate the deposit
  
- [indexer-call-js](https://github.com/alicenet/indexer-caller-js) - Used to easily interact with the [Indexer API](https://github.com/alicenet/utilities/tree/main/api) 
  
- [alicenetjs](https://github.com/alicenet/alicenetjs) - Used to interact with the L2 Network
  - [alicenetjs-adapter](https://github.com/alicenet/alicenetjs-adapter) - Further abstracts the adapter for use in React applications using redux and a state equalizer ( [See the explorer reducer for an example](https://github.com/alicenet/explorer/blob/main/src/redux/reducers.js) )  

# __Index__ :card_index_dividers:	

### [Coding Guidelines](CodingGuidelines)
### [Front-End/UI-UX Project Board](https://github.com/orgs/alicenet/projects/3)