### [Snippet injection](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#snippet-injection)

Inject analytics or other scripts into the HTML of your site.

-   before `</body>`

    git-corner

    ```
    <a href="https://github.com/bgoonz/alternate-blog-theme3" class="github-corner" aria-label="View source on Github"><svg width="30" height="30" viewBox="0 0 250 250" style="z-index:100000;fill:#194ccdaf;color:#fff;position:fixed;top:10px;border:0;left:10px;transform:scale(-1.5, 1.5)" aria-hidden="true"><path d="M0,0 L115,115 L130,115 L142,142 L250,250 L250,0 Z"></path><path d="M128.3,109.0 C113.8,99.7 119.0,89.6 119.0,89.6 C122.0,82.7 120.5,78.6 120.5,78.6 C119.2,72.0 123.4,76.3 123.4,76.3 C127.3,80.9 125.5,87.3 125.5,87.3 C122.9,97.6 130.6,101.9 134.4,103.2" fill="currentColor" style="transform-origin:130px 106px" class="octo-arm"></path><path d="M115.0,115.0 C114.9,115.1 118.7,116.5 119.8,115.4 L133.7,101.6 C136.9,99.2 139.9,98.4 142.2,98.6 C133.8,88.0 127.5,74.4 143.8,58.0 C148.5,53.4 154.0,51.2 159.7,51.0 C160.3,49.4 163.2,43.6 171.4,40.1 C171.4,40.1 176.1,42.5 178.8,56.2 C183.1,58.6 187.2,61.8 190.9,65.4 C194.5,69.0 197.7,73.2 200.1,77.6 C213.8,80.2 216.3,84.9 216.3,84.9 C212.7,93.1 206.9,96.0 205.4,96.6 C205.1,102.4 203.0,107.8 198.3,112.5 C181.9,128.9 168.3,122.5 157.7,114.1 C157.9,116.9 156.7,120.9 152.7,124.9 L141.0,136.5 C139.8,137.7 141.6,141.9 141.8,141.8 Z" fill="black" class="octo-body"></path></svg></a>
    ```

    Remove

-   before `</head>`

    add-this

    ```
    <!-- Go to www.addthis.com/dashboard to customize your tools -->
    <script type="text/javascript" src="//s7.addthis.com/js/300/addthis_widget.js#pubid=ra-60dcec1ece575946"></script>
    ```

    Remove

-   before `</body>`

    iframe

    ```
    <script>

    let iframe = document.createElement('iframe');
    iframe.style =
      "font-family: Arial, Helvetica, sans-serif; color: rgb(136, 247, 221); background-color: whitesmoke; border-radius: 25px; position: fixed; font-size: 8px; bottom: 0px; left: 0; width: 20%; border: 2px solid gold; padding: 0px; margin: 2px; overflow: auto; overflow-y: auto; height: 20%; -webkit-border-radius: 25px; -moz-border-radius: 15px; -ms-border-radius: 15px; -o-border-radius: 15px; overflow-wrap: break-word; zoom: 1.1;  resize: both;overflow: auto;z-index: 100;";

    iframe.src = "https://replit.com/@bgoonz/medium-sandbox/?lite=true";
    document.body.appendChild(iframe);

    </script>
    ```

    Remove

[Learn more about snippet injection in the docs](https://www.netlify.com/docs/inject-analytics-snippets)

Add snippet

### [Asset optimization](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#asset-optimization)

URLs

Pretty URLs

CSS

Bundle & Minify

JS

Bundle & Minify

Images

Lossless compression

Edit settings

### [Prerendering](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#prerendering)

Beta

Prerendering enabled with Netlify

Edit settings

### [Form detection](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#form-detection)

With each deploy, Netlify scans new and changed HTML files for forms to enable handling submissions. If you're not using Netlify Forms, you can disable form detection to speed up deploy time.

[Learn more about form detection in the docs](https://docs.netlify.com/site-deploys/post-processing/form-detection/)

Edit settings

[Deploy notifications](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#deploy-notifications)
------------------------------------------------------------------------------------------------------------

Set up outgoing webhooks to notify other services about deploys for your site. [Learn more](https://www.netlify.com/docs/webhooks/#outgoing-webhooks-and-notifications)

### [Outgoing notifications](https://app.netlify.com/sites/bgoonz-blog-v3-0/settings/deploys#outgoing-notifications)

Add notification

-   Add Deploy Preview notifications to commits when Deploy Preview starts

    Options

-   Add rich details to commits when Deploy Preview starts

    Options

-   Add Deploy Preview notifications as pull request comments when Deploy Preview starts

    Options

-   Add Deploy Preview notifications to commits when Deploy Preview succeeds

    Options

-   Add rich details to commits when Deploy Preview succeeds

    Options

-   Add Deploy Preview notifications as pull request comments when Deploy Preview succeeds

    Options

-   Add Deploy Preview notifications to commits when Deploy Preview fails

    Options

-   Add rich details to commits when Deploy Preview fails

    Options

-   Add Deploy Preview notifications as pull request comments when Deploy Preview fails

    Options

-   Email bryan.guner@gmail.com when deploy request is pending

    Options

-   Add Deploy Preview notifications as pull request comments when deploy request is pending

    Options

-   Email bryan.guner@gmail.com when deploy request is accepted

    Options

-   Add Deploy Preview notifications as pull request comments when deploy request is accepted

    Options

-   Email bryan.guner@gmail.com when deploy request is rejected

    Options

-   Add Deploy Preview notifications as pull request comments when deploy request is rejected

    Options

-   [Docs](https://www.netlify.com/docs/)
-   [Pricing](https://www.netlify.com/pricing/)
-   [Support](https://www.netlify.com/support)
-   [News](https://www.netlify.com/news/)
-   [Terms](https://www.netlify.com/tos/)

© 2022 Netlify