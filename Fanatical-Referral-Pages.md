# Guide to edit the Fanatical Template & How to edit it exactly.

## Requirements
1. a Fanatical affiliate account on either CJ or Tapfiliate
2. a Promotion and the promotional assets link
3. a Website / Web Server (GitHub.io works fine with a free .github.io subdomain)

### 1. Step One: Download the template
Download the template off github or copy & paste the template into a blank .html file. 
[https://raw.githubusercontent.com/not3oF/simple-referral-page/main/fanatical/index.html](The template)

### 2. Step Two: Open up your Affiliate dashboard
For this guide, we are using Tapfiliate's dashboard. These steps may change when using CJ.

Open up a text editor and take out the two different links.

Usually, the redirect link is behind a `<a href="(link here)">` and the image link is behind a `<img src="(link here)">`

For example, Fanaticals redirect links look like this. `<a href="https://www.fanatical.com?ref=3of&tap_a=28765-7c911b" target="_BLANK" rel="nofollow">`

You need to extract this link `https://www.fanatical.com?ref=3of&tap_a=28765-7c911b` from the code

Image links are almost the same, but they are behind the `<img>` tags, so extract the link from that.

Now that you have your links ready, proceed to the next step

### 3. Changing the links to the proper links
Open up your text editor of choice. We suggest you using Visual Studio Code or Notepad++

Replace all `(redirect link here)` with the proper tracking redirect link that you've extracted.

**For example**

`<meta content="https://www.fanatical.com/en/pick-and-mix/fanatical-favorites-build-your-own-bundle?ref=3of&tap_a=116170-da55dc" property="og:url" />`

And for images, replace all the `(image link here)` with the gif/image link that you've extracted

**For example**

`<meta content="https://static.tapfiliate.com/62d7cac0a0db8187911968.gif" property="og:image" />`

And lastly, you need to change the HEX code.

The Fanatical HEX code is `#FF9800`.

Replace `(fanatical hex code here)` with the full hex code that has been provided to you

### 4. Getting a creative title.
Find the place where it reads `(EMBED TITLE HERE)` and type in a creative title.
For example, the name of the deal or something else.

### 5. Removing comments & reading them
Read the comments that are in the code. You can figure out it's a comment as it starts with `<!--` and ends with `-->`

Read the comments and if you need to edit something from that line, edit it and remove the comment

**Your site should now be finished!**

Double-click on your site, then see if it redirects you. If it does not see if there are any other problems.
If it does redirect you to the proper site, you should upload this to your web server / web host.

After you've got the site up, post a discord message like this `https://3of.org/fanatical/usdbonus/` and wait for it to display the embed!
The embed should look like this on discord:

![Discord Embed](https://nextdaygaming.net/lib/img/supposed.png)

You can continue along if you want to edit more of the page, but your page is pretty much already done!

### 6. Changing the title of the site
Select a good title for your website. This will be shown on the browser tab.
Some good ideas could be `Redirecting....` or `Redirecting to Fanatical`.
You can always use the default title, as it works fine.

**Changing this will change the title on the browser tab. See the example below**

![Website title](https://nextdaygaming.net/lib/img/chrometitle.png)

### 7. Changing the redirect speed
You should change it if you think the redirect speed is too slow or fast.
Changing the speed is relatively easy and requires you to find a few spots.

**First find this in the code**
`<meta http-equiv = "refresh" content = "2; url = (redirect link here)"/>`

In the content part, edit the number from 2 to anything you want. The numbers go up per second, so by default it takes 2 seconds to load up the new page.
0 = Instant redirect
1 = Almost instant redirect
2 = Takes a bit to redirect
and so on.

We suggest you to keep it between 0-2 seconds.


