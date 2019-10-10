Welcome to the foxfm2 wiki!

# New release for Firefox
1. clone/update repo if not done yet
1. push all local changes
1. enter repo directory 
1. create release file ready to upload to Firefox AMO (<https://addons.mozilla.org/developers/addons>)

    <code>./node_modules/.bin/gulp export-firefox<code>

1. upload new version contained in following file

    <code>foxfm-firefox.xpi<code>

1. if new version was accepted tag the current repo
  * create annotated tag

    <code>git tag -a v[VERSION] -m "[VERSION]"<code>
  * push tag(s)

    <code>git push --tags<code>