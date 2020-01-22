# A list of frequently asked questions

<details><summary>I have installation issues</summary>
<p>

Please see [the troubleshooting wiki page](./troubleshooting).

</p>
</details>

<details><summary>How do I uninstall EnhancedDiscord?</summary>
<p>

Run the executable where you installed EnhancedDiscord and click uninstall. You can choose whether or not you want to keep the folder with your settings. 

</p>
</details>

<details><summary>Where does EnhancedDiscord get installed?</summary>
<p>

It installs where you run the executable! You should always move it out of your `Downloads` folder and put it somewhere else (eg; Desktop, HDD, Documents etc.) to prevent permission issues.

</p>
</details>

<details><summary>Where can I get more plugins?</summary>
<p>

Please see [the plugin list wiki page](./plugins).

</p>
</details>

<details><summary>How do I load BD plugins?</summary>
<p>

Use the regular installer, it's integrated into the default installer now. After that you can just import BD plugins by dropping them inside your ``plugins`` folder. They **HAVE** to be named as such: ``BDplugin.plugin.js``. If you do not use the ``.plugin.js`` extension they will **NOT** work. 
**THIS LAST STEP IS THE MOST IMPORTANT, MAKE SURE TO GO TO YOUR ``USER SETTINGS`` > ``SETTINGS`` AND ENABLE ``BD PLUGINS``. THIS IS DISABLED BY DEFAULT.**

**If you want to use Zerebos his plugins you'll need the following file and place it in your `plugins` folder:
[rauenzi/BDPluginLibrary](https://betterdiscord.net/ghdl?url=https://raw.githubusercontent.com/rauenzi/BDPluginLibrary/master/release/0PluginLibrary.plugin.js)**

</p>
</details>

<details><summary>How do I switch themes?</summary>
<p>

Go to the folder where you installed ED, then inside of the plugins folder you'll see a file called `style.css`. You can change your theme here.

</p>
</details>

<details><summary>Is there EnhancedDiscord for mobile? If not, can you create it?</summary>
<p>

**No**. It's really not possible because the mobile apps are built completely differently than the desktop/web versions. The best we could do is change the colors on the Android version, but at the moment, that looks like much more trouble than it's worth.

</p>
</details>

<details><summary>I'm missing the Experiments tab</summary>
<p>

The `experiments` plugin has been removed from core and can be found here: **[joe27g/EnhancedDiscord-Plugins/experiments](https://github.com/joe27g/EnhancedDiscord-Plugins/blob/master/experiments.md)**

</p>
</details>

<details><summary>Discord won't launch anymore because of an error from EnhancedDiscord.</summary>
<p>

See the > **[advanced installation guide](./Installation#installing-the-hard-way)** < and either follow it to get EnhancedDiscord working, or replace the contents of `index.js` with `module.exports = require('./core.asar');` to completely remove it.

</p>
</details>

<details><summary>ED disappeared/stopped working after a Discord update</summary>
<p>

If EnhancedDiscord has totally disappeared (no theme, plugins or anything in console), you probably need to reinject. If a particular thing stopped working but EnhancedDiscord is still injected, you probably need to update. If there's no fix yet, you will just need to wait for a fix (or [create a pull request](/joe27g/EnhancedDiscord/pull/new/master)!).

</p>
</details>
