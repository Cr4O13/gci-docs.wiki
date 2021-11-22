To have some game controller integrated, you must place a configuration file in the ‘resources’ folder. 

The file must be named ‘gci.json’ and the content must follow the JSON syntax.

There is a sample file ‘gci.json’ in the distribution package, that contains the basic structure. You can use this as a starting point.

~~~
{ “controllers”: [
    { “name”: “A Controller with axes only”,
      “axes”: [

      ]
    },
    { “name”: “My Yoke System”,
      “axes”: [

      ] ,
      “buttons”: [

      ]
    },
    { “name”: “Another Controller with buttons only”,
      “buttons”: [

      ]
    }
  ]
}
~~~

On this wiki you can find additional sample configurations for some popular game controllers.
