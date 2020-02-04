# Frequently Asked Questions

<details><summary>Where does EnhancedDiscord get installed?</summary>
<p>

It installs in the `EnhancedDiscord` folder where you run the executable. You should make sure that you run it from a location you want to use, and avoid launching it from the Downloads bar on Chrome, Windows searches, etc. Just finding and running it from the folder will help avoid issues.

</p>
</details>

<details><summary>I have installation issues</summary>
<p>

Please see [the troubleshooting wiki page](./troubleshooting).

</p>
</details>

<details><summary>How do I uninstall EnhancedDiscord?</summary>
<p>

Run the executable where you installed EnhancedDiscord and click uninstall. You can choose whether or not you want to keep the folder with your settings.

If you don't know where your current installation is, go to **User Settings** > EnhancedDiscord > **Plugins** and click the `Open Plugins Directory` button. The folder containing that plugins folder is where ED is installed.

</p>
</details>

<details><summary>Where can I get more plugins?</summary>
<p>

Please see [the plugin list wiki page](./plugins).

</p>
</details>

<details><summary>How do I load BD plugins?</summary>
<p>

ED includes support for BD plugins, though it's disabled by default. You can enable it in **User Settings** > EnhancedDiscord > **Settings**.
After that you can just import BD plugins by dropping them inside your ``plugins`` folder. Note that they **must** be named ending with `.plugin.js`, otherwise they will attempt to load as ED plugins and not work.

</p>
</details>

<details><summary>How do I edit my theme or switch themes?</summary>
<p>

Go to the folder where you installed ED, then inside of the plugins folder you'll see a file called `style.css`. You can edit your theme here. If you want to change your theme you can either replace the contents of `style.css` with something else or use a different theme file altogether. To change your theme file, go to **User Settings** > EnhancedDiscord > **Settings** and edit the path in the CSS Loader section.

</p>
</details>

<details><summary>Is there EnhancedDiscord for mobile? If not, can you create it?</summary>
<p>

**No**. It's possible but would be very difficult because the mobile apps are built completely differently than the desktop/web versions. The best we could do is change the colors on the Android version, but it seems like more trouble than it's worth.

</p>
</details>

<details><summary>Discord won't launch anymore because of an error from EnhancedDiscord.</summary>
<p>

See the > **[advanced installation guide](./Installation#installing-the-hard-way)** < and either follow it to get EnhancedDiscord working, or do the reverse of the guide (replace the contents of `index.js` with `module.exports = require('./core.asar');`) to completely remove it.

</p>
</details>

<details><summary>ED disappeared/stopped working after a Discord update</summary>
<p>

If EnhancedDiscord has totally disappeared (no theme, plugins or anything in console), you probably need to reinject. If a particular thing stopped working but EnhancedDiscord is still injected, you probably need to update. If there's no fix yet, you will just need to wait for a fix (or [create a pull request](/joe27g/EnhancedDiscord/pull/new/master)!).

</p>
</details>
