## Local development

1. Create a folder `test-vault` with some `.md` files in it for manual testing
2. Clone repo into `test-vault/.obsidian/plugins` directory
3. Clone [`hot-reload` plugin](https://docs.obsidian.md/Plugins/Getting+started/Development+workflow) into same
   directory
4. Use `nvm` to install the latest version of Node.js
5. Run `npm install` to download dependencies
6. Run `npm run build` to build the plugin `main.js`
7. Enable the `Hot Reload` and `Global Search and Replace` in Obsidian community plugins settings
8. Run `npm run dev` to enable local dev server that automatically creates the `main.js` every time you save a source
   file

> 🗒️ Check out [Obsidian Plugin Downloader](https://github.com/luckman212/obsidian-plugin-downloader)
> which lets you easily download the source code of other plugins for help with the Obsidian TypeScript API usage, etc.