### Step 1. Fork Repository

Fork this repository to your GitHub account by visiting the repository home and clicking the `Fork` button available in the top-right corner of the page.

Need help? https://help.github.com/articles/fork-a-repo/

### Step 2. Edit Required Files

Open `index.html` for editing in GitHub. Scroll down to the end of the file to find this:

```
<script type="text/javascript">
	getdeals( { "GD-API-Email": "", "GD-API-Token": "" } );
</script>
```

Visit https://getdeals.co.in/developers to generate your **GetDeals API** credentials. Sign in to GetDeals using your GitHub account. Click `Generate Token` to generate a new **GetDeals API** token. Insert your **GetDeals API** credentials in `index.html` so that the above piece of code looks like this:

```
<script type="text/javascript">
	getdeals( { "GD-API-Email": "user@domain.com", "GD-API-Token": "qwertyuiopasdfghjklzxcvbnm" } );
</script>
```

### Step 3. Publish Website

For this tutorial, we will be using GitHub pages to host your website. GitHub pages are completely free and very easy to set up. You can also use custom domains.

Need help? https://help.github.com/categories/github-pages-basics/