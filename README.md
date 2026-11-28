<p align="center"><img src="docs/assets/banner.png" alt="Mintlify Starter Kit: A Mintlify docs site template with guide and API reference pages" width="880"></p>

<p align="center"><strong>A Mintlify docs site template with guide and API reference pages</strong></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/mintlify-docs" alt="License"></a> <a href="https://github.com/conao3/mintlify-docs/stargazers"><img src="https://img.shields.io/github/stars/conao3/mintlify-docs?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#ai-assisted-writing">AI-assisted writing</a> | <a href="#development">Development</a> | <a href="#publishing-changes">Publishing changes</a> | <a href="#need-help">Need help?</a></p>

<h1>Mintlify Starter Kit</h1>

Use the starter kit to get your docs deployed and ready to customize.

Click the green **Use this template** button at the top of this repo to copy the Mintlify starter kit. The starter kit contains examples with

- Guide pages
- Navigation
- Customizations
- API reference pages
- Use of popular components

The screenshots in this README show the starter kit's sample content in a local preview with the light theme.

An API reference page:

<img src="images/api-endpoint.png" width="837" alt="Get Plants API reference page with a cURL request and a response example">

A guide page about code blocks:

<img src="images/code-blocks.png" width="837" alt="Code blocks guide page with a highlighted Java example">

**[Follow the full quickstart guide](https://starter.mintlify.com/quickstart)**

## AI-assisted writing

Set up your AI coding tool to work with Mintlify:

```bash
npx skills add https://mintlify.com/docs
```

This command installs Mintlify's documentation skill for your configured AI tools like Claude Code, Cursor, Windsurf, and others. The skill includes component reference, writing standards, and workflow guidance.

See the [AI tools guides](/ai-tools) for tool-specific setup.

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview your documentation changes locally. To install, use the following command:

```
npm i -g mint
```

Run the following command at the root of your documentation, where your `docs.json` is located:

```
mint dev
```

View your local preview at `http://localhost:3000`.

<img src="images/introduction.png" width="837" alt="Introduction page of the starter kit in the local preview">

## Publishing changes

Install our GitHub app from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app) to propagate changes from your repo to your deployment. Changes are deployed to production automatically after pushing to the default branch.

## Need help?

### Troubleshooting

- If your dev environment isn't running: Run `mint update` to ensure you have the most recent version of the CLI.
- If a page loads as a 404: Make sure you are running in a folder with a valid `docs.json`.

### Resources
- [Mintlify documentation](https://mintlify.com/docs)
