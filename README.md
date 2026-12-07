<div align="center">
  <img src="https://i.imgur.com/gOZy3Jf.png" width="200" height="200"/>
</div>
<h1 align="center">DFreds Module Template TS</h1>

<h4 align="center">
  <a href="https://github.com/new?template_name=dfreds-module-template-ts&template_owner=DFreds">Use Template</a>
  ·
  <a href="https://discord.gg/Wq8AEV9bWb">Discord</a>
  ·
  <a href="https://dfreds-modules.com">Other Modules</a>
</h4>

<p align="center">
    <a href="https://github.com/DFreds/dfreds-module-template-ts/pulse"><img src="https://img.shields.io/github/last-commit/DFreds/dfreds-module-template-ts?style=for-the-badge&logo=github&color=7dc4e4&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/dfreds-module-template-ts/releases/latest"><img src="https://img.shields.io/github/v/release/DFreds/dfreds-module-template-ts?style=for-the-badge&logo=gitbook&color=8bd5ca&logoColor=D9E0EE&labelColor=302D41"/></a>
    <a href="https://github.com/DFreds/dfreds-module-template-ts/stargazers"><img src="https://img.shields.io/github/stars/DFreds/dfreds-module-template-ts?style=for-the-badge&logo=apachespark&color=eed49f&logoColor=D9E0EE&labelColor=302D41"/></a>
    <br/>
    <br/>
    <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FDFreds%2Fdfreds-module-template-ts%2Freleases%2Flatest%2Fdownload%2Fmodule.json&query=%24.compatibility.verified&style=for-the-badge&logo=foundryvirtualtabletop&label=Foundry%20Version&color=%23fe6a1f"/>
    <br/>
    <br/>
    <a href="https://www.patreon.com/dfreds"><img src="https://img.shields.io/badge/-Patreon-%23f96854?style=for-the-badge&logo=patreon"/></a>
    <a href="https://www.buymeacoffee.com/dfreds"><img src="https://img.shields.io/badge/-Buy%20Me%20A%20Coffee-%23ff813f?style=for-the-badge&logo=buymeacoffee"/></a>
    <br/>
    <br/>
    <a href="https://discord.gg/Wq8AEV9bWb"><img src="https://img.shields.io/discord/1200171647022403664?style=for-the-badge&logo=discord&label=Discord&labelColor=%231c1e1f&color=%235865f2&link=https%3A%2F%2Fdiscord.gg%2FWq8AEV9bWb"/></a>
</p>

<p align="center">
    <b>DFreds Module Template TS</b> is a FoundryVTT module template that uses Typescript and Vite for development.
</p>

## Overview

Module Template TS is a GitHub template repository for starting a Foundry module
written in Typescript. The build, type definitions, linting, and release workflow
are already set up. Builds run through Vite, Foundry types come from an npm
package, and the module is symlinked into a Foundry data folder for development.

This is a template, so it cannot be installed as a module. Create a repository from
it on GitHub and run the rename script to get started.

## Features

- Full use of well-defined Foundry types from [@dfreds/foundry-types](https://www.npmjs.com/package/@dfreds/foundry-types), installed like any other dependency
- Symlink integration, so you aren't directly messing with the foundry data folder
- Use of [nvm](https://github.com/nvm-sh/nvm) and npm for node and package management
- Use of [vite](https://vite.dev/) for building
- Commands to pack compendiums from JSON in git and unpack edits made in Foundry back to JSON
- Commands to build for production, staging, or development
- Commands to configure and run different versions of FoundryVTT
- Tools to automatically rename the name of the module and enforce code linting
- Powerful GitHub actions that handle releases, (optionally) posting updates to
a Discord channel, and optionally publishing the release to Foundry

## Getting Started

### See the [documentation](https://www.dfreds-modules.com/developers/module-template-ts/) page for details.
