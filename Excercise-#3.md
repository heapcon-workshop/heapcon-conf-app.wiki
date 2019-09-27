## Deploy your own apps in your namespace with weave flux

In order to deploy your own apps to your namespace with weave flux you will need to create a new yaml template that Weave Flux will use.

1. Checkout flux repository:

     `git clone git@github.com:heapcon-workshop/heapcon-weave.git`

2. Create your own copy of `template-conf-app.yaml` in the `cluster-config` folder

3. Replace `[github_username]` with name of the namespace you have create previously (check `test-conf-app.yaml`)

4. Push your configuration to enable flux deployment in your namespace

**(!)** Be aware of the fact that flux needs a first image to deploy and to recognize a difference in the tags of later pushed images!