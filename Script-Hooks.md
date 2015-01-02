Shell scripts can be fired at various points in chef's run of the vampd-drupal cookbook.  This can be handy if, for instance, you need to fire an Acquia Cloud Hook or do some customization at a certain point in the drupal site deployment process.  To use the vampd-drupal cookbook's script hooks, the scripts you wish to run must be inside of your site's repository and you must define what should run when.

Define your script hooks under drupal->sites->[site_name]->deploy->scripts in your site's role file in the chef/roles directory.  Available script hooks are shown in the example code below:

    "deploy": {
      "action": ["deploy", "import"],
      "scripts": {
        "post_deploy": ["hooks/dev/post-code-deploy/hello-world.sh"],
        "post_import": ["hooks/dev/post-db-copy/hello-world.sh"],
        "post_install": [],
        "post_update": ["hooks/dev/post-code-update/hello-world.sh"],
        "post_everything": ["hooks/dev/pre-web-activate/hello-world.sh", "hooks/dev/pre-web-activate/hello-world2.sh"]
      }
    },

Each script hook can implement an unlimited number of scripts.  Scripts are executed in the site's docroot.