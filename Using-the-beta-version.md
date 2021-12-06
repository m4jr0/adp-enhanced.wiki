**Note:** the following steps were done with a **Chromium-based web browser** (Google Chrome, Opera, Microsoft Edge, etc.) and **[Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en)**. However, these should be relatively similar with other userscript managers, like **[Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/)** (on Mozilla Firefox).

If you are currently using the **release** version, but want to try out the **beta**, please follow these instructions:
1. Go to the **[ADP's activity page](https://hr-services.fr.adp.com/gtaweb/gtapro/index.php)**.
2. In the upper-right corner of your browser, look for the Tampermonkey's icon, and click on it.
3. Click on the small arrow icon next to **ADP Enhanced**, and then on **Edit**.
4. On the new page, edit the script at the top: for both the `@downloadURL` and `@updateURL` properties, replace `https://raw.githubusercontent.com/m4jr0/adp-enhanced/release/src/adp_enhanced.user.js` with `https://raw.githubusercontent.com/m4jr0/adp-enhanced/beta/src/adp_enhanced.user.js`.
5. Save the script with **CTRL + S**.
6. Click on the **Settings** tab.
7. In the **Updates** section, check the **Check for updates** box if necessary.
8. In the text field, set the URL as before: `https://raw.githubusercontent.com/m4jr0/adp-enhanced/beta/src/adp_enhanced.user.js`.