It's possible, of course, to do what the Gem does without running Chef locally. And in a few cases you may need to.

If you've installed the gem, you can look at its cookbook, called madscience-vagrant-cookbook, to find the versions you need. Specifically, check this file:

site-cookbooks/madscience-vagrant-cookbook/recipes/default.rb

You'll find the version of Vagrant (1.7.1 as of this writing) and the versions of specific plugins to install. Here's what that code looks like:

<pre>
node.default['vagrant']['version'] = '1.7.1'
node.default['vagrant']['plugins'] = [
  { 'name' => 'vagrant-omnibus', 'version' => '1.4.1' },
  { 'name' => 'vagrant-librarian-chef', 'version' => '0.2.1' },
  { 'name' => 'vagrant-aws', 'version' => '0.6.0' },
  { 'name' => 'vagrant-digitalocean', 'version' => '0.7.3' },
  { 'name' => 'vagrant-linode', 'version' => '0.1.1' },
  { 'name' => 'vagrant-host-shell', 'version' => '0.0.4' },
]</pre>